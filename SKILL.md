---
name: drdaip-ai-leadership
description: "How-to reference for solving multi-agent organizational failures piecemeal on any OS or runtime. Use for one specific problem -- self-passed work, missing delegation criteria, silent stalls, unapplied decisions, forgotten stops, priority inversion, bloated resident instructions, unverified claims, unmeasured overhead, or usage limits -- without adopting a whole framework. Not for single prompts or host concurrency mechanics."
license: MIT
---
# The Dr.daiP Method for AI Leadership

**A how-to reference index for solving multi-agent organizational failures one problem at a time — without rebuilding your existing setup.**

**複数のAIを使う現場で直面する組織上の課題を、既存の構成を壊さず1場面ずつ摘んで突破するための how_to 参照索引。**

- **Updated as the method changes:** the canonical source is https://github.com/m15079hn/drdaip-ai-leadership. It is a living document, not a finished one, and it is updated as the method changes. Before relying on a local copy, check the source for a newer version. ／ **更新は入る**：正本は https://github.com/m15079hn/drdaip-ai-leadership である。完成したものではなく、手法が変わるたびに更新される。手元の写しで判断する前に、正本に新しい版が出ていないか確かめること。
- **Read the sister skill when the problem is mechanical:** if the problem in front of you lies in the mechanism layer, this skill covers it only in general terms. That layer covers parallel work overwhelming a shared host, catching congestion before tasks start failing, capping how many tasks may start at once, a local stop flag that takes effect immediately, and external API or deploy limits (HTTP 429 and similar). In that case, read the SKILL.md index of the sister skill at https://github.com/m15079hn/congestion-control and open the matching unit. If a rule here (for example, a gate or pacing rule) needs a concrete mechanism to enforce it, read both. ／ **機構の問題なら姉妹スキルも読むこと**：目の前の困りごとが機構の層にある時は、本スキルは一般的な言葉でしか扱わない。機構の層とは、並行の仕事が共有のホストを食い潰す、失敗が出る前に混雑を拾う、同時に始める仕事の数を絞る、即時に効くローカルの停止フラグ、外部 API やデプロイの上限（HTTP 429 など）、といった問題である。その時は姉妹スキル https://github.com/m15079hn/congestion-control の SKILL.md（困りごとの索引）を読み、該当する単位を開くこと。本スキルの決め（ゲートやペース管理など）を実際に効かせる機構が要る時は、両方を読むこと。

The English text is authoritative; the Japanese text runs in parallel. ／ 英語を正文とし、日本語は併記とする。

## How to use this skill (pick only what you need) ／ 使い方（必要な単位だけ摘んで使う）

- **Do not adopt everything.** You do not need to install a whole framework, hold daily meetings, or keep many ledgers. Open **only the single how-to unit** that matches the problem you are facing right now, apply or cite its solution, and leave the rest untouched. Intended for teams running multiple AI agents or recurring jobs — **not for writing a single prompt**.
- **OS- and runtime-agnostic.** Nothing here depends on a specific OS, model, vendor, scheduler, or agent runtime (CLI, IDE, local machine, always-on server, or cloud). Every recurring element can be adapted to your execution profile ([execution-profiles-and-scaling.md](reference/howto/execution-profiles-and-scaling.md)).
- **Every how-to unit stands on its own.** Each file under `reference/howto/` follows the same structure: **Problem you are facing → Solution → Why it works (evidence from practice)**. Where an item comes from a documented failure, the anonymized account ("From practice") is included; where a rule rests on design reasoning or external evidence without a standalone incident, the unit says so explicitly. Numbered references (items 1–29) are cross-unit rule IDs; look up any number in the **Items** column of the index below to open its unit.

- **全体を導入する前提ではない。** 仕組み全体を入れたり、毎日の会議や多数の台帳を揃えたりする必要はない。いま直面している困りごとに当たる **how_to 単位を1つだけ開き**、解決策を引用・適用し、既存の運用構成は壊さない。複数のAIや定期仕事を運用する現場を対象としており、**単発の指示文（プロンプト）の書き方指南ではない**。
- **OS・実行環境を問わない。** 特定の OS・モデル・提供元・スケジューラ・エージェント基盤（CLI・IDE・手元の機械・常時起動ホスト・クラウド）に依存しない。繰り返しの要素は利用環境に合わせて読み替えられる（[execution-profiles-and-scaling.md](reference/howto/execution-profiles-and-scaling.md)）。
- **各単位はそれだけで読める。** `reference/howto/` 配下の各ファイルは **「直面する課題 → 解決 → なぜ効くか（実地の裏付け）」** で統一してある。記録で裏付けられる項には匿名化した実例を添え、単独の実例が無く設計上の理由や外部の実験に基づく項・単位はその旨を明記している。括弧内の番号（1〜29）は全単位を通した項目の通し番号であり、下の索引の「項目・節」列から該当単位を引ける。

## Five threads and four AI-specific differences ／ 全体を貫く5つの筋とAI組織固有の4点

1. **The artifact over the report** ／ **報告より実物** (items 2, 12, 21).
2. **A rule is kept only once it is wired in** ／ **決めは接続して初めて守られる** (items 8, 11, 23).
3. **Every stop comes with a resume** ／ **止めたら再開を対に** (items 11, 14, 16).
4. **Deferral needs a positive reason** ／ **持ち越しには積極的な理由が要る** (items 5, 6, 10).
5. **Say what you checked** ／ **確かめた範囲を言う** (item 22).

**When scaling down a multi-unit setup, do not drop these two ／ 複数単位を軽量化するときも残すべき2点**：Pair every delegation with a pickup and content-based landing check ([self-contained-delegation.md](reference/howto/self-contained-delegation.md)), and check results against primary material before reporting ([verification-and-reporting.md](reference/howto/verification-and-reporting.md)). ／ 委嘱の拾い・中身での着地確認と、報告前の一次資料照合の2点（小規模での軽量化時の最小限）。

**Why AI teams differ from human organization theory ／ 人間の組織論と違う4点：**
- Independent opinions are counted by **model family**, not headcount (item 2). ／ 独立した意見は人数ではなく**モデルの系統の数**で数える（2）。
- An agent knows only what is loaded into its context; knowledge must be kept resident or made pullable on purpose (items 17–19). ／ 職員は文脈に読み込まれたものしか知らないため、知識は意図して常駐させるか引ける形にする（17〜19）。
- Capacity is bounded by a budget, rate limit, or resetting usage allowance, and pacing must match the billing model (item 28). ／ 働ける量は予算・レート制限・使用枠で限られ、課金形態に合わせてペースを管理する（28）。
- Discussion between AI members does not deepen with time; postponing it gains nothing (item 5). ／ AI同士の議論は時間を置いても深まらず、延期しても得るものは無い（5）。

## Terms ／ 基本用語

| Term | Meaning | 用語 | 意味 |
|---|---|---|---|
| Principal | The human who owns the work, requests it, and holds final authority | 責任者 | 仕事の持ち主であり、依頼し、最終判断を持つ人間 |
| Staff (member) | An AI member of the organization with a defined role | 職員 | 組織の一員として役割を定めたAI（英語では1人を member） |
| Front desk | The member that talks to the principal, receives work, and verifies work it did not draft | 窓口 | 責任者とのやり取り・受け取りと、自分が起案していない成果の検証を担う職員 |
| Supervision channel | Dedicated place (thread, room, log) collecting reports for one member or line of work | 監督の場 | 1人の職員または1つの業務系統の報告を集める専用の場（スレッド・部屋・ログ等） |
| Chain | Sequence of stages where one stage's output starts the next | 工程の連なり（チェーン） | 前の工程の成果が次の工程の開始になる一連の工程 |
| Routine check | Short recurring review (e.g., hourly) of pace, stalls, and allocation | 定例点検 | 使用ペース・停滞・配分を短い周期で見る点検（例：毎時） |
| Meeting | Recurring decision session (e.g., daily or per work cycle), plus ad hoc sessions | 会議 | 定期の決定の場（例：毎日、または作業周期ごと）および臨時回 |
| Resident knowledge | Instructions and memory always loaded into a member's context | 常駐知識 | 職員の文脈へ常に読み込まれる指示と記憶 |
| Primary material | The actual message, file, record, or output — not a summary of it | 一次資料 | 要約ではない実物（メッセージ・ファイル・記録・出力そのもの） |
| Gate | Mechanism or human dispatch check that decides whether a new task may start under load or limits | ゲート | 負荷や上限のもとで新規の投入を開始してよいかを判定する機構または人手の確認 |

## Troubleshooting index (pick the unit matching your problem) ／ 困りごとの索引（場面から1単位を選ぶ）

| Problem you are facing ／ 直面している困りごと | Core move ／ 解決の要旨 | How-to unit (standalone) ／ how_to 単位（単独利用可） | Items ／ 項目・節 |
|---|---|---|---|
| Roles blur, channels flood the top room, or team-decidable choices stall awaiting the human ／ 起案・検証・監督が混ざる、報告が上位の場へ溢れる、チームで決める件が人間待ちに滞留する | Enforce boundaries in tools/permissions, route reports by line of work, and define the human-decision envelope in advance | [role-and-boundary.md](reference/howto/role-and-boundary.md) | 1, 3, 4 |
| Drafters self-pass errors, "done" is claimed without checking artifacts, time zones or counts are misreported, or negatives lack scope ／ 自己合格で誤りが抜ける、実物を見ずに完了宣言する、時刻・件数の誤報や範囲の無い否定結論が出る | Separate drafter from verifier by model family, check primary material, take fresh evidence, and state the checked scope | [verification-and-reporting.md](reference/howto/verification-and-reporting.md) | 2, 21, 22 |
| Delegations to memoryless agents miss criteria/constraints, vanish silently, or treat error files as success ／ 記憶を持たないAIへの委嘱で前提や完了条件が落ちる、委嘱が消える、エラー出力を成功と誤認する | Gate every dispatch with the 11-item template (5 machine-checked headings) and pair it with a content-based landing check and pickup | [self-contained-delegation.md](reference/howto/self-contained-delegation.md) | 11, 24 |
| Multi-stage work stalls silently at handoffs, or recurring work slips below the requester's intended cadence ／ 工程の継ぎ目で無言の停滞が起きる、依頼者の望む頻度で回っていない | Put artifact-based watchers on every handoff seam and judge stalls strictly against the requester's recorded intent and success state | [stalls-and-chains.md](reference/howto/stalls-and-chains.md) | 12, 13 |
| Stopped jobs stay frozen after recovery, or stopped work gets confused with the normal waiting queue ／ 止めた仕事が回復後も放置される、待ち列と意図的停止が混ざって見分けがつかない | Register every stop on a stop shelf with a machine-checkable resume condition and watcher, kept strictly separate from the waiting queue | [stop-shelf-and-queue.md](reference/howto/stop-shelf-and-queue.md) | 14, 16 |
| Background work overtakes urgent requests when capacity is scarce, or you need a minimal gate contract ／ 並行枠の取り合いで裏の継続生産が緊急依頼を追い越す、ゲートに求める最小要件を決めたい | Assign priority tiers by work nature (excluding always-on essential tasks and pre-approved incident-recovery work) and apply the G1–G10 gate contract | [priority-and-gate-contract.md](reference/howto/priority-and-gate-contract.md) | 15 |
| Meetings defer items endlessly, decisions stay unapplied in docs, or new meetings stack on unapplied ones ／ 会議で先送りが続く、決定が文書止まりで適用されない、未適用のまま次の会議が開く | Allow deferral only for positive reasons, require real-world confirmation at the closing gate, track one decision per ledger row, and never stack meetings | [meetings-and-closing-gate.md](reference/howto/meetings-and-closing-gate.md) | 5, 6, 8, 10, 25 |
| Known failures recur unnoticed, self-reviews omit sharp reprimands, or new decisions repeat old mistakes ／ 同じ失敗が再発する、自己点検が痛い叱責を落とす、決定前に既知の失敗と照らせていない | Collect every failure (including resolved ones), run a missed-items sweep, classify multi-agent failure modes, and run a closing review | [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) | 7, 9 |
| Always-loaded instructions bloat context, trimming risks losing rules, or edits/status lines go stale or unrecorded ／ 常駐知識が肥大して文脈を圧迫する、圧縮で情報を失う、古い状態文や無記録の書き換えが起きる | Compress in 4 stages (freeze quiz → pull index → pass with zero guessing → move), keep resident items to rule+pointer with as-of, and gate rewrites with approval | [resident-knowledge-maintenance.md](reference/howto/resident-knowledge-maintenance.md) | 17, 18, 19, 20 |
| Changing a gate, watcher, checker, or adding a new route breaks an older rule or fails in live operation ／ 見張り・ゲート・検査器・新経路を変えたら既存の決めが壊れた、試験通過後に実地で効かなかった | Guard machinery changes with a regression suite tied to decisions, check new routes against standing principles, and mark changes unverified until live observation | [machinery-regression.md](reference/howto/machinery-regression.md) | 23 |
| Operational changes are judged by impression, or scripts/jobs/ledgers drift out of sync with reality ／ 運用変更の効果を印象で判断している、稼働中のジョブ・スクリプトと台帳がずれている | Log one cost row per delegation without inventing values, register every operational asset, and run scheduled drift detection | [cost-and-asset-tracking.md](reference/howto/cost-and-asset-tracking.md) | 26, 27 |
| Paid allowance expires unused, budgets overrun, shared pools drain, or limit-stopped work stays stuck after reset ／ 定額枠が余る、予算を超過する、共有枠を食い潰す、上限で止まった仕事がリセット後も再開しない | Track pace ratio by billing model, govern shared pools with short written norms and named duty holders, plus a per-member ceiling that does not reserve the whole pool, and register reset wake-ups immediately | [usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) | 28, 29 |
| You run on a sleeping laptop, always-on host, or cloud runs, or want a lightweight setup for a small team ／ 手元PCの休止・常時起動ホスト・クラウド実行へ読み替えたい、小規模で軽く始めたい | Map each recurring element to execution profiles A/B/C, adopt in order, or scale down containers (single-file ledger, checklist) without dropping core rules | [execution-profiles-and-scaling.md](reference/howto/execution-profiles-and-scaling.md) | Unit sections: Profiles / Adoption / Scaling |
| Rules stop feeding back into skills/checkers after failures, or obsolete rules linger unread ／ 失敗からスキルや検査器へ還流する循環が切れている、使われなくなった決めが形骸化して残る | Close the failure-to-skill loop at every meeting and periodically prune or retire unconsulted rules with recorded reasons | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) | Unit sections: Loop / Four functions / Review |

## Ready-to-use templates and ledgers ／ すぐ使える雛形と台帳（`reference/`）

All timestamps and values in these templates are placeholders. Copy only the templates you need. ／ 時刻と数値は全て差し込み口である。必要なものだけを写して使う。

| Template ／ 雛形 | Purpose ／ 用途 | Related items ／ 関連項目 |
|---|---|---|
| [decision-ledger.md](reference/decision-ledger.md) | Decision ledger header, example row, and 6 fixed English status values ／ 決定台帳の見出し・記入例・状態の語彙 | 8, 25 |
| [mistake-ledger.md](reference/mistake-ledger.md) | Mistake ledger header, example row, and wiring status ／ 指摘ミス台帳の見出し・記入例・接続状態 | 2, 7, 21 |
| [instruction-example.md](reference/instruction-example.md) | Filled-in 11-item self-contained instruction example ／ 11項目指示雛形の記入済み例 | 24 |
| [chain-registration.md](reference/chain-registration.md) | Multi-stage chain registration with handoffs and watcher spec ／ チェーン登録の記入例（受け渡しと見張り仕様） | 12, 13 |
| [stop-shelf.md](reference/stop-shelf.md) | Stop-shelf entry with machine-checkable resume condition ／ 停止の棚の記入例（再開条件と見張り付き） | 14, 16 |
| [gate-minimum.md](reference/gate-minimum.md) | Minimum requirements (G1–G10) and environment-relative number setting for any gate ／ どのゲートにも求める最小要件と数値の決め方 | 11–16, 22, 23, 26, 28, 29 |
| [compression-quiz.md](reference/compression-quiz.md) | Scoring rules, pass line (80%+, 0 guessing), and 3 sample questions ／ 圧縮クイズの採点・合格ライン・問いの例3問 | 17, 18 |
| [cost-ledger.md](reference/cost-ledger.md) | Cost ledger header, worked examples (measured & substitute), and empty-field vocabulary ／ コスト台帳の見出し・記入例・空欄理由語彙 | 26 |
| [asset-ledger.md](reference/asset-ledger.md) | Asset ledger header, worked examples, status vocabulary, and drift-types table ／ 資産台帳の見出し・記入例・ずれの型一覧 | 27 |
| [single-file-ledger.md](reference/single-file-ledger.md) | Lightweight all-in-one ledger with `type` column for small teams ／ 小規模向けの1ファイル統合台帳 | Unit section: Scaling down |

## Position, out of scope & companion skill ／ 位置づけ・扱わないもの・姉妹スキル

- **Organization layer ／ 組織の層**：This skill covers the **organization layer** (roles, decisions, verification, delegation, ledgers). It refers to low-level mechanism controls (queuing, rate limiting, gates) only in general terms (via [gate-minimum.md](reference/gate-minimum.md)) and works with whatever queuing, rate limiting, or manual pacing your environment provides. ／ 本スキルは**組織の層**（役割・決定・検証・委嘱・台帳）を扱う。低水準の機構（待ち列・レート制限・ゲート）は一般的な言葉でのみ参照し（[gate-minimum.md](reference/gate-minimum.md)）、環境が備えるどの待ち列・レート制限・人手の調整とも組んで使える。
- **Out of scope ／ 扱わないもの**：Low-level execution and congestion mechanics (concurrency caps, rate limits, gate internals, automatic release, draining work in flight); executable automation scripts or watchers (this skill provides prose principles and templates only); credentials, connection details, and vendor/tool selection; domain-specific expertise (legal, medical, sales, etc.). ／ 低水準の実行と混雑の機構（同時実行上限・レート制限・ゲート内部実装・自動解除・ドレイン）、自動化の実行スクリプトや見張りコードの同梱（本スキルは原則・手順・雛形のみを提供）、認証情報・接続詳細・道具や提供元の選び方、分野固有の実務専門知識（法務・医療・営業など）。
- **Companion skill ／ 姉妹スキル**：**[congestion-control](https://github.com/m15079hn/congestion-control)** covers the *mechanism* layer (detecting congestion early, gating parallel dispatch, local stop flags, and external-limit handling). Both skills stand alone and can be used piecemeal or together. ／ 「機構」の層を扱う姉妹スキル。単独でも併用でも、部分利用で使える。
