# Claude資格 下調べメモ

調査日: 2026-11-20

## 前提・現状
- 会社は現在 **Claude Partner Network に申請中**
- 審査が通ったら、上司から公式情報をもらえる予定
- それまでは2次情報で下調べを進める → **公式情報が来たら答え合わせをする**

> ⚠️ このメモの情報は2種類ある
> - ✅ **公式**: claude.com / anthropic.com で確認できたもの
> - ⚠️ **2次情報**: 第三者サイトの情報。数字の出所が不明確なものもあるので目安として扱う

---

## 1. 資格の種類（✅ 公式）

| 資格名 | 対象 | 内容 |
|---|---|---|
| Claude Certified **Associate**: Foundations | コンサルタント、PL、ビジネス職・技術職の両方 | Claude案件に関わる人全般 |
| Claude Certified **Developer**: Foundations | Claudeでアプリを作るエンジニア | Claude API、ツール利用、エージェント開発 |
| Claude Certified **Architect**: Foundations | エージェントシステムを設計・構築するソリューションアーキテクト | 最初の資格（2026年3月公開）。Claude Code / Agent SDK / API / MCP |
| Claude Certified **Architect**: Professional | 上級者 | 連携アーキテクチャ、ガバナンス、評価。大企業規模 |

### 共通ルール（✅ 公式）
- **受験資格:** Claude Partner Network の加盟企業に所属している人だけ。企業の加盟は無料
- **受験方法:** 監督付きの試験で、Pearsonが実施。開始前に本人確認あり
- **合格すると:** Credly のデジタルバッジがもらえる
- **レベル:** 「どの道も基礎（Foundations）レベルから始まり、上級（Professional）へ進む」とされている
  - ただし、Foundations合格がProfessionalの受験条件だとは明記されていない
- **会社にとって:** 資格を持つ人の数が、パートナーのティア（会社のランク）判定に使われる
- **対策コース:** 各資格の対策コースが Anthropic Partner Academy にある

---

## 2. 各資格の詳細（⚠️ 2次情報）

| | Associate 基礎 (CCAO-F) | Developer 基礎 (CCDV-F) | Architect 基礎 (CCAR-F) | Architect Professional (CCAR-P) |
|---|---|---|---|---|
| 価格 | $99 | $125 | $125（2026/6/30に$99から値上げ） | $175 |
| 問題数・時間 | 60問・120分 | 53問・120分 | 60問・120分 | 63問・120分 説と170分 説がある |
| 合格点 | 1000点中720 | 720 | 720 | 不明 |
| 出題範囲の数 | 7分野 | 8分野 | 5分野 | 5分野 説と7分野 説がある |
| 一番重い分野 | 出力の評価・検証 (21%) | アプリと連携 (33.1%) | エージェント設計 (27%) | 連携 (Integration) |

- 形式は選択式とシナリオ問題。試験中は資料持ち込み不可
- 登録は会社のメールアドレスで行う
- 公式の模擬試験はない（ただし、試験ガイドにサンプル問題が載っているという情報あり）

### Architect Foundations の出題範囲（複数サイトで一致）
| 分野 | 比重 |
|---|---|
| エージェントの設計とオーケストレーション | 27% |
| Claude Codeの設定とワークフロー | 20% |
| プロンプトエンジニアリングと構造化出力 | 20% |
| ツール設計とMCP連携 | 18% |
| コンテキスト管理と信頼性 | 15% |

### Developer Foundations の出題範囲（一部のみ判明）
- アプリと連携: 33.1%
- エージェントとワークフロー: 14.7%
- Claude Code: 3.1%（2問ほど）
- 残り5分野は不明
- ⚠️ **2026年12月7日から出題内容が更新される**という情報あり

### Associate Foundations の出題範囲（一部のみ判明）
- 出力の評価・検証: 21%
- リスクと責任ある利用: 15%
- プロンプト: 14%
- トラブルシュートと最適化: 10%
- 残りは不明

### Architect Professional
- Architect基礎は受験条件ではない、とするサイトが多い
- 有効期限は12か月という情報あり
- 判明している分野: 連携 19%、ソリューション設計 17%、評価・テスト・最適化 16%、モデル・プロンプト・コンテキスト設計 13% など

### 更新（再認定）
- 期限内なら無料・監督なしの簡易テストで更新でき、期限切れなら有料の本試験を受け直す、という情報あり（未確認）

---

## 3. プログラマ（新人）ならどれを受けるか

**→ おすすめは Developer: Foundations (CCDV-F)**

### 理由
- 公式でも「Claudeでアプリを作るエンジニア向け」とされている
- 出題の中心がClaude API・ツール利用・エージェント開発で、実装の知識が活きる
- 基礎（Foundations）レベルなので、設計の実務経験がなくても勉強で追いつける

### ほかの資格との比較
| 資格 | 新人プログラマ向きか | 理由 |
|---|---|---|
| Associate | △ | 対象はコンサルタントやPL。ビジネス寄りの内容 |
| **Developer** | ◎ | 実装者向け。業務に直結する |
| Architect 基礎 | ○（2つ目に） | システム全体の設計者向け。設計経験がないと、シナリオ問題で判断に迷いやすい |
| Architect Professional | ✕（今は） | 大企業規模の設計・ガバナンスが範囲。経験を積んでから |

ステップのイメージ: **Developer → Architect 基礎 → Professional**

---

## 4. 今すぐできること：無料の Claude Academy
- 旧名は Anthropic Academy。今は academy.claude.com
- **メールアドレスだけで登録でき、パートナー審査は不要**
- 講座の順番は自由。修了証ももらえる（公式資格とは別物）

### Developer狙いの場合のおすすめ順
1. **Building with the Claude API**: 最重要。APIの基本とツール利用
2. **Introduction to Model Context Protocol**（＋上級編）
3. **Introduction to Agent Skills**
4. **Claude Code in Action**: 動画約1時間とクイズ。出題比重は小さめだが、日々の作業効率にも効く

講座を受けるだけで終わらせず、**APIを叩く小さなツールを作ってみる**のが一番の対策。
（Rustで書く場合、公式SDKはないので、非公式クレートかHTTPを直接叩く形になる）

---

## 5. 学習ロードマップ
1. **今〜審査待ちの間：共通の土台を作る**
   - Claude Academyの無料講座を受ける
   - 普段の作業でClaude Codeの機能（CLAUDE.md、フック、スキル、MCP）を意識して使ってみる
2. **審査が通ったら：受ける資格を決め、答え合わせをする**
   - 公式の試験ガイドで、出題範囲と比重を確認する
   - このメモと違う部分にマークをつける（裏どりの練習）
   - Partner Academyの公式対策コースを受ける
3. **試験前：分野ごとに仕上げる**
   - 比重が大きい分野から、手を動かして復習する
   - 模擬試験（第三者製）で、苦手な分野を見つける

---

## 6. 上司に確認すること
- [ ] Partner Networkの審査状況
- [ ] 会社としてどの資格を取ってほしいか（ティア判定でカウントされる資格はどれか。Associateは対象外という説あり）
- [ ] 受験費用は会社負担か
- [ ] 受験時期（Developerは12/7に出題内容が更新されるという情報あり）

## 7. 公式で答え合わせすること
- [ ] 試験コード、価格、問題数、時間、合格点
- [ ] 各資格の出題範囲と比重（特にDeveloperの全8分野）
- [ ] Professionalの受験条件
- [ ] 有効期限と更新の方法
- [ ] ティア判定でカウントされる資格

---

## 参考リンク

### ✅ 公式
- [Four role-based certifications（claude.com, 2026/7/23）](https://claude.com/resources/articles/four-role-based-claude-certifications)
- [$100 million for the Claude Partner Network（anthropic.com, 2026/3/12）](https://www.anthropic.com/news/claude-partner-network)
- [Claude Partners](https://claude.com/partners)
- [Partner Academy: 資格一覧](https://anthropic-partners.skilljar.com/page/partner-certifications) / [FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications) / [Architect Foundations 対策コース](https://anthropic-partners.skilljar.com/page/claude-certified-architect-foundations-prep-courses)（パートナー向け。今は閲覧不可）
- [Anthropic Academy](https://anthropic.skilljar.com/)

### ⚠️ 2次情報
- [DEV Community: Architect試験の5分野](https://dev.to/aws-builders/the-claude-certified-architect-exam-5-domains-6-scenarios-and-everything-you-need-to-know-4le3)
- [lowcode.agency: CCA-F 試験ガイド](https://www.lowcode.agency/blog/how-to-become-claude-certified-architect)
- [datastudios.org: Architect 価格・形式](https://www.datastudios.org/post/how-to-become-a-claude-certified-architect-current-access-path-partner-requirements-preparation)
- [kpexpert.com: 8週間学習ロードマップ](https://www.kpexpert.com/blog/claude-certified-architect-exam-study-roadmap)
- [claudelog.com: 資格の種類](https://claudelog.com/faqs/what-are-claude-certifications/)
- [trainingcamp.com: 4資格の解説](https://trainingcamp.com/articles/claude-certifications-explained-all-four-anthropic-exams-costs-and-who-can-take-them/)
- aguidetocloud: [CCDV-F](https://www.aguidetocloud.com/cert-tracker/anthropic-ccdv-f/) / [CCAO-F](https://www.aguidetocloud.com/cert-tracker/anthropic-ccao-f/) / [CCAR-P](https://www.aguidetocloud.com/cert-tracker/anthropic-ccar-p/)
- Tutorials Dojo: [CCDV-F](https://tutorialsdojo.com/ccdv-f-claude-certified-developer-foundations-study-guide/) / [CCAO-F](https://tutorialsdojo.com/ccao-f-claude-certified-associate-foundations-study-guide/) / [CCAR-P](https://tutorialsdojo.com/ccar-p-claude-certified-architect-professional-study-guide/)
- [aiskillcerts: Developer の出題範囲](https://aiskillcerts.com/blog/claude-certified-developer-exam-blueprint-domain-guide)
- claudecertificationguide: [Associate](https://claudecertificationguide.com/blog/claude-certified-associate-foundations-exam-guide) / [Professional](https://claudecertificationguide.com/blog/claude-certified-architect-professional-exam-guide)
- [Whizlabs: CCAR-P](https://www.whizlabs.com/blog/ccar-p-exam-guide/)
- [Claude Academy 26講座の紹介](https://pasqualepillitteri.it/en/news/12081/claude-academy-live-free-courses-learn-claude)
- [DEV: Anthropic Academy 無料講座](https://dev.to/amareswer/anthropic-academy-free-claude-courses-and-certificates-22ki)
