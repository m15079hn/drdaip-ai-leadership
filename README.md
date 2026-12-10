# The Dr.daiP Method for AI Leadership

**An agent skill for running multiple AI agents as an organization, not as a pile of prompts.**

**複数のAIを、指示文の寄せ集めではなく組織として率いるためのエージェント向けスキル。**

Written in the portable SKILL.md format, so any agent runtime that reads that format can load it (it is run daily under Muse and Claude Code). Nothing in it depends on a specific model, vendor, or tool.

持ち運びのできる SKILL.md 形式で書いてあり、この形式を読めるエージェント基盤ならどれでも読み込める（日々の運用では Muse と Claude Code で使っている）。特定のモデル・提供元・道具には依存しない。

**About the name.** "Dr.daiP" is the author's public name, used on X as [@drdaip](https://x.com/drdaip).

**名前の由来**：「Dr.daiP」は作者の対外の名であり、X の [@drdaip](https://x.com/drdaip) として発信している。

## What this is

Once several AI agents do real work for you every day, the bottleneck is no longer what each agent can do. It moves to the organization around them. Who drafts and who checks? How are decisions made, and how are they actually applied? How is delegated work followed through to delivery? How do stalls get noticed? How does each agent's working knowledge stay accurate as it grows? This skill sets out that organizational layer as principles, and pairs each principle with a concrete operating form.

This is not a design drawn up in the abstract. The method comes from an environment that runs this way every day, and most of its rules were put in place after their absence caused a real failure. Most items in SKILL.md carry an anonymized account of that failure ("From practice").

## これは何か

複数のAIが毎日実務を担うようになると、ボトルネックは個々のAIの能力ではなくなり、AIを取り巻く組織の側に移る。起案と確認を誰が担うか。決定はどう下され、実際にどう適用されるか。委嘱した仕事を、届くまでどう追うか。停滞にどう気付くか。各AIの作業知識が膨らんでも、正確さをどう保つか。本スキルは、この組織の層を原則として示し、各原則に具体的な運用の形を対で付けたものである。

机上の設計ではない。毎日この形で運用している環境から取り出したものであり、多くの決めは、それが無かったために実際に起きた失敗を受けて置かれている。SKILL.md の多くの項には、その失敗を匿名化した実例を添えてある。

## What it addresses

The failures this method is built against are organizational, not technical:

- **Self-passed work.** The agent that drafted something also declares it correct, so mistakes go straight to the person who owns the work.
- **Decisions that are made but never applied.** A meeting agrees on something, the agreement stays in a document, and the same correction has to be given again.
- **Delegations that disappear.** Work is handed off with no watcher, deadline, or landing check, and nobody notices it never arrived.
- **Silent stalls between stages.** One stage finishes, the next never starts, and no status text says anything is wrong.
- **"Done" that is not done.** A tool prints "success," a file exists, a report says "complete," and nobody has looked at the real thing.
- **Swollen standing instructions.** Each agent's always-loaded knowledge keeps growing until it crowds out working context, and trimming it risks losing what matters.
- **Unmanaged usage.** Paid capacity sits idle in one place while another agent hits its limit.

## どんな課題に効くか

本手法が相手にする失敗は、技術ではなく組織の失敗である。

- **起案者による自己合格。** 起案したAIが自分で正しいと判定し、誤りがそのまま仕事の持ち主へ届く。
- **決めたが適用されない決定。** 会議で合意しても文書に残るだけで、同じ訂正を再び求めることになる。
- **消える委嘱。** 見張りも期限も着地の確認も無いまま仕事が渡され、届かなかったことに誰も気付かない。
- **工程間の無言の停滞。** 前の工程が終わっても次が始まらず、表示の上では何の異常も出ない。
- **終わっていない「完了」。** 道具は「成功」と表示し、ファイルもあり、報告は「完了」と言うが、実物を誰も見ていない。
- **常駐知識の肥大。** 各AIに常に読み込まれる知識が膨らみ続けて作業の文脈を圧迫し、削れば肝心なものを失いかねない。
- **使用量の偏り。** あるAIでは払った枠が使われずに余り、別のAIは上限に達する。

## How it is organized

The skill is written as numbered items. Each item has a principle and an "in practice" section, given in both English and Japanese. The items are grouped into nine parts:

- **Part I. Roles and supervision (items 1–4).** Separate drafting, verification, information gathering, supervision, and the principal-facing desk. Give each line of work its own supervision channel. Draw the line between what goes to the human principal and what the team decides itself.
- **Part II. Meeting discipline (items 5–10).** Decide in the meeting where an item comes up, and allow deferral only for a positive reason. Put every failure since the last meeting on the agenda, resolved ones included, so recurrences are counted. Review the decisions against past failures before closing. A meeting is complete only when its decisions have been applied and confirmed in the real thing. The next meeting does not open on top of unapplied decisions.
- **Part III. Delegation and stalls (items 11–14).** Every delegation is paired with a pickup. A silent stall between stages counts as a violation. Stalls are measured against what the requester intended. Anything stopped is watched until it restarts.
- **Part IV. Priority and allocation (items 15–16).** Sort work into priority tiers, and keep the waiting queue separate from the shelf of deliberately stopped work.
- **Part V. Maintaining memory (items 17–20).** Compress resident knowledge in four stages: freeze a quiz, build in the pull design, pass the quiz, then move the material out. Consult moved material through an index and triggers. Keep resident entries to the rule and a pointer. Approve rewrites through a ledger.
- **Part VI. Verification (items 21–23).** Check results against primary material before reporting. State the scope of every claim of completion and every negative conclusion. Protect changes to the machinery with regression tests.
- **Part VII. Instructions to staff (item 24).** Use an eleven-item template that makes an instruction complete on its own, and treat the template as a gate rather than a recommendation.
- **Part VIII. Ledgers (items 25–27).** Keep three ledgers: decisions, cost per delegation, and assets with drift detection.
- **Part IX. Usage management (items 28–29).** Manage each member's usage as a pace ratio, and arrange the restart at the moment a limit is hit.

Five threads run through all of it. Judge by the artifact, not the report. A rule is kept only once it is wired into the point of action. Every stop comes with a resume. Deferral needs a positive reason. Say what you checked.

One loop holds the method together. Failures from practice are collected and brought to the meeting, the meeting turns them into rules, and the rules are carried into the skill, its checkers, and each agent's standing knowledge. The method itself is a product of that loop.

## 構成

本スキルは番号付きの項目で書かれている。各項目は「原則」と「運用」からなり、英語と日本語を併記する。項目は次の9部に分かれる。

- **第1部 役割と監督（1〜4）**：起案・検証・情報収集・監督・責任者への窓口を分ける。業務系統ごとに監督の場を分ける。人間の責任者へ回す判断と、チームで決める判断の境界を決める。
- **第2部 会議の作法（5〜10）**：議題はそれが出た回で決め、持ち越しには積極的な理由を要する。前回以降の失敗は、解消済みも含めて全件を議題に載せ、再発を数える。閉会の前に、決定を過去の失敗に照らす。会議の完了は、決定を実物へ適用して確かめた時点とする。適用していない決定の上に、次の会議を重ねない。
- **第3部 委嘱と停滞（11〜14）**：委嘱には完了を拾う仕組みを対に置く。工程間の無言の停滞は違反として扱う。停滞かどうかは依頼者の意図で判定する。止めたものは再開まで見守る。
- **第4部 優先順位と配分（15〜16）**：仕事を優先順位の区分に分ける。ゲートが開けば流れる待ち列と、意図的に止めた停止の棚を区別する。
- **第5部 記憶の維持（17〜20）**：常駐知識の圧縮は4段（クイズの凍結→引く設計→クイズの合格→移設）で行う。移設分は索引と引き金で引く。常駐の項は「決めと参照だけ」にする。書き換えは台帳で承認する。
- **第6部 検証の作法（21〜23）**：成果は報告の前に一次資料と照合する。完了の宣言にも否定の結論にも範囲を添える。仕組みの変更は回帰で守る。
- **第7部 職員への指示（24）**：指示文だけで完結させる11項目の雛形を使い、雛形を推奨ではなく関門として扱う。
- **第8部 記録の台帳類（25〜27）**：決定台帳、委嘱ごとのコストの台帳、資産台帳とずれの検出の3つを持つ。
- **第9部 使用量の管理（28〜29）**：使用量をペース比で管理し、上限に達したその場で、リセット後の再開を段取りする。

全体を5つの筋が貫く。報告より実物。決めは接続して初めて守られる。止めたら再開を対に。持ち越しには積極的な理由が要る。確かめた範囲を言う。

全体を1つの循環がまとめている。実戦の失敗を集めて会議へ持ち込み、会議がそれを決めにし、決めをスキル・検査器・各AIの常駐知識へ運ぶ。本手法そのものが、この循環の産物である。

## Contents

- [SKILL.md](SKILL.md) — the full method: when to use it, purpose and position, where the method runs, terms, the threads and the loop that grows the method, the nine parts (items 1–29), adoption order, out-of-scope items, and how to review the method itself.
- [reference/](reference/) — filled-in templates, each referenced from the item it supports. All times and values in them are placeholders.
  - [`decision-ledger.md`](reference/decision-ledger.md) — the decision ledger: header row and one example line (item 25).
  - [`stop-shelf.md`](reference/stop-shelf.md) — the stop shelf: one example entry (item 14).
  - [`chain-registration.md`](reference/chain-registration.md) — chain registration: one example (item 12).
  - [`instruction-example.md`](reference/instruction-example.md) — the eleven-item instruction template, filled in (item 24).
  - [`cost-ledger.md`](reference/cost-ledger.md) — the cost ledger: one example line (item 26).
  - [`asset-ledger.md`](reference/asset-ledger.md) — the asset ledger and drift types (item 27).
  - [`mistake-ledger.md`](reference/mistake-ledger.md) — the mistake ledger: one example entry (items 2, 7, 21).
  - [`single-file-ledger.md`](reference/single-file-ledger.md) — all ledgers in one file for small teams (Scaling down).
  - [`compression-quiz.md`](reference/compression-quiz.md) — the compression quiz: scoring, pass line, and three sample questions (item 17).
  - [`gate-minimum.md`](reference/gate-minimum.md) — the minimum this skill assumes of any gate (Part IV).

## 収録物

- SKILL.md — 手法の正本文書。使う場面、目的と位置づけ、実行の場所による読み替え、用語、全体を貫く筋と手法を育てる循環、9部（1〜29）、導入の順序、扱わないもの、手法自体の見直し。
- [reference/](reference/) — 記入例つきの雛形。本文の該当項目から参照している。時刻と数値は全て差し込み口にしてある。
  - [decision-ledger.md](reference/decision-ledger.md) — 決定台帳の見出し行と記入例1行（25）。
  - [stop-shelf.md](reference/stop-shelf.md) — 停止の棚の記入例1件（14）。
  - [chain-registration.md](reference/chain-registration.md) — チェーン登録の記入例1件（12）。
  - [instruction-example.md](reference/instruction-example.md) — 11項目の指示の雛形の記入済み例（24）。
  - [cost-ledger.md](reference/cost-ledger.md) — コストの台帳の記入例1行（26）。
  - [asset-ledger.md](reference/asset-ledger.md) — 資産台帳の記入例とずれの種別（27）。
  - [mistake-ledger.md](reference/mistake-ledger.md) — 指摘ミス台帳の記入例1件（2・7・21）。
  - [single-file-ledger.md](reference/single-file-ledger.md) — 小規模向けの1ファイル統合台帳（小規模での軽量形）。
  - [compression-quiz.md](reference/compression-quiz.md) — 圧縮のクイズの採点・合格ライン・問いの例3問（17）。
  - [gate-minimum.md](reference/gate-minimum.md) — 本スキルがゲートに求める最小限（第4部）。

## Where to put the skill folder ／ スキルのフォルダの置き場

Put this folder, named exactly `<name>` (the `name` field; `drdaip-ai-leadership` for this skill), where your agent runtime looks for skills. Several runtimes read `.agents/skills/`; others use their own folder. Check your runtime's documentation; the list below was compiled from vendor documentation as of December 2026 and may change.

| Runtime | Project folder | Personal folder |
|---|---|---|
| Claude Code | `.claude/skills/<name>/` | `~/.claude/skills/<name>/` |
| GitHub Copilot | `.github/skills/<name>/` (`.agents/skills/` and `.claude/skills/` are also read) | `~/.copilot/skills/<name>/` |
| OpenAI Codex | `.agents/skills/<name>/` | `~/.agents/skills/<name>/` |
| Cursor | `.agents/skills/<name>/` or `.cursor/skills/<name>/` | `~/.cursor/skills/<name>/` |

Keep the folder name equal to `<name>`; some runtimes do not load a skill whose folder name differs. A subagent or custom agent may not load the skill unless its own definition names it.

本フォルダは、名前を `<name>`（frontmatter の `name`。本スキルでは `drdaip-ai-leadership`）のままにして、利用するエージェント基盤がスキルを探す場所に置く。`.agents/skills/` を読む基盤が多いが、独自のフォルダを使うものもある。上の表は2026年12月時点の各提供元の文書からまとめたもので、変わりうる。利用する基盤の文書で確かめること。フォルダ名は `<name>` と同じにする（違うと読み込まない基盤がある）。サブエージェントやカスタムエージェントは、その定義でスキルを名指ししないと読み込まないことがある。

## Using it

Copy `SKILL.md` (and `reference/` alongside it) into your agent runtime's skills directory. Rename the roles to fit your own lineup. The rules themselves are meant to be kept as they are.

Adoption order, in outline:

1. **Roles and the principal boundary (items 1–4).** Write down roles, supervision channels, and what goes to the principal.
2. **Delegation pickup and the decision ledger (items 11, 25).** From the first day, nothing is dispatched without a pickup, and nothing is decided without a ledger line.
3. **The meeting with a closing gate (items 5–10).** Start a daily meeting whose completion condition is "applied and confirmed."
4. **Stall watchers and the stop shelf (items 12–14, 16).** Add these once chains exist. Test each watcher on a stalled state and on a progressing state before trusting it.
5. **The instruction template and verification (items 21–24).** Make the template a gate, not a recommendation.
6. **Ledgers for cost, assets, and pace (items 26–28).** Add them once there is enough activity for measurement to beat impression.
7. **Memory maintenance (items 17–20).** Apply it when resident knowledge starts to crowd out working context. Never compress without the quiz and a rollback path.


## 導入の順序（概要）

1. **役割と責任者への区分（1〜4）**：役割・監督の場・責任者へ回すものを文書にする。
2. **委嘱の拾いと決定台帳（11・25）**：初日から、拾いの無い投入をせず、台帳の行の無い決定をしない。
3. **閉会ゲートつきの会議（5〜10）**：完了条件を「適用して確かめた」とする毎日の会議を始める。
4. **停滞の見張りと停止の棚（12〜14・16）**：チェーンができたら置く。止めた状態と進んでいる状態で試してから信じる。
5. **指示の雛形と検証（21〜24）**：雛形は推奨ではなく関門にする。
6. **コスト・資産・ペースの台帳（26〜28）**：実測が印象に勝つだけの稼働量が出たら置く。
7. **記憶の維持（17〜20）**：常駐知識が作業の文脈を圧迫し始めたら適用する。クイズと巻き戻しの経路なしに圧縮しない。

## Companion skill: congestion-control

This skill is the *organization* layer: who does what, how decisions are made, and how results are confirmed. Its sister skill, **[congestion-control](https://github.com/m15079hn/congestion-control)**, is the *mechanism* layer. It measures host congestion, caps concurrent work by level, and stops and resumes work safely. Gate mechanics (levels, caps, automatic release, drain) belong to congestion-control and are only referenced here; the minimum this skill assumes of any gate is summarized in [reference/gate-minimum.md](reference/gate-minimum.md). In particular, the priority tiers (item 15) and the instruction to "use everything" (item 28) rely on its caps. The two are designed to be used together, but each stands on its own.

## 姉妹スキル：congestion-control

本スキルは「組織」の層であり、誰が何を担い、どう決め、どう確かめるかを扱う。姉妹スキル **[congestion-control](https://github.com/m15079hn/congestion-control)** は「機構」の層であり、基盤の混雑を測り、段階に応じて同時実行を絞り、安全に止めて再開する。ゲートの機構（段階・上限・自動解除・ドレイン）は congestion-control の範囲であり、本スキルでは参照に留める。本スキルがどのゲートにも求める最小限は [reference/gate-minimum.md](reference/gate-minimum.md) に要約した。特に、優先順位の区分（15）と「使い切れ」の指示の扱い（28）は、その上限を前提にしている。両者は併用を想定して作ってあるが、どちらも単独で使える。

## Who this is for — and who it is not for

This is for individuals and small organizations that lead AI in production: people who keep ongoing work running with several agents and a few humans, and who have felt the organizational problems above. It is not a guide to writing a single prompt. It also does not cover credentials, connection details, the choice of specific tools or vendors, or domain expertise (legal, medical, sales, and so on). This method organizes the work; it does not supply the expertise. If you work with a single agent in one-off conversations, most of the machinery here is more than you need. The ideas worth borrowing even then are separating drafting from verification and checking results against the real thing.

## 向いている環境・向いていない環境

向いているのは、AIを実務で率いる個人と小規模組織である。複数のAIと少数の人間で仕事を継続的に回しており、上に挙げた組織の課題に覚えがある立場を想定している。単発の指示文の書き方の指南ではない。認証情報、接続の詳細、特定の道具や提供元の選び方、分野固有の専門知識（法務・医療・営業など）も扱わない。本手法は仕事を組織するものであり、専門知識そのものは提供しない。1つのAIと単発の対話だけを使う環境では、本スキルの仕組みの多くは過剰である。その場合も、起案と検証を分けることと、成果を実物で確かめることの2点は参考になる。

## License

MIT. See the `license` field in SKILL.md.

## ライセンス

MIT。SKILL.md の license 欄を参照。
