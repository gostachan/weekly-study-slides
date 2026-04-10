---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'Hiragino Kaku Gothic ProN', 'Noto Sans JP', sans-serif;
    font-size: 22px;
    line-height: 1.35;
    padding: 50px 60px;
  }
  h1 {
    color: #2c3e50;
    border-bottom: 3px solid #3498db;
    padding-bottom: 8px;
    font-size: 1.5em;
    margin-bottom: 0.5em;
  }
  h2 {
    color: #2980b9;
    font-size: 1.15em;
    margin-bottom: 0.35em;
  }
  .highlight {
    background: #eaf4fb;
    border-left: 5px solid #3498db;
    padding: 8px 12px;
    margin: 8px 0;
  }
  code {
    background: #f4f4f4;
    border-radius: 4px;
    padding: 1px 4px;
    font-size: 0.9em;
  }
  pre {
    margin: 0.45em 0 0.7em;
  }
  pre code {
    display: block;
    padding: 10px 12px;
    line-height: 1.25;
    font-size: 0.82em;
  }
  ul, ol {
    margin: 0.35em 0 0.6em 1em;
    padding-left: 0.8em;
  }
  li {
    margin: 0.18em 0;
  }
  p {
    margin: 0.35em 0;
  }
  section.section-title {
    background: #2c3e50;
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
  }
  section.section-title h1 {
    color: white;
    border-bottom: 3px solid #3498db;
    font-size: 40px;
  }
  section.section-title p {
    color: #bdc3c7;
    font-size: 20px;
  }
---

<!-- _class: section-title -->

# DDDにおけるAggregateとモデル設計

復習から、トランザクション設計、ドメインモデル比較まで

---

# 今日の流れ

1. `Entity` / `Value Object` / `Aggregate` の復習
2. `Aggregate` とトランザクション、一貫性モデル
3. `Aggregate` 同士の連携
4. ドメインモデルとイベントソーシング + CQRS の比較
5. ケースを題材にした議論

---

<!-- _class: section-title -->

# 1. 復習

Entity / Value Object / Aggregate

---

# Entity の復習

- 同一性で見分けるオブジェクト
- 属性が変わっても「同じもの」であり続ける
- ライフサイクルを持つ

```text
注文ID = 123 の Order
状態: 受付 -> 支払い済み -> 出荷済み
```

<div class="highlight">
属性ではなく ID で追跡したいものは Entity
</div>

---

# Value Object の復習

- 同一性ではなく値そのもので意味を持つ
- 基本的にイミュータブルで扱う
- 等価性比較がしやすい

```text
Money(1000, "JPY")
Address("Tokyo", "Chiyoda", ...)
Period(2026-04-01, 2026-04-30)
```

<div class="highlight">
「差し替え」で扱える概念は Value Object にしやすい
</div>

---

# Aggregate の復習

- 関連するオブジェクト群を一貫性の単位として束ねる
- 外部は `Aggregate Root` 経由でのみ操作する
- ルールを守る責務を Aggregate 内に閉じ込める

```text
Order Aggregate
├─ Order(root)
├─ OrderLine
└─ ShippingAddress
```

<div class="highlight">
更新の境界と整合性の境界を揃えるのが重要
</div>

---

# Aggregate は何のためにあるか

- 不変条件を守るための境界を作る
- 「同時に正しくなっていてほしい範囲」を明確にする
- 大きくしすぎると更新競合が増える
- 小さくしすぎると整合性が分散する

問い:

- どのルールは同時に必ず守られるべきか
- その境界は1つの Aggregate に閉じているか

---

<!-- _class: section-title -->

# 2. Aggregate と一貫性

トランザクションと一貫性モデル

---

# Aggregate とトランザクション

- 1つの Aggregate の変更は、原則 1トランザクションで完結させる
- 同一トランザクション内では、その Aggregate の不変条件を守る
- Aggregate の外にあるものは、この場では更新責務に含めない

```text
よい例:
1 transaction = 1 aggregate update
```

```text
注意:
1 transaction = 複数 aggregate 同時更新
```

---

# 一貫性モデルとは何か

- データが「いつ」「どの範囲で」正しいとみなせるかの約束
- DDD では特に、不変条件をどこで守るかを決める考え方
- Aggregate の文脈では、更新完了時点で何を保証するかが中心になる

```text
更新前:
条件を満たしている

更新後:
条件を壊さずに次の正しい状態へ進む
```

---

# Aggregate における一貫性

- ありえない状態を作らない
- ルール違反の更新を拒否する
- 状態遷移を正しい順序に限定する

例:

- 在庫が負にならない
- 注文済みでない注文を出荷しない
- 貸出中でない本を返却済みにしない

<div class="highlight">
Aggregate は「更新のたびに必ず守るルール」の境界
</div>

---

# それが保証されないとどうなるか

- 二重予約が起きる
- 上限超過が起きる
- 不正な状態遷移が起きる
- 後続の処理が前提を置けなくなる

```text
例:
残数 1 の商品に対して
2つの注文が同時に成功してしまう
```

---

# 壊れ方の具体例

ケース:

- `Inventory.available = 1`
- ユーザーAとBが同時に購入する

悪い実装:

1. A が在庫を読む `1`
2. B も在庫を読む `1`
3. A が購入確定する
4. B も購入確定する

結果:

- 在庫は `-1` または帳尻が合わない状態になる

---

# 何を Aggregate が保証するか

- 不変条件
- 同時更新時の排他
- 状態遷移の正当性

結論:

- 強く守るべきルールは Aggregate 内に閉じ込める
- そのために Root 経由でしか変更させない

---

# 実装例1: Aggregate 内で即時整合性を守る

```java
class Inventory {
  private InventoryId id;
  private int available;

  public void reserve(int quantity) {
    if (quantity <= 0) throw new IllegalArgumentException();
    if (available < quantity) throw new OutOfStock();
    available -= quantity;
  }
}
```

- ルールを Service ではなく Aggregate に置く
- 「引けるか」を確認してから状態を変える

---

# 実装例2: 楽観ロックで競合を検出する

```java
UPDATE inventory
SET available = available - 1,
    version = version + 1
WHERE inventory_id = :id
  AND available >= 1
  AND version = :version;
```

- 更新件数が `0` なら競合または在庫不足
- 先に読んだ状態が古ければ失敗させて再実行する
- 1つの Aggregate を1トランザクションで更新する時に有効

---

# なぜ 1 Aggregate = 1 Transaction を意識するのか

- ロック範囲を小さくできる
- 並行更新に強くなる
- モデルの責務が明確になる
- 分散環境や非同期処理に発展しやすい

一方で:

- 1回の更新で守る範囲を広げすぎない意識が必要になる

---

<!-- _class: section-title -->

# 3. Aggregate 同士の連携

責務を分けたままどうつなぐか

---

# Aggregate 同士の連携

- 1つのユースケースで複数 Aggregate が関わることはある
- ただし、1回の更新で同時に全部を握りつぶさない
- まず1つの Aggregate を確定し、その結果を別 Aggregate に伝える

```text
Aggregate A で状態変更
  -> その結果を通知
  -> Aggregate B が受けて処理
```

---

# なぜ連携を分けるのか

- Aggregate ごとの責務を保つため
- 巨大トランザクションを避けるため
- 並行更新やスケールに耐えやすくするため

避けたい設計:

- `Order`, `Inventory`, `Payment` を1つの更新処理で密結合にする

---

# 代表的な連携の考え方

- ドメインイベントで「何が起きたか」を伝える
- アプリケーションサービスで次の処理を起動する
- 必要に応じて非同期化する
- 実装パターンとしては `Outbox`, `Saga`, `Process Manager` などがある

例:

- `OrderPlaced` を契機に `Inventory` が引当を試みる
- `PaymentCompleted` を契機に `Order` が確定する

---

# 連携で気をつけること

- すぐ反映されない前提を持つことがある
- 同じ通知が複数回来ても壊れないようにする
- 途中失敗時の再実行方針を決める

<div class="highlight">
Aggregate 内では強く守り、Aggregate 間では連携の設計を分けて考える
</div>

---

# 具体例: ECの注文と在庫

ケース:

- `Order Aggregate` は注文受付を管理
- `Inventory Aggregate` は在庫引当を管理

やりがちな設計:

- 注文作成と在庫引当を1つの巨大トランザクションで処理する

見直し案:

1. `Order` を受付状態で作成する
2. ドメインイベントを発行する
3. `Inventory` 側で引当する
4. 成功/失敗で `Order` を確定 or 差し戻しする

---

<!-- _class: section-title -->

# 4. モデル比較

ドメインモデルとイベントソーシング + CQRS

---

# ドメインモデルの例

例: 図書館の貸出

- `BookCopy` Entity: 個体を識別する
- `Member` Entity: 貸出可能冊数などの状態を持つ
- `LoanPeriod` Value Object: 貸出期間
- `Loan` Aggregate: 貸出中か、返却済みか、延長可能かを管理

特徴:

- 現在の状態を中心にモデル化する
- コマンド実行時に今の状態を読んで検証する

---

# ドメインモデルの長所・短所

長所:

- 業務ルールをオブジェクトとして表現しやすい
- 多くの業務システムで理解しやすい
- CRUD より一段高い抽象で会話できる

短所:

- 過去の変化履歴は別設計になりやすい
- 複雑な監査要件があると補助テーブルが増えがち
- 読み取り要件が多様になるとモデルが窮屈になることがある

---

# イベントソーシング + CQRS の例

同じ図書館ドメインをイベントで表現:

- `BookBorrowed`
- `LoanExtended`
- `BookReturned`
- `BorrowRejected`

考え方:

- 現在状態を保存するのではなく、起きた出来事を保存する
- 書き込みモデルと読み取りモデルを分離する

```text
Event Stream -> Projection -> Read Model
```

---

# イベントソーシング + CQRS の長所・短所

長所:

- 変更履歴が自然に残る
- 監査、トレーサビリティ、再計算に強い
- 読み取り用途ごとに最適化した View を作りやすい

短所:

- 学習コストが高い
- イベント設計の失敗が後から効く
- リプレイ、冪等性、順序保証など実装論点が増える
- 最終的整合性を前提にしたUX設計が必要になる

---

# 比較の観点

| 観点 | ドメインモデル | イベントソーシング + CQRS |
|---|---|---|
| 主な保存対象 | 現在状態 | 起きたイベント |
| 理解しやすさ | 高い | 低め |
| 監査・履歴 | 別途設計しがち | 得意 |
| 読み取り最適化 | 制約がある | 得意 |
| 運用の複雑さ | 比較的低い | 高い |

---

# どちらを選ぶべきか

ドメインモデルが向く場面:

- まず業務ルールを整理したい
- 状態遷移は重要だが、完全な履歴は必須ではない
- チームに複雑な分散設計を持ち込みたくない

イベントソーシング + CQRS が向く場面:

- 監査証跡が本質的価値を持つ
- 「何が起きたか」を中心に業務を捉えたい
- 読み取り要件が多様で、投影を使い分けたい

---

<!-- _class: section-title -->

# 5. ケースで考える

状況を読んでモデルを選ぶ

---

# ケース1: どちらで実装するか？

作りたいもの:

- 社内向けの備品貸出アプリ
- 貸出、返却、延長ができればよい
- 誰がいつ借りたかの履歴は見たい
- 監査要件はそこまで厳しくない
- 一覧画面は数種類で十分

質問:

- まずはドメインモデルで作るか
- 最初からイベントソーシング + CQRS を選ぶか

---

# ケース1の解答例

- まずはドメインモデルから始めるのが妥当
- 理由は、現在状態を正しく扱うことが主目的だから
- 履歴は監査の中心ではないので、まずは通常の履歴テーブルで足りる
- 読み取り要件も限定的で、CQRS の恩恵がまだ小さい

補足:

- 将来「履歴分析」や「通知」要求が増えたら、一部だけイベント化を検討できる

---

# ケース2: どちらで実装するか？

作りたいもの:

- 金融系の申込ワークフロー管理
- 誰がいつ何を承認したかを厳密に残したい
- 過去の状態を時点再現したい
- 審査中一覧、承認待ち一覧、差戻し一覧など画面が多い
- 将来は外部システム連携も増える見込み

質問:

- まずはドメインモデルで作るか
- 最初からイベントソーシング + CQRS を選ぶか

---

# ケース2の解答例

- イベントソーシング + CQRS を検討する価値が高い
- 理由は、履歴そのものが業務上の価値になっているから
- 画面ごとに読み取り最適化した View を作るメリットも大きい
- 外部連携や後続処理に発展しやすい

注意:

- ただしチームが未経験なら、最初は重要な1コンテキストだけに限定した方がよい

---

# 議論用の問い

1. 自分たちのアプリでは、履歴は補助情報か、それとも業務の中心か
2. 現在状態だけ正しければよいのか、過去の変化も厳密に残したいのか
3. 読み取り要件は少数か、多数の画面や集計に分かれるか
4. 今のチームで扱える複雑さとして、どこまで持ち込めるか

---

<!-- _class: section-title -->

# まとめ

Aggregate は整合性の境界  
Transaction はその境界をどう守るか  
モデル選択は業務の性質に合わせる
