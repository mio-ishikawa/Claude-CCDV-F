# Messages API キーと値 一覧

`client.messages.create({ ... })` に渡すキー（リクエスト）と、返ってくる `response` のキー（レスポンス）のまとめ。

---

## 1. リクエスト

### 必須の3つ（ないとエラー）

| キー | 値の例 | 意味 |
|---|---|---|
| `model` | `"claude-opus-5-5"` | 使うモデル名 |
| `max_tokens` | `1024` | **出力**の上限トークン数（入力の上限ではない） |
| `messages` | `[{ role, content }, ...]` | 会話の履歴 |

**`max_tokens` の注意点（ひっかけ問題に出やすい）**
- 上限に達すると途中で切れて `stop_reason: "max_tokens"` になる
- thinking（考える処理）を使うと、その分も `max_tokens` に含まれる

### `messages` の中身

```typescript
messages: [
  { role: "user",      content: "こんにちは" },
  { role: "assistant", content: "こんにちは！" },
  { role: "user",      content: "名前は？" },
]
```

| キー | 入る値 |
|---|---|
| `role` | `"user"` か `"assistant"` の**2つだけ**。`"system"` はここではなく `system` キーに書く |
| `content` | 文字列、または**コンテンツブロックの配列** |

- API は会話を覚えていない（ステートレス）ので、履歴を毎回全部送る
- `user` が連続すると、API は1つのメッセージにまとめて扱う

### コンテンツブロックの種類（`content` を配列で書くとき）

| `type` | 用途 | 誰が送る |
|---|---|---|
| `"text"` | 文章 | user / assistant |
| `"image"` | 画像（base64 か URL） | user |
| `"document"` | PDF など | user |
| `"tool_use"` | Claude が「このツールを呼びたい」と出すもの | assistant |
| `"tool_result"` | ツールを実行した結果を Claude に返すもの | user |
| `"thinking"` | Claude が考えた内容 | assistant |

→ `tool_use` と `tool_result` はペアで覚える。

### よく使う任意のキー

| キー | 値の例 | 意味 |
|---|---|---|
| `system` | `"あなたは関西弁で話す"` | 役割や前提の指定。`messages` の外に書く |
| `stream` | `true` | 返答を少しずつ受け取る |
| `stop_sequences` | `["###"]` | この文字列が出たら止める → `stop_reason: "stop_sequence"` |
| `tools` | `[{ name, description, input_schema }]` | Claude が使えるツールの定義 |
| `tool_choice` | `{ type: "auto" }` | `auto`（Claude が判断する）/ `any`（何かのツールを必ず使う）/ `tool`（指定したツールを使う）/ `none`（使わない） |
| `thinking` | `{ type: "adaptive" }` | 考える処理（拡張思考）の設定 |
| `output_config` | `{ effort: "high" }` | `effort`：考える深さ（low〜max）／ `format`：構造化出力 |
| `cache_control` | `{ type: "ephemeral" }` | プロンプトキャッシュを使う |
| `metadata` | `{ user_id: "abc123" }` | 利用者の識別子（不正利用の調査用）。個人情報は入れない |
| `temperature` | `0.0`〜`1.0` | ランダムさ。0 に近いほど毎回同じような答え |
| `top_p` / `top_k` | | `temperature` と同じく、ランダムさを調整するもの |

### ⚠️ 試験と、新しいモデルとの違い

過去問題では出てくるが、`claude-opus-5-5` では 400 エラーになるもの。

| キー | 試験での説明 | Opus 5.5 では |
|---|---|---|
| `temperature`, `top_p`, `top_k` | ランダムさの調整 | 400 エラー |
| `thinking: { type: "enabled", budget_tokens: N }` | 考える量をトークン数で指定 | 400 エラー（`adaptive` + `effort` に変わった） |
| `tool_choice: { type: "any" }` / `"tool"` | ツールを強制的に使わせる | 400 エラー |
| assistant の返答の書き出しを指定する（prefill） | 出力形式をそろえる | 400 エラー（構造化出力を使う） |

→ **考え方は試験用に覚えて、新しいモデルではエラーになる、と理解しておく。**

---

## 2. レスポンス

| キー | 値の例 | 意味 |
|---|---|---|
| `id` | `"msg_01AB..."` | メッセージ ID |
| `type` | `"message"` | いつも `"message"` |
| `role` | `"assistant"` | いつも `"assistant"` |
| `model` | `"claude-opus-5-5"` | 実際に使われたモデル |
| `content` | `[{ type: "text", text: "..." }]` | 返答の本体（ブロックの配列） |
| `stop_reason` | `"end_turn"` | 出力が止まった理由 |
| `stop_sequence` | `"###"` / `null` | `stop_sequences` で止まったときに、止めた文字列が入る |
| `usage` | `{ input_tokens, output_tokens, ... }` | トークン数（＝料金） |

**TypeScript での注意**：`content` はいろいろな種類のブロックの配列（ユニオン型）なので、`block.type === "text"` で絞り込んでから `.text` を読む。

### `stop_reason` 一覧（全部覚える）

| 値 | 意味 | 次にすること |
|---|---|---|
| `end_turn` | 言い終わって自然に止まった | そのまま使う |
| `max_tokens` | 上限で途中で切れた | 上限を増やす、または続きを頼む |
| `stop_sequence` | `stop_sequences` の文字列で止まった | そのまま使う |
| `tool_use` | ツールを呼びたい | ツールを実行して `tool_result` を返す |
| `pause_turn` | サーバーツールの処理が長くて一時停止した | 同じ内容でもう一度リクエストする |
| `refusal` | 安全上の理由で回答を断った | `content` を使わずに別の対応をする |

### `usage` の主な項目

| キー | 意味 |
|---|---|
| `input_tokens` | 入力トークン数（キャッシュを使わなかった分） |
| `output_tokens` | 出力トークン数（thinking も含む） |
| `cache_creation_input_tokens` | キャッシュに書き込んだトークン数 |
| `cache_read_input_tokens` | キャッシュから読んだトークン数（料金は約1/10） |

---

## 3. 全体のイメージ

```
リクエスト                            レスポンス
┌─────────────────────┐             ┌──────────────────────┐
│ model      どのモデル │             │ content     返答本体  │
│ max_tokens 出力の上限 │   ──→       │ stop_reason なぜ止まった│
│ messages   会話の履歴 │   Claude    │ usage       トークン数 │
│ system     役割       │   ←──       │ model / id            │
│ tools      使える道具 │             └──────────────────────┘
└─────────────────────┘
```

---

## 4. 実験で確かめたこと（タスク1）

- 1回目 `input_tokens: 23` / `output_tokens: 120`
- 2回目 `input_tokens: 161` = 23（1回目の発言）+ 120（1回目の返答）+ 18（2回目の発言）
- → 前の返答も次のターンで入力として料金がかかる
- → 会話が長くなると、1回ごとの入力はターン数に比例して増え、合計の料金は2乗に近いペースで増える
- → 対策：プロンプトキャッシュ、古い履歴を削る、要約・コンパクション、出力を短くしてもらう、モデルを選ぶ

---

## 裏どり先

- 公式 API リファレンス（Messages）：https://platform.claude.com/docs/en/api/messages
- SDK の型定義：VS Code で `client.messages.create` の `create` の上で F12 → `MessageCreateParams`
