# Claude Certified Developer: Foundations 下調べメモ

調査日: 2026-11-20
関連: [Claude資格.md](Claude資格.md)（4資格の全体像）

> ⚠️ **このメモの情報はすべて第三者サイト（2次情報）のもの**
> - 公式の試験ガイドはまだ見られていない（会社のパートナー審査が通ったら確認する）
> - 対策サイトの多くは有料教材の販売元。複数サイトで一致している点と、食い違う点を分けて書いている
> - 試験コードはサイトによって CCDV-F / CCD-F と表記が分かれる

---

## 1. 試験形式（ほぼ全サイトで一致）

| 項目 | 内容 |
|---|---|
| 問題数・時間 | 53問・120分（受付を含めると約135分） |
| 合格点 | 100〜1000点のスケールで720 |
| 問題の種類 | 選択式（1つ選ぶ）と複数選択式。何個選ぶかは問題文に書いてある |
| 価格 | $125。パートナーのティアによって割引あり、という情報も |
| 受験方法 | Pearson VUE。オンライン監督付き（OnVUE）か、テストセンター |
| 有効期限 | 12か月 |
| 受験条件 | 必須の前提資格はなし。Partner Network加盟企業のメールでの登録が必要。個人のメールは不可 |
| 再受験 | 1回目の不合格から14日、2回目から30日、3回目から90日空ける。12か月で最大4回。毎回受験料がかかる |
| 予約変更 | 24時間前までなら変更・キャンセル可。24時間を切ると受験料は返ってこない |
| 日本語 | **どのサイトにも記載なし（未確認）** |

### サイトで食い違う点
- **更新方法:** 期限内なら無料の簡易テストで更新できる、とするサイトと、更新方法はまだ発表されていない、とするサイトがある
- **公開日:** 2026年3月12日説と、2026年7月13日説がある
- **難易度:** 公式の合格率は公表されていない。「4資格の中で2番目に難しい」という受験者の感想が1件あるだけ

---

## 2. 出題範囲：全8分野（全サイトで一致）

| 分野 | 比重 | 問題数の目安 | 主な中身 |
|---|---|---|---|
| **D2 アプリと連携** | **33.1%** | 約18問 | API（メッセージ、ストリーミング、画像入力、thinking、キャッシュ、Batch API）、REST/JSON/非同期などソフトウェア開発の基礎、CLAUDE.md・settings.json、要件理解 |
| **D5 モデル選択と最適化** | **16.8%** | 約9問 | トークン、コンテキストウィンドウ、出力の非決定性、Opus/Sonnet/Haikuの使い分け、コスト管理、プロンプトキャッシュ |
| **D1 エージェントとワークフロー** | **14.7%** | 約8問 | ワークフローとエージェントの違い、サブエージェント、Agent SDK、ツール利用ループ、メモリ |
| D6 プロンプトとコンテキスト設計 | 11.0% | 約6問 | few-shot、systemとuserの使い分け、コンテキストの圧縮、構造化出力とその検証 |
| D8 ツールとMCP | 10.6% | 約6問 | Function Calling、ツールの説明文、エラー処理、ツール/Skills/MCPの使い分け、MCPサーバーの作成 |
| D7 セキュリティと安全性 | 8.1% | 約4問 | プロンプトインジェクション、信頼できない入力、個人情報、APIキー管理、hooksで危険な操作を止める |
| D3 Claude Code | 3.1% | 約2問 | CLAUDE.mdの階層、スラッシュコマンド、headlessモード |
| D4 評価・テスト・デバッグ | 2.6% | 約1問 | エラーの種類の見分け、復旧方法、トレースの読み方 |

- 問題数は「比重×53問」でサイトが計算したもの。公式の数字ではない
- **上位3分野（D2・D5・D1）で約65%** を占める
- **Claude Codeはたった3%**。名前に引っ張られて「Claude Codeの試験」と思わないこと
- この比重は**旧ガイド（v1.0、2026年7月版）** に基づいている

### 分野ごとの細目（1つのサイトによる、公式ガイドの言い換え）

**D1 エージェントとワークフロー（14.7%）**
- エージェントの構成 4.5%: ワークフローとエージェントの違い、管理役（supervisor）の構成、サブエージェント
- Claudeでのエージェント構築 5.3%: Claude Agent SDK、独自のループやハーネス、自前で動かすかAnthropicに任せるか、hooks
- エージェントのパターンとフレームワーク 4.9%: ツール利用ループ、メモリ、コンテキスト管理、Strands / LangGraph / PydanticAI

**D2 アプリと連携（33.1%）**
- Claude APIの仕組み 6.8%: メッセージ、ツール、ストリーミング、画像入力、thinking、キャッシュ、他社クラウド経由での利用、Batch API、リアルタイム処理とバッチ処理の使い分け
- ソフトウェア開発の基礎 7.4%: REST、JSON、非同期処理、バージョン管理、開発工程、コードレビュー、リファクタリング
- Claudeアプリの設計 8.6%: Claude Code / Desktop / claude.ai / API / SDK それぞれでの指示の解釈のされ方、スキーマ設計、セッションの整理、プラグイン
- 設定管理 4.1%: CLAUDE.md、settings.json、モデルのバージョン固定、プロンプトのバージョン管理
- 要件の理解 3.4%
- システムのライフサイクル 2.8%

**D3 Claude Code（3.1%）**
- ルール、スキル、コマンド、エージェント、メモリ
- セッション管理、スラッシュコマンド
- headlessモード、ストリーミングモード、autoモード
- CLAUDE.mdの階層、リポジトリの初期化、settings.json

**D4 評価・テスト・デバッグ（2.6%）**
- エラーの種類の見分け、復旧方法の選び方、トレースの読み方
- 問題が「連携コード側」か「モデルの出力側」かの切り分け

**D5 モデル選択と最適化（16.8%）**
- LLMの基礎 5.2%: トークン、コンテキストウィンドウ、サンプリング、出力の非決定性、extended thinking / adaptive thinking、effortレベル、zero-shot / few-shot
- 技術の基礎 6.1%: SDKがREST APIを包んでいる仕組み、WebSocket
- モデル選択とトレードオフ 2.7%: Opus / Sonnet / Haiku、品質・速度・コストのバランス、バージョンアップでの挙動の変化
- コストとトークン管理 2.8%: トークン数の追跡、コスト見積もり、プロンプトキャッシュ、キャッシュの区切り位置

**D6 プロンプトとコンテキスト設計（11.0%）**
- プロンプト設計 4.6%: 明確な指示、few-shot、systemとuserの置き分け、出力の制約、入力のサニタイズ
- コンテキスト設計 3.8%: コンテキストウィンドウ、不要な情報の削除、圧縮（compaction）、サブエージェントでの分離
- 出力の扱い 2.6%: 構造化出力、検証、壊れた出力にも耐えるパース

**D7 セキュリティと安全性（8.1%）**
- AIアプリのセキュリティ 3.2%: プロンプトインジェクション、ジェイルブレイク対策、信頼できない入力、情報漏えい、個人情報、認証
- ガードレールと安全な公開 2.3%: 何重ものガードレール、最小権限
- ID・シークレット・キーの管理 1.6%
- Claudeのhooks 1.0%: 危険な操作を止める

**D8 ツールとMCP（10.6%）**
- ツールの実装 4.4%: Function Calling、ツールの説明文、エラー処理、クライアント側ツールとサーバー側ツール、承認の仕組み
- エージェントのカスタマイズ 4.1%: 組み込みツール / 自作ツール / Skills / MCPサーバーの使い分け
- MCPサーバー開発 2.1%: 作成、公開、resources、prompts、stdio通信

### 出題内容でサイトが食い違う点
- **MCPサーバー:** 自分で作れる必要がある、とするサイトと、ゼロから作る力は問われない、とするサイトがある
- **D4の中心:** 「エラー対応・トレース」とするサイトと、「評価セットを作って精度を測る」とするサイトがある
- **分類の違い:** Batch APIをD2に入れるかD5に入れるか、temperatureをD5に入れるかD6に入れるか、がサイトで違う

---

## 3. 12月7日の更新について（⚠️ 要確認）
- Pearson VUEが「2026年12月7日から出題内容が更新され、比重も変わる可能性がある」と告知している、とのこと
- 新しい試験ガイドは2026年11月17日に公開されたという情報あり（未確認）
- **何が変わるかは未発表**
- 受験日によって使うガイドが変わる（Associateについて書いたサイトの情報。Developerも同じと思われる）
  - 12/7より前に受ける → 旧ガイド（v1.0）
  - 12/7以降に受ける → 新ガイド
- 今年中に受けるなら12/7以降になる可能性が高い → **新しい試験ガイドで範囲を確認する**

---

## 4. 想定されている受験者（公式ガイドの内容として、複数サイトが紹介）
- ソフトウェア開発の経験1〜5年
- ClaudeなどLLMを実際に触った経験が6か月以上
- PythonかTypeScript、REST API、CLIツールが使える
- いずれも「推奨」で「必須」ではない
- 求められる力（1サイトの表現）: アプリのコードを読み、リクエストとレスポンスの流れを追い、エラー・状態・権限・テストについて考えられること

### 自分の場合
- 経験年数は届いていないが、普段からClaude Codeを使っているのはプラス材料
- **D2の「ソフトウェア開発の基礎」（REST、JSON、非同期、バージョン管理、コードレビュー）はそれだけで7.4%**。日々の業務経験がそのまま得点につながる
- 対策サイトはPython / TypeScript前提。普段はRustなので、SDKの使い方はPythonかTypeScriptで一度触っておくと良さそう

---

## 5. 対策・勉強法

### 無料講座（Claude Academy）と分野の対応（1サイトによる対応付け）
| 講座 | 主に対応する分野 |
|---|---|
| Building with the Claude API | D2・D5・D6（**最重要**） |
| Introduction to Model Context Protocol / MCP Advanced Topics | D8 |
| Claude Code in Action / Introduction to Agent Skills / Introduction to Subagents | D1・D3・D8 |

- パートナー加盟後は、Partner Academyの公式対策コースも使える
- 各分野ごとに、Anthropicの公式ドキュメントを読むのも推奨されている

### 勉強の進め方（複数サイトのまとめ）
1. **最初に実力診断を受けて、弱い分野を知る**（第三者サイトに無料の診断あり）
2. **比重が大きい順に勉強する：D2 → D5 → D1**。正確には「比重×苦手度」で優先順位をつける
3. **試験ガイドの出題範囲（ブループリント）をしっかり読む**
4. **小さなアプリを1つ作る**（下の「手を動かす課題」）
5. **間違えた問題は全部見直す**
6. **本番と同じ形式（53問・120分）の模擬試験を解いてから予約する**
   - 不合格だと受験料がまたかかり、最低14日待つ必要があるため
   - 目安として「各分野で80%を何回か安定して取れたら」というサイトもある（そのサイト独自の基準）

### 手を動かす課題（小さなアプリに盛り込みたい要素）
- [ ] Claude APIでのメッセージ送信とストリーミング
- [ ] 自作のツール（Function Calling）1つ
- [ ] MCPサーバー1つ
- [ ] プロンプトキャッシュ（固定のsystemプロンプトに `cache_control` を付ける）
- [ ] 構造化出力と、その検証
- [ ] 外部から取ってきた内容を「信頼できない入力」として扱う
- [ ] 危険な操作をhookで止める
- [ ] リクエストID・エラーの種類・トレースを見てデバッグする
- [ ] モデルを変えて、出力とトークン数を比べる

### 公式ガイドのサンプル問題の例（⚠️ 1サイトの要約。別サイトとは内容が一致しないので参考程度に）
- 一晩で1万件の文書を安く処理したい → **Message Batches API**
- ユーザーが送ってきたWebページにプロンプトインジェクションが含まれる → **信頼できない入力として指示と分けて扱い、ガードレールやhookで防ぐ**
- 社内のREST APIを複数のエージェントから再利用したい → **MCPサーバーにする**

そのほか、出題されそうな問題のタイプとして挙げられているもの（サイト独自の例）
- 同じsystemプロンプトを繰り返し送る → プロンプトキャッシュ
- バッチ処理とリアルタイム処理の使い分け
- JSON出力が10%の確率で壊れる場合の対処
- 応答時間200ミリ秒以内という条件でのモデル選び
- APIのレート制限への対処

### よくある失敗
- 「Claude Codeの試験」だと思い込む（D3は3%しかない）
- 全分野に均等に時間をかける（比重に差がありすぎるので非効率）
- ソフトウェア開発の基礎を軽く見る
- 手を動かさずに講座や問題集だけで済ませる
- 模擬試験で安定して取れる前に予約する
- 第三者の問題集を本番そのものだと思い込む（公式とは別物で、比重も本番どおりとは限らない）
- Partner Networkへの登録が必要なことを見落とす

---

## 6. 公式で答え合わせすること
- [ ] 12/7以降の新しい試験ガイドの内容（分野・比重は変わったか）
- [ ] 試験形式（問題数・時間・合格点・価格）
- [ ] 日本語で受けられるか
- [ ] 有効期限と更新方法
- [ ] MCPサーバーを自分で作る力が問われるか
- [ ] サンプル問題の内容
- [ ] Partner Academyの対策コースの内容

---

## 参考リンク（すべて2次情報）
- [aguidetocloud: CCDV-F](https://www.aguidetocloud.com/cert-tracker/anthropic-ccdv-f/)
- [aiskillcerts: Developer の出題範囲](https://aiskillcerts.com/blog/claude-certified-developer-exam-blueprint-domain-guide)
- [aicertguides: Developer 試験ガイド](https://aicertguides.com/blog/claude-certified-developer-foundations-exam-guide)（claudecertificationguide.com からの転送先）
- [findskill.ai: 価格・形式・分野](https://findskill.ai/blog/claude-certified-developer-exam-cost-format-domains/)
- [claudearchitectcertification: CCDV-F](https://claudearchitectcertification.com/certifications/ccdv-f.md)
- [studytech.ai: Developer 試験ガイド](https://studytech.ai/blog/claude-certified-developer-foundations-exam-guide)
- [claudecertifiedarchitects: 12月の更新について](https://www.claudecertifiedarchitects.com/blog/claude-exam-update-december-2026/)
- [Whizlabs: Developer 試験ガイド](https://www.whizlabs.com/blog/claude-certified-developer-foundations-exam-guide/)
- [Pearson VUE: Anthropic](https://www.pearsonvue.com/anthropic)（試験の予約・変更・キャンセル）

---

## 7. 無料講座リンク集（✅ 公式 Claude Academy）

確認日: 2026-11-20（academy.claude.com の講座一覧ページで実在を確認）
- Claude Academy は旧名 Anthropic Academy
- 全講座の一覧: [Claude Academy: Courses](https://academy.claude.com/courses)
- 表の分野（D1〜D8）は、このメモの「2. 出題範囲」の分類。どの講座がどの分野に対応するかは、第三者サイトの対応付けと講座内容からの目安

### Developer資格のメイン講座
| 優先 | 講座 | 規模 | 主に対応する分野 | 受講 |
|---|---|---|---|---|
| ★1 | [Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api) | 67レッスン・約9時間・クイズ8 | D2・D5・D6（**最重要**） | [ ] |
| ★2 | [Introduction to Model Context Protocol](https://academy.claude.com/courses/introduction-to-model-context-protocol) | 10レッスン・約1時間 | D8 | [ ] |
| ★3 | [Model Context Protocol: Advanced Topics](https://academy.claude.com/courses/model-context-protocol-advanced-topics) | 11レッスン・約1.5時間 | D8 | [ ] |
| ★4 | [Introduction to Agent Skills](https://academy.claude.com/courses/introduction-to-agent-skills) | 6レッスン・約1時間 | D1・D8 | [ ] |
| ★5 | [Introduction to Subagents](https://academy.claude.com/courses/introduction-to-subagents) | 4レッスン・約45分 | D1 | [ ] |
| ★6 | [Claude Code in Action](https://academy.claude.com/courses/claude-code-in-action) | 9レッスン・約1時間 | D3 | [ ] |

### 補強に使えそうな講座
| 講座 | 規模 | ひとこと |
|---|---|---|
| [Tool use with the Messages API](https://academy.claude.com/courses/tool-use-with-the-messages-api) | 9レッスン・約1.5時間 | ツール利用の深掘り（D8・D2） |
| [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals) | 4レッスン・約1時間 | 評価の基本（D4） |
| [Claude Platform 101](https://academy.claude.com/courses/claude-platform-101) | 13レッスン・約1.5時間 | プラットフォームの全体像 |
| [Claude Code 101](https://academy.claude.com/courses/claude-code-101) | 12レッスン・約1.5時間 | Claude Codeの入門 |
| [AI Fluency for builders](https://academy.claude.com/courses/ai-fluency-for-builders) | 9レッスン | 開発者向けのAI活用の考え方 |
| [The AI-native SDLC playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook) | 14レッスン・約1.5時間 | AI前提の開発工程（D2のライフサイクル） |
| [Claude 101](https://academy.claude.com/courses/claude-101) | 13レッスン・約2.5時間 | Claude全般の入門 |
| [AI Fluency: Framework & Foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations) | 14レッスン・約4時間 | AI活用の基礎知識 |

### 受講前に知っておくこと
- **料金:** 講座ページに料金の記載はない。サインインは進捗を保存するためのもので、なしでも始められるらしい（確認できたのはClaude 101のページだけ）
- **Building with the Claude APIの前提:** Pythonが書けること、JSONの基礎知識、**APIキー**が必要
  - API利用料が別にかかる可能性がある → 会社のAPIキーを使えるか上司に確認する
- **ページの言語:** 英語
- Skilljar版（[Anthropic Courses](https://anthropic.skilljar.com/)）にも同じ講座がある。例: [Building with the Claude API（Skilljar版）](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## 8. 日本語対応について（⚠️ 2次情報）

確認日: 2026-11-20
- 「1. 試験形式」の表では「日本語：未確認」と書いたが、その後の検索で**日本語で受けられる可能性が高い**ことが分かった

### 見つかった情報（日本語の技術ブログ SmartScope より）
- **4試験すべて日本語で受けられる**
- Pearson VUEで申し込むときに日本語を選ぶと、問題文が日本語になる
- 日本語版の試験ガイドもある（例：Associate - Foundations の試験ガイド日本語版）

### 申し込みのときの注意
- **Pearson VUEの氏名は、本人確認書類と同じローマ字で入力する**
- 漢字やかなで入れると、確認メールなどで問題が出ることがある
- 申し込み手順は、クラスメソッドの体験記（Architect Foundations）が参考になる

### まだ確認できていないこと
- [ ] AnthropicやPearson VUEの公式ページでの対応言語の一覧
- [ ] 予約するときに、Pearson VUEの画面で日本語を選べるか

### 参考
- [SmartScope: Claude認定プログラム 4試験の違い（日本語）](https://smartscope.blog/blog/claude-certification-program-exam-take-4-exam-differences-2026/)
- [クラスメソッド: Claude Certified Architect - FoundationsをピアソンVUEから申し込んでみた](https://dev.classmethod.jp/articles/claude-certified-architect-foundations-pearson-vue/)

---

## 9. 書籍について

確認日: 2026-11-20

### 結論：公式のおすすめ書籍はなく、本はあくまで補助
- **Anthropicの推薦図書は見つからなかった**
- **この分野は変化がとても速い。** 本は出版した時点で情報が古くなり始める。試験も12/7に更新される
- 勉強の柱は **公式ドキュメント＋Claude Academyの講座＋手を動かすこと**
- 本は「全体像をつかむ」「日本語で理解を補う」ために使う

### 日本語の本
| 書籍 | 内容 | 試験との関係 |
|---|---|---|
| [実践Claude Code入門](https://gihyo.jp/dp/ebook/2025/978-4-297-15355-7)（技術評論社、2025年） | Claude Codeの基本、仕様駆動開発、MCPの活用、レビューの自動化 | D3（3%）とD8が中心。試験より、普段の業務に役立つ |
| [AWSではじめるMCP実践ガイド](https://gihyo.jp/dp/ebook/2026/978-4-297-15459-2)（技術評論社、2026年） | MCPの基礎から、AWSでのAIエージェント構築まで | D8（MCP）とD1（エージェント）の補強 |

- **Claude APIそのものを扱う日本語の本は見つからなかった**
- 試験で一番重いD2（33%）はAPIが中心なので、ここは公式ドキュメントと講座でカバーする

### 英語の本
**LLMアプリ開発全般**（特定の製品に寄らない基礎。古くなりにくい）
| 書籍 | 内容 | 試験との関係 |
|---|---|---|
| AI Engineering（Chip Huyen） | 評価、プロンプト設計、エージェント、本番運用のトレードオフ | D4・D5・D6 |
| [A Common-Sense Guide to AI Engineering](https://ingramacademic.com/products/a-common-sense-guide-to-ai-engineering-9798888651933)（Jay Wengrow、2026年） | LLMアプリをゼロから段階的に作る。プロンプト・コンテキスト設計、評価、エージェント | D1・D4・D6 |

**Claude Code・MCP寄り**（Packt社、2026年）
| 書籍 | 内容 |
|---|---|
| [The Claude Code Operating Model](https://www.packtpub.com/en-us/product/the-claude-code-operating-model-9781808082719) | Skills、MCP、Hooks、Agent SDK |
| [Build with Claude Code](https://www.packtpub.com/en-RO/product/build-with-claude-code-9781807781781) | 小さなアプリ作りから、API連携、MCPサーバーまで |

### 選ぶときの注意
- 見つかったのは出版社や販売ページの紹介文だけで、**読んだ人のレビューは確認できていない**。買う前に目次と出版日を見る
- Leanpubなどの個人出版の本はClaude専門のものが多いが、品質にばらつきがあるので慎重に選ぶ
- 会社の書籍購入制度や、O'Reillyなどの社内アカウントがあれば使う

### おすすめの使い方
1. まず公式講座の「Building with the Claude API」を進める
2. 分からないところを補う目的で、日本語の本を1冊手元に置く
3. 余裕があれば『AI Engineering』で、LLMアプリ開発の考え方を固める

### 参考
- [KDnuggets: 5 Best Books for Building Agentic AI Systems in 2026](https://www.kdnuggets.com/5-best-books-for-building-agentic-ai-systems-in-2026)（AI Engineering の紹介）
