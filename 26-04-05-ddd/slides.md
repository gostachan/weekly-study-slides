---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'Hiragino Kaku Gothic ProN', 'Noto Sans JP', sans-serif;
    font-size: 28px;
  }
  h1 {
    color: #2c3e50;
    border-bottom: 3px solid #3498db;
    padding-bottom: 10px;
  }
  h2 {
    color: #2980b9;
  }
  .highlight {
    background: #eaf4fb;
    border-left: 5px solid #3498db;
    padding: 10px 16px;
    margin: 10px 0;
  }
  code {
    background: #f4f4f4;
    border-radius: 4px;
    padding: 2px 6px;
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
    font-size: 48px;
  }
  section.section-title p {
    color: #bdc3c7;
    font-size: 24px;
  }
---

# ドメイン駆動設計 (DDD)

## Domain-Driven Design

**複雑なビジネスロジックに立ち向かうための設計思想**

---

# 目次

**戦略的設計**
1. DDDとは何か
2. 事業領域（Subdomain）
3. ユビキタス言語
4. 境界づけられたコンテキスト
5. コンテキストマップ

**戦術的設計**

6. エンティティ
7. 値オブジェクト
8. 集約
9. ドメインサービス / ドメインイベント

---

# DDDとは何か？

<div class="highlight">

**DDD（ドメイン駆動設計）** とは、Eric Evansが2003年に提唱した、
複雑なソフトウェアをビジネスの「ドメイン（領域）」を中心に設計する手法

</div>

- **ドメイン** = ソフトウェアが解決しようとしているビジネスの問題領域
- ビジネスの専門家と開発者が **共通言語** を使って協働する
- ビジネスの本質的な複雑さをコードに反映する

> 「ソフトウェアの核心は、ユーザーのドメイン関連の問題を解決する能力にある」
> — Eric Evans

---

# DDDの2つの柱

```
DDD
├── 戦略的設計（Strategic Design）
│   ├── 事業領域（Subdomain）
│   │   ├── 中核の事業領域
│   │   ├── 一般的な事業領域
│   │   └── 補完的な事業領域
│   ├── ユビキタス言語
│   ├── 境界づけられたコンテキスト
│   └── コンテキストマップ
│
└── 戦術的設計（Tactical Design）
    ├── エンティティ
    ├── 値オブジェクト
    ├── 集約
    ├── ドメインサービス
    └── ドメインイベント
```

---
<!-- _class: section-title -->

# 戦略的設計

Strategic Design

---

# 事業領域（Subdomain）とは

<div class="highlight">

ビジネス全体を **目的別に分割した部分領域**。
すべての領域に同じ労力をかけるのではなく、**重要度に応じて投資を分ける**。

</div>

事業領域は3種類に分類される：

| 種類 | 説明 | 開発方針 |
|------|------|---------|
| **中核** | 競争優位の源泉 | 社内で丁寧に構築 |
| **一般的** | 業界共通の機能 | 外部サービスを活用 |
| **補完的** | 中核を支える機能 | シンプルに自前実装 |

---

# 中核の事業領域（Core Domain）

<div class="highlight">

ビジネスを **他社と差別化する、最も重要な領域**。
ここに DDD の設計パターンを集中投資する。

</div>

- 自社独自のビジネスルールが詰まっている
- 間違いが事業の競争力に直結する
- 外部に委託したり既製品で代替したりすべきでない

**例：** ECサイトにおける「レコメンデーションエンジン」「ダイナミックプライシング」

---

# 一般的な事業領域（Generic Domain）

<div class="highlight">

どの会社でも必要だが、**競争優位を生まない汎用的な機能**。
外部サービスや OSS で代替するのが合理的。

</div>

- 自社で作り込む必要はない
- 品質の高い既製品が市場に存在する
- ここに開発リソースを割くのは機会損失

**例：** 認証・認可、メール送信、決済処理、ログ収集

---

# 補完的な事業領域（Supporting Domain）

<div class="highlight">

中核領域を支えるために必要だが、**それ自体は差別化要因にならない領域**。
シンプルに自前実装するのが適切。

</div>

- 自社固有の要件があり既製品がフィットしない
- しかし複雑なモデリングは不要
- CRUD中心のシンプルな実装で十分

**例：** 社内向け商品マスタ管理、配送先住所の管理

---

# 競争優位性を生む事業領域
<div class="highlight">
「どこに投資するか」の判断が、長期的な競争力を決める
</div>

![w:750px](./sub-domain-relation-graph.png)

**Core Domain に集中することで、限られたリソースを最大化する**

---


# ユビキタス言語

<div class="highlight">

ドメインの専門家と開発者が **同じ言葉** を使ってコミュニケーションする

</div>

- コード・ドキュメント・会話すべてで同じ用語を使う
- 「翻訳」が不要になることでバグや認識ズレを減らす
- モデルとコードが常に同期される

---

# ユビキタス言語 — 例

## 悪い例 ❌

- 顧客：「注文をキャンセルしたい」
- 開発者：「`order_status` を `0` に更新します」

## 良い例 ✅

- 顧客：「注文をキャンセルしたい」
- 開発者：「`Order.Cancel()` を呼び出します」

```go
// ユビキタス言語がそのままコードになる
order.Cancel()
order.Ship()
order.CompletePayment()
```

---

# モデルとは何か

<div class="highlight">

**モデル** とは、現実の一側面を **目的に応じて単純化・抽象化** したもの

</div>

地図はモデルの良い例：

| 地図の種類 | 同じ「道路」の表現 |
|----------|----------------|
| カーナビ地図 | 距離・制限速度・渋滞情報 |
| 路線図 | 駅名・乗り換え・所要時間 |
| 観光マップ | ランドマーク・徒歩ルート |

> 同じ現実でも **目的が違えばモデルが変わる**
> ソフトウェアのモデルも同じ — 問題領域に応じて設計する

---

# 境界づけられたコンテキスト

<div class="highlight">

**あるモデルが一貫した意味を持つ境界** を明示的に定義したもの

</div>

- モデルは「その境界の中でのみ」正しい意味を持つ
- 境界を越えると、同じ言葉でも **全く別のものを指す**
- 1つの巨大モデルで全てを表現しようとすると矛盾が生まれる

```
境界づけられたコンテキスト = モデルの有効範囲
```

---

# 同じ言葉、全く異なる意味

## 「Account（アカウント）」という言葉

| コンテキスト | Account が意味するもの | 持つ属性 |
|-----------|---------------------|---------|
| **認証** | ログイン情報 | username, password_hash, last_login |
| **銀行** | 口座 | balance, account_number, interest_rate |
| **会計** | 勘定科目 | debit, credit, account_type |

> スペルは同じ `Account` — しかし **別物**
> 同一クラスで全てを表現しようとすると破綻する

---

# 同じ言葉、全く異なる意味

## 「Customer（顧客）」という言葉

```
ECサイトの「顧客」

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   注文コンテキスト  │  │   請求コンテキスト  │  │ マーケティング     │
│                  │  │                  │  │ コンテキスト       │
│ Customer         │  │ Customer         │  │ Customer         │
│ ─────────────    │  │ ─────────────    │  │ ─────────────    │
│ name             │  │ billing_address  │  │ age              │
│ shipping_address │  │ payment_method   │  │ purchase_history │
│ order_history    │  │ tax_id           │  │ preferences      │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

**「顧客」は1つではない** — コンテキストの数だけ存在する

---

# コンテキストマップ

```
┌─────────────────┐     ┌─────────────────┐
│   注文コンテキスト  │────▶│  配送コンテキスト  │
│                 │     │                 │
│  Order          │     │  Shipment       │
│  OrderItem      │     │  DeliveryRoute  │
└─────────────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│  請求コンテキスト  │
│                 │
│  Invoice        │
│  Payment        │
└─────────────────┘
```

コンテキスト間の関係を明示することで、チーム間の依存関係が明確になる

---
<!-- _class: section-title -->

# 戦術的設計

Tactical Design

---

# エンティティ（Entity）

<div class="highlight">

**一意の識別子** を持ち、ライフサイクルを通じて同一性を保つオブジェクト

</div>

```go
type Order struct {
    orderID    OrderID    // 識別子 — これで同一性を判断
    customerID CustomerID
    status     OrderStatus
    items      []OrderItem
}

func (o *Order) AddItem(product Product, quantity int) error {
    if o.status != OrderStatusDraft {
        return errors.New("確定済みの注文は変更できません")
    }
    o.items = append(o.items, NewOrderItem(product, quantity))
    return nil
}
```

---

# 値オブジェクト（Value Object）

<div class="highlight">

**属性の組み合わせ** で識別され、不変（イミュータブル）なオブジェクト

</div>

- IDを持たない — 値が同じなら同一とみなす
- 生成後に状態を **絶対に変えない**（イミュータブル）
- 「変更」とは既存オブジェクトを書き換えることではなく、**新しい構造体を生成して返す**こと

---

# 値オブジェクト（Value Object） — 例

```go
// フィールドは非公開 — 外部から直接変更できない
type Money struct {
    amount   int
    currency string
}

func (m Money) Add(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, errors.New("通貨が異なります")
    }
    return Money{m.amount + other.amount, m.currency}, nil
}

price := Money{1000, "JPY"}
tax   := Money{100, "JPY"}
total, _ := price.Add(tax)  // Money{1100, "JPY"}
```

---

# 集約（Aggregate）

<div class="highlight">

関連するオブジェクトをひとつの **一貫性の境界** としてまとめたもの。
**集約ルート** を通じてのみ内部にアクセスできる。

</div>

```
Order（集約ルート）          ← 外部はここだけ触れる
  ├── OrderItem
  ├── ShippingAddress
  └── OrderID
```

```go
// Order は集約ルート — OrderItem は必ず Order 経由で操作する
func (o *Order) Place() error {
    if len(o.items) == 0 {
        return errors.New("注文アイテムがありません")
    }
    o.status = OrderStatusPlaced
    return nil
}
```

---

# ドメインサービス & ドメインイベント

## ドメインサービス

特定のエンティティに属さない **ドメインロジック** を表現する

```go
type TransferService struct{}

func (s TransferService) Transfer(from, to *Account, amount Money) error {
    if err := from.Withdraw(amount); err != nil {
        return err
    }
    return to.Deposit(amount)
}
```

## ドメインイベント

ドメインで起きた **重要な出来事** を表現する

```go
type OrderPlaced struct {
    OrderID    OrderID
    OccurredAt time.Time
}
```

---

# まとめ

| 概念 | 役割 |
|------|------|
| 事業領域 | 投資すべき領域を見極める |
| ユビキタス言語 | チームの共通言語 |
| 境界づけられたコンテキスト | モデルの有効範囲 |
| コンテキストマップ | コンテキスト間の関係 |
| エンティティ | IDで識別されるオブジェクト |
| 値オブジェクト | 属性で識別される不変オブジェクト |
| 集約 | 一貫性の境界 |
| ドメインサービス/イベント | エンティティに属さないロジック・出来事 |

**コードはドメインの知識を体現するべきである**

---

# 参考資料

- 📖 **Domain-Driven Design** — Eric Evans (翻訳: ドメイン駆動設計)
- 📖 **Implementing Domain-Driven Design** — Vaughn Vernon
- 📖 **ドメイン駆動設計入門** — 成瀬允宣
- 🌐 DDD Community: dddcommunity.org

---

