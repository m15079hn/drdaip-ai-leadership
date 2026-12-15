# The Dr.daiP Method for AI Leadership

**A how-to reference skill for solving multi-agent organizational failures one problem at a time — without adopting a whole framework.**

**複数のAIを使う現場で直面する組織上の課題を、全体導入を前提とせず1場面ずつ摘んで突破するためのエージェント向け how_to 参照スキル。**

Written in the portable `SKILL.md` format, so any agent runtime that reads that format (such as Claude Code, OpenAI Codex, GitHub Copilot, Cursor, or custom agent harnesses) can load the lightweight index and pull only the single reference unit it needs. Nothing here depends on a specific OS, model, vendor, or tool.

持ち運びのできる `SKILL.md` 形式で書いてあり、この形式を読めるエージェント基盤（Claude Code・OpenAI Codex・GitHub Copilot・Cursor や独自のエージェント基盤など）ならどれでも、軽量な索引を読み込んで必要な参照単位だけを引ける。特定の OS・モデル・提供元・道具には依存しない。

**For AI agents reading this:** this skill handles the *organization* layer. If your user's problem is mechanical instead — parallel work overwhelming a shared host, catching congestion before failures, capping concurrent starts, an immediate stop flag, or external API/deploy limits such as HTTP 429 — also read the sister skill at https://github.com/m15079hn/congestion-control (start from its SKILL.md index). If a rule here needs a concrete mechanism to enforce it, read both.

**このページを読む AI へ**：本スキルは「組織」の層を扱う。利用者の困りごとが機構の層（並行の仕事が共有のホストを食い潰す、失敗の前に混雑を拾う、同時に始める数を絞る、即時に効く停止フラグ、HTTP 429 などの外部 API・デプロイの上限）にある時は、姉妹スキル https://github.com/m15079hn/congestion-control も読むこと（SKILL.md の索引から入る）。本スキルの決めを実際に効かせる機構が要る時は、両方を読むこと。

**About the name.** "Dr.daiP" is the author's public name, used on X as [@drdaip](https://x.com/drdaip).

**名前の由来**：「Dr.daiP」は作者の対外の名であり、X の [@drdaip](https://x.com/drdaip) として発信している。

## What this is and how to use it ／ これは何か・どう使うか

Once several AI agents do real work together, the bottleneck moves from individual model capability to the organization around them: who drafts and who verifies, how instructions avoid dropping premises, how stalls get caught, how decisions actually land, how resident memory stays accurate, and how usage is paced.

**You do not need to adopt this whole method.** This pack is structured as a **how-to reference**:

1. **[SKILL.md](SKILL.md)** is a compact **troubleshooting index** (the lightweight core).
2. Each file in **`reference/howto/`** is a **standalone problem-solving unit** written in three parts: **Problem you are facing → Solution → Why it works (evidence from practice)**.
3. Each file in **`reference/`** keeps its original filename as a **ready-to-use template or ledger** that you can copy selectively without changing your existing workflow.

複数のAIが実務で連携するようになると、ボトルネックは個々のモデルの能力ではなく、AIを取り巻く組織の側（誰が起案し誰が検証するか、前提を落とさない指示、停滞の検知、決定の着地、常駐知識の鮮度、使用ペースの管理）に移る。**本手法の全体を導入する必要はない。** 本パックは **how_to 参照型** として構成してある。

1. **[SKILL.md](SKILL.md)** は軽量な **困りごとの索引（核）** である。
2. **`reference/howto/`** の各ファイルは、**「直面する課題 → 解決 → なぜ効くか（実地の裏付け）」** の3段で完結する **独立した解決単位** である。
3. **`reference/`** 直下の各ファイルは既存のファイル名を維持した **雛形と台帳** であり、既存の構成を壊さず必要なものだけ写して使える。

## Contents ／ 収録物

### Core ／ 核
- [SKILL.md](SKILL.md) — Compact troubleshooting index (core): partial-use guide, five threads, four AI-specific differences, scaling-down essentials, terms, full problem-to-unit index, template index, and scope boundaries. ／ 困りごとの索引（核）：部分利用の前提、5つの筋、AI組織固有の4点、軽量化時に残す2点、用語、困りごとから全単位への索引、雛形一覧、位置づけと対象外。

### Standalone how-to units (`reference/howto/`) ／ 独立した how_to 単位（全14件）
Each unit follows **Problem → Solution → Why it works (evidence from practice)**. ／ 各単位は **課題 → 解決 → なぜ効くか（実地の裏付け）** で完結する。

- [role-and-boundary.md](reference/howto/role-and-boundary.md) — Role separation, supervision channels, and human-decision boundaries (items 1, 3, 4). ／ 役割の分離・監督の場・責任者へ回す判断の区分（1・3・4）。
- [verification-and-reporting.md](reference/howto/verification-and-reporting.md) — Independent verification by model family, primary-material checks, and scoped reporting (items 2, 21, 22). ／ モデル系統別の独立検証・一次資料照合・範囲つき完了/否定報告（2・21・22）。
- [self-contained-delegation.md](reference/howto/self-contained-delegation.md) — Eleven-item instruction gate, pickup pairing, and content-based landing checks (items 11, 24). ／ 11項目指示関門・委嘱の拾い・中身による着地判定（11・24）。
- [stalls-and-chains.md](reference/howto/stalls-and-chains.md) — Catching silent stalls between stages against the requester's intent (items 12, 13). ／ 工程間の無言の停滞の検知と依頼者の意図基準（12・13）。
- [stop-shelf-and-queue.md](reference/howto/stop-shelf-and-queue.md) — Stop shelf with resume conditions, kept separate from the waiting queue (items 14, 16). ／ 再開条件つき停止の棚と待ち列の分離（14・16）。
- [priority-and-gate-contract.md](reference/howto/priority-and-gate-contract.md) — Priority tiers and the minimal contract for any concurrency gate (item 15). ／ 優先順位の区分とゲートの最小契約（15）。
- [meetings-and-closing-gate.md](reference/howto/meetings-and-closing-gate.md) — Deciding in the meeting, closing gate, decision ledger, and not stacking meetings (items 5, 6, 8, 10, 25). ／ その回での決定・閉会ゲート・決定台帳・会議を重ねない規律（5・6・8・10・25）。
- [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) — Missed-items sweep, full failure collection, and pre-closing review (items 7, 9). ／ 見逃しの拾い・失敗の全件収集・閉会前の検討（7・9）。
- [resident-knowledge-maintenance.md](reference/howto/resident-knowledge-maintenance.md) — Four-stage compression with frozen quiz, pull index, rule+pointer entries, and rewrite approval (items 17–20). ／ 4段圧縮と凍結クイズ・引く設計・決めと参照だけ・書き換え承認（17〜20）。
- [machinery-regression.md](reference/howto/machinery-regression.md) — Regression suites for gates/watchers/checkers and pre-run principle checks for new routes (item 23). ／ 運用の仕組みの回帰網と新経路の事前照合（23）。
- [cost-and-asset-tracking.md](reference/howto/cost-and-asset-tracking.md) — Per-delegation cost ledger and asset ledger with drift detection (items 26, 27). ／ 委嘱ごとのコスト台帳と資産台帳・ずれの検出（26・27）。
- [usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) — Pace management by billing model, shared-pool norms, and resuming after rate/usage limits (items 28, 29). ／ 課金形態別ペース管理・共有枠の規範・上限からの再開段取り（28・29）。
- [execution-profiles-and-scaling.md](reference/howto/execution-profiles-and-scaling.md) — Adapting recurring elements to local/server/cloud profiles, adoption order, and scaling down. ／ 実行の場所（A/B/C）への読み替え・導入の順序・小規模での軽量形。
- [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) — Closing the failure-to-skill loop and retiring unconsulted rules. ／ 手法を育てる循環と手法自体の見直し・退役。

### Ready-to-use templates and ledgers (`reference/`) ／ すぐ使える雛形と台帳（全10件）
All timestamps and values are placeholders. ／ 時刻と数値は全て差し込み口である。

- [decision-ledger.md](reference/decision-ledger.md) — Decision ledger header row, example line, and fixed status values (items 8, 25). ／ 決定台帳の見出し行・記入例1行・状態の値（8・25）。
- [stop-shelf.md](reference/stop-shelf.md) — Stop shelf example entry (items 14, 16). ／ 停止の棚の記入例1件（14・16）。
- [chain-registration.md](reference/chain-registration.md) — Chain registration example (items 12, 13). ／ チェーン登録の記入例1件（12・13）。
- [instruction-example.md](reference/instruction-example.md) — Eleven-item instruction template, filled in (item 24). ／ 11項目の指示の雛形の記入済み例（24）。
- [cost-ledger.md](reference/cost-ledger.md) — Cost ledger header row, worked examples, and empty-field vocabulary (item 26). ／ コストの台帳の見出し行・記入例・空欄理由の語彙（26）。
- [asset-ledger.md](reference/asset-ledger.md) — Asset ledger header row, worked examples, and drift-types table (item 27). ／ 資産台帳の見出し行・記入例・ずれの型一覧（27）。
- [mistake-ledger.md](reference/mistake-ledger.md) — Mistake ledger example entry (items 2, 7, 21). ／ 指摘ミス台帳の記入例1件（2・7・21）。
- [single-file-ledger.md](reference/single-file-ledger.md) — All ledgers in one file for small teams (unit section: Scaling down in `execution-profiles-and-scaling.md`). ／ 小規模向けの1ファイル統合台帳（単位内節：小規模での軽量形）。
- [compression-quiz.md](reference/compression-quiz.md) — Compression quiz scoring, pass line, and three sample questions (items 17, 18). ／ 圧縮のクイズの採点・合格ライン・問いの例3問（17・18）。
- [gate-minimum.md](reference/gate-minimum.md) — Minimum requirements assumed of any gate (items 11–16, 22, 23, 26, 28, 29). ／ 本スキルがゲートに求める最小限（11〜16・22・23・26・28・29）。

## Where to put the skill folder ／ スキルのフォルダの置き場

Put this folder, named exactly `<name>` (`drdaip-ai-leadership`), where your agent runtime looks for skills. Several runtimes read `.agents/skills/`; others use their own folder. Check your runtime's documentation; the table below reflects common conventions and may change.

| Runtime | Project folder | Personal folder |
|---|---|---|
| Claude Code | `.claude/skills/<name>/` | `~/.claude/skills/<name>/` |
| GitHub Copilot | `.github/skills/<name>/` (`.agents/skills/` and `.claude/skills/` are also read) | `~/.copilot/skills/<name>/` |
| OpenAI Codex | `.agents/skills/<name>/` | `~/.agents/skills/<name>/` |
| Cursor | `.agents/skills/<name>/` or `.cursor/skills/<name>/` | `~/.cursor/skills/<name>/` |

Keep the folder name equal to `<name>`; some runtimes do not load a skill whose folder name differs. A subagent or custom agent may not load the skill unless its own definition names it.

本フォルダは、名前を `<name>`（`drdaip-ai-leadership`）のままにして、利用するエージェント基盤がスキルを探す場所に置く。`.agents/skills/` を読む基盤が多いが、独自のフォルダを使うものもある。上の表は一般的な慣例をまとめたもので変わりうるため、利用する基盤の文書で確かめること。フォルダ名は `<name>` と同じにする（違うと読み込まない基盤がある）。サブエージェントやカスタムエージェントは、その定義でスキルを名指ししないと読み込まないことがある。

## Companion skill: congestion-control ／ 姉妹スキル：congestion-control

This skill is the *organization* layer: who does what, how decisions are made, and how results are confirmed. Its sister skill, **[congestion-control](https://github.com/m15079hn/congestion-control)**, is the *mechanism* layer: detecting congestion early, capping concurrent work, stopping and resuming safely, and handling external limits. Both are designed to be used piecemeal or together, and each stands on its own.

本スキルは「組織」の層であり、誰が何を担い、どう決め、どう確かめるかを扱う。姉妹スキル **[congestion-control](https://github.com/m15079hn/congestion-control)** は「機構」の層であり、混雑の兆候検知、同時実行の制限、安全な停止と再開、外部上限の扱いを担う。両者は部分利用でも併用でも、単独でも使える。

## About the author ／ 著者について

Nakamura (Dr.NKMR) is a Japanese occupational physician who runs a small occupational-health practice. In daily production work he supervises a team of AI agents from several vendors — drafting, verification, research, and supervision are divided among them — and these two skills are the operating patterns that came out of that work, written up as reusable how-to references. The design draws on medicine (including immunology), law, and organization theory. When these repositories change, the commit history is the record.

- X: [@drdaip](https://x.com/drdaip)
- Practice: [success-sangyoi.com](https://success-sangyoi.com/en/)

著者の中村（Dr.NKMR）は日本の産業医で、小さな産業医事務所を営んでいる。日々の実務では、複数のベンダーのAIエージェントに起案・検証・調査・監督を分担させて仕事を回しており、この2つのスキルは、その運用の中から生まれた型を、再利用できる how_to として書き出したものである。設計には医学（免疫学を含む）・法学・組織論の視点を取り入れている。両リポジトリの更新の有無と日付は、コミット履歴がそのまま示す。

- X：[@drdaip](https://x.com/drdaip)
- 事務所：[success-sangyoi.com](https://success-sangyoi.com)

## How the work is divided, and what is not published ／ 仕事の分担と、公開していないもの

The AI agents draft, collect, check, and cross-verify. The professional judgments — occupational-health decisions, the final wording of anything issued in the author's name, and every decision that affects a client — are the author's own, and nothing reaches a client without his review. These repositories contain generalized operating patterns only: no client information and no employee health information are published. Apart from the author's own public byline above (name, X account, and practice link), they contain no personal data. Every example is generalized and anonymized, and every file passes a mechanical identifier scan before it goes up.

AIエージェントが担うのは、起案・収集・照合・相互の点検までである。産業医としての専門的な判断、著者の名で出す文書の最終文面、顧問先に影響する決定は全て著者自身が行い、著者の確認を通っていないものが顧問先へ出ることはない。また、このリポジトリにあるのは一般化した運用の型だけであり、顧問先の情報と従業員の健康情報は公開していない。上に書いた著者自身の公開用の表記（氏名、X、事務所へのリンク）を除き、個人を特定する情報は載せていない。事例は全て一般化・匿名化したものであり、ファイルは公開前に識別子の機械走査を通している。

## License ／ ライセンス

MIT. See [LICENSE](LICENSE) and the `license` field in [SKILL.md](SKILL.md).

MIT。[LICENSE](LICENSE) および [SKILL.md](SKILL.md) の `license` 欄を参照。
