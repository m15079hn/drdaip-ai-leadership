---
name: drdaip-ai-leadership
description: "Method for leading several AI agents as an organization. Use when a person or small team runs ongoing work through multiple agents and needs to separate drafting from verification, write self-contained delegations, report results with their scope, catch silent stalls, close meetings with decisions applied, shelve stopped work with a resume condition, set priority tiers, maintain resident knowledge, or pace usage against a budget. Not for single prompts or concurrency control."
license: MIT
---
# The Dr.daiP Method for AI Leadership

**An agent skill for running multiple AI agents as an organization, not as a pile of prompts.**

**複数のAIを、指示文の寄せ集めではなく組織として率いるためのエージェント向けスキル。**

The English text is authoritative; the Japanese text runs in parallel. ／ 英語を正文とし、日本語は併記とする。

Written in the portable SKILL.md format, so any agent runtime that reads that format can load it. Nothing here depends on a specific model, vendor, or tool.

持ち運びのできる SKILL.md 形式で書いてあり、この形式を読めるエージェント基盤ならどれでも読み込める。特定のモデル・提供元・道具には依存しない。

## Purpose ／ 目的

Once several AI agents do real work for you every day, the bottleneck is no longer what each agent can do. It is the organization around them: who drafts and who checks, how decisions are made and actually applied, how delegated work is followed to delivery, how stalls get noticed, how each agent's working knowledge stays accurate as it grows, and how usage is paced against the budget. This skill sets out that organizational layer as principles, each paired with a concrete operating form.

複数のAIが毎日実務を担うようになると、ボトルネックは個々のAIの能力ではなくなる。起案と確認を誰が担うか、決定がどう下され実際に適用されるか、委嘱した仕事が届くまでどう追うか、停滞にどう気付くか、各AIの作業知識が膨らんでも正確さを保てるか、使用量を予算に照らしてどう均すか、という組織の側に移る。本スキルは、この組織の層を原則として示し、各原則に具体的な運用の形を対で付けたものである。

This is not an abstract design. It comes from an environment that runs this way every day, and most rules were put in place after their absence caused a real failure. Where the record supports it, an item carries an anonymized account of that failure under "From practice." Items without one either have no originating failure documented well enough to cite, or were adopted on design grounds.

机上の設計ではない。毎日この形で運用している環境から取り出したものであり、多くの決めは、それが無かったために実際に起きた失敗を受けて置かれている。記録で裏付けられる項には、その失敗を匿名化して「実例」として添えた。実例の無い項は、もとになった失敗が引用できるほど記録されていないか、設計上の理由で置いたものである。


## When to use ／ 使う場面

Use this skill when one person or a small team keeps real work running through several AI agents and needs any of the following. The numbers point to the items that handle each.

- Separate drafting from verification, and count independent opinions by model family (1–3).
- Decide what goes to the principal and what the team settles (4).
- Run a meeting whose decisions are applied and confirmed before it closes (the closing gate), with every failure since the last meeting on the agenda and a decision ledger (5–10, 25).
- Delegate to an agent without memory through a self-contained instruction, and pick up the result (11, 24).
- Catch silent stalls between stages, measured against the requester's intent (12, 13).
- Register stopped work with a resume condition, and keep it apart from the waiting queue (14, 16).
- Sort work into priority tiers (15).
- Compress or move an agent's always-loaded knowledge safely, with a quiz and a pull index (17–20).
- Check results against primary material, and state completion or a negative conclusion with the scope checked (21, 22).
- Keep cost and asset ledgers, and pace usage against a budget, a rate limit, or a usage allowance, including resuming after a limit (26–29).

Not for writing a single prompt, or for low-level concurrency control (for that, see congestion-control).

本スキルは、1人または小規模のチームが複数のAIで実務を回し続けていて、次のどれかが要る時に使う。括弧内は、それを扱う項である。

- 起案と検証を分け、独立した意見をモデルの系統の数で数える（1〜3）。
- 責任者へ回すものとチームで決めるものを分ける（4）。
- 決定を適用して確かめてから閉じる会議（閉会ゲート）を開く。前回以降の失敗を全件議題に載せ、決定台帳を付ける（5〜10・25）。
- 記憶を持たないAIへ、完結した指示で委嘱し、成果を拾う（11・24）。
- 工程間の無言の停滞を、依頼者の意図を物差しにして拾う（12・13）。
- 止めた仕事を再開条件つきで登録し、待ち列と分ける（14・16）。
- 仕事を優先順位の区分に分ける（15）。
- 常駐知識の圧縮・移設を、クイズと引く索引つきで安全に行う（17〜20）。
- 成果を一次資料と照合し、完了や否定の結論を、確かめた範囲つきで述べる（21・22）。
- コストと資産の台帳を持ち、予算・レート制限・使用枠に照らして使用量のペースを管理する。上限からの再開も含む（26〜29）。

単発の指示文の書き方や、低水準の同時実行の制御には使わない（それは congestion-control の範囲である）。

## Position ／ 位置づけ

- This skill covers the *organization* layer: who does what, how decisions are made, and how results are confirmed. Low-level execution control belongs to a separate *mechanism* layer, such as a congestion-control module or a job queue: concurrency caps, rate limits, the point that lets new work start or holds it back (called "the gate" in this skill), and draining work already in flight. This skill refers to those controls only in general terms and works with whatever queuing, rate limiting, or manual pacing your environment provides.
- Intended readers are individuals and small organizations that lead AI in production: people who keep work running with several agents and a few humans. It is not a guide to writing a single prompt.
- Many readers run their agents on the machine they work on, which sleeps. The recurring parts of this method assume something keeps running; see "Where the method runs" before adopting them.
- Where this differs from organization theory for humans: independent opinions are counted by model family, not by headcount (item 2). A member knows only what is loaded into its context, so knowledge has to be kept resident or made pullable on purpose (items 17–19). Capacity is limited by a budget, a rate limit, or a usage allowance, and its pace has to be managed in a way that suits the billing model (item 28). Discussion between AI members does not deepen with time, so postponing it gains nothing (item 5).

- 本スキルは「組織」の層であり、誰が何を担い、どう決め、どう確かめるかを扱う。低水準の実行制御は、別の「機構」の層（混雑制御の仕組みやジョブキューなど）の範囲である。同時実行の上限、レート制限、新しい仕事を始めさせるか止めておくかを決める関門（本スキルでは「ゲート」と呼ぶ）、実行中の仕事の掃き出し（ドレイン）がこれに当たる。本スキルはそれらを一般的な言葉で参照するに留め、利用環境にあるキュー・レート制御・手動での投入の調整のいずれとも組み合わせて使える。
- 想定読者は、AIを実務で率いる個人と小規模組織である。複数のAIと少数の人間で仕事を継続的に回す立場の人を想定しており、単発の指示文の書き方の指南ではない。
- 読み手の多くは、休止する手元の機械でエージェントを動かしている。本手法の繰り返しの部分は、何かが回り続けることを前提にしているので、導入の前に「実行の場所による読み替え」を読む。
- 人間の組織論と違う点：独立した意見は人数ではなくモデルの系統の数で数える（2）。職員は文脈に読み込まれたものしか知らないので、知識は意図して常駐させるか、引ける形にしておく（17〜19）。働ける量は予算・レート制限・使用枠で限られており、課金形態に合わせてペースを管理する（28）。AI同士の議論は、時間を置いても深まらない。延期しても得るものは無い（5）。


## Where the method runs: execution profiles ／ 実行の場所による読み替え

The environment this method comes from runs on an always-on host: watchers, routine checks, and chains of stages keep running whether or not anyone is at the screen. Yours may not. Installing a skill starts nothing; a skill is text that a running agent reads. Every recurring element of this method (watchers, routine checks, scheduled pickups, one-time wake-ups, chains) runs only where something starts it. Before adopting Parts III, IV, and IX, decide which profile below each recurring element runs on, and write the profile into that element's registration (for a chain or a watcher, its chain registration: item 12 and `reference/chain-registration.md`; for delegated work, the record kept under item 11).

| Profile | What keeps running | What to change |
|---|---|---|
| A. Awake local machine: an agent in a CLI, IDE, or desktop app on the machine you work on | Only while the machine is awake and the agent or its scheduler is running. Sleep, shutdown, or quitting the app stops watchers without a word, and scheduled runs that fall in the gap may not happen. | Treat time asleep as unobserved, not as "nothing happened." At the start of every working session, before any new work, run the fixed checklist from "Scaling down" and catch up on every recurring element whose time passed during the gap. A stall that began while the machine slept is still a stall (items 12, 13). Work the requester wants at a set frequency while the machine is off belongs on profile B or C. |
| B. Always-on separate host: a machine or server kept awake and reached remotely | Everything that runs on that host, as long as it stays awake and connected. | Keep the ledgers, the stop shelf, and the logs on that host, not on the device you view it from. Viewing or steering a session from another screen does not move where it runs; check the host, not the screen. Have something other than the watcher itself report when the watcher stops (item 12). This is the profile the method comes from. |
| C. Provider-hosted runs: scheduled or event-triggered agent runs on the provider's machines | Scheduled runs continue while your own machine is off, within the provider's minimum interval and concurrency. | A run usually starts fresh and sees a copy of the repository, not your local files or uncommitted work. Keep the ledgers and the rules each run needs where every run reads them (the repository or a shared store), and pick up results from there (item 11). Derive watcher and routine-check intervals from the provider's minimum interval, and stall thresholds from those intervals (item 13). Capacity limits are the provider's; take the gate's numbers from them (`reference/gate-minimum.md`). Host-level congestion control has nothing to protect here. |

Across all profiles:
- One chain may cross profiles, for example planned on a local machine and run in the cloud. Each crossing is a handoff between stages and needs an owner, a start deadline, and a pickup (items 11, 12).
- Depending on the runtime, a delegated agent (a subagent, or a member started in another session) may start without this skill or the principal's resident instructions. Do not rely on inheritance. Put the rules the member needs into the instruction itself (item 24).
- If a profile cannot run an element as often as a rule assumes, record the shortfall in the element's registration and say so in the routine check. Do not report a watcher as running on a profile that cannot run it.

本手法のもとになった環境は、常時起動のホストで動いている。見張り・定例点検・工程の連なりは、画面の前に人がいてもいなくても回り続ける。利用者の環境がそうとは限らない。スキルは入れただけでは何も始めない。スキルは、動いているエージェントが読む文章である。本手法の繰り返しの要素（見張り・定例点検・定期の拾い・単発の起こし直し・工程の連なり）は、何かがそれを起動する場所でしか回らない。第3部・第4部・第9部を導入する前に、繰り返しの要素ごとに、下のどの実行の場所で回すかを決め、その要素の登録（工程の連なりや見張りは12と `reference/chain-registration.md` のチェーン登録、委嘱の仕事は11の記録）に書く。

| 実行の場所 | 何が回り続けるか | 何を変えるか |
|---|---|---|
| A. 起きている手元の機械：手元の機械の CLI・IDE・デスクトップアプリで動くエージェント | 機械が起きていて、エージェントかそのスケジューラが動いている間だけ。休止・電源断・アプリの終了で、見張りは無言で止まり、その間に当たる予定の回は実行されないことがある | 休止の間は「何も無かった」ではなく「見ていなかった」として扱う。毎回の作業の開始時に、新しい仕事より先に、「小規模での軽量形」の点検表を回し、休止の間に時刻が来た繰り返しの要素を全て追いつかせる。休止中に始まった停滞も停滞である（12・13）。機械を切っている間にも決まった頻度で要る仕事は、B か C に置く |
| B. 常時起動の別のホスト：起こしたままにして、離れた所から使う機械・サーバ | そのホストで動くもの全て。ホストが起きていて、つながっている間 | 台帳・停止の棚・記録は、そのホストに置く。見るための端末には置かない。別の画面から閲覧・操作しても、実行の場所は移らない。画面ではなくホストを確かめる。見張りが止まったことは、見張り以外のものが知らせる形にする（12）。本手法のもとになった環境はこの形である |
| C. 提供元のマシンで走る回：提供元の機械で、予定やイベントで起動されるエージェントの回 | 手元の機械を切っていても、提供元の最小間隔と同時実行数の範囲で、予定の回は続く | 回は多くの場合、記憶の無い状態で始まり、手元のファイルや未コミットの作業ではなく、リポジトリの写しを見る。台帳と各回に要る決めは、どの回も読む場所（リポジトリか共有の保管先）に置き、成果もそこから拾う（11）。見張りと定例点検の間隔は提供元の最小間隔から、停滞の閾値はその間隔から導く（13）。資源の上限は提供元のものであり、ゲートの数値はそこから取る（`reference/gate-minimum.md`）。ホストの混雑制御には、ここで守る対象が無い |

どの実行の場所でも：
- 1本の工程の連なりが、実行の場所をまたぐことがある（例：手元で計画し、クラウドで実行する）。またぎは工程の受け渡しであり、担い手・開始の期限・拾いを要する（11・12）。
- 基盤によっては、委嘱した先（サブエージェントや別のセッションで起こした職員）が、本スキルも責任者の常駐指示も持たずに始まる。引き継がれることを当てにしない。職員に要る決めは、指示の本文に入れる（24）。
- 実行の場所の都合で、決めが前提とする頻度で回せない要素は、その要素の登録に不足として記録し、定例点検でもそう述べる。回せない場所で、見張りが動いていると報告しない。

## Terms ／ 用語

| Term | Meaning | 用語 | 意味 |
|---|---|---|---|
| Principal | The human who owns the work, requests it, and holds final authority | 責任者 | 仕事の持ち主であり、依頼し、最終判断を持つ人間 |
| Staff (member) | The AI members of the organization, each with a defined role. One of them is called a member. | 職員 | 組織の一員として役割を定めたAI。英語では、その1人を member と呼ぶ |
| Front desk | The member that talks to the principal, receives work, and verifies work it did not draft | 窓口 | 責任者とのやり取り・受け取りと、自分が起案していない成果の検証を担う職員 |
| Supervision channel | The dedicated place (thread, room, log) where reports on one member or one line of work are collected | 監督の場 | 1人の職員または1つの業務系統の報告を集める専用の場（スレッド・部屋・記録） |
| Chain | A sequence of stages where one stage's output starts the next | 工程の連なり（チェーン） | 前の工程の成果が次の工程の開始になる一連の工程 |
| Routine check | A short recurring review (for example hourly) of pace, stalls, and allocation | 定例点検 | 使用ペース・停滞・配分を短い周期（例：毎時）で見る点検 |
| Meeting | The recurring decision-making session (for example daily, or once per work cycle), plus ad hoc sessions when needed | 会議 | 定期の決定の場（例：毎日、または作業の周期ごと）。必要に応じて臨時に開く |
| Resident knowledge | Instructions and memory that are always loaded into a member's context | 常駐知識 | 職員の文脈へ常に読み込まれる指示と記憶 |
| Primary material | The thing itself: the actual message, file, record, or output, as opposed to a summary of it | 一次資料 | 要約ではない実物（メッセージ・ファイル・記録・出力そのもの） |

## Threads that run through the method ／ 全体を貫く筋

Five ideas recur throughout. Each is developed in the items cited.

1. **The artifact over the report** (items 2, 12, 21).
2. **A rule is kept only once it is wired in** (items 8, 11, 23).
3. **Every stop comes with a resume** (items 11, 14, 16).
4. **Deferral needs a positive reason** (items 5, 6, 10).
5. **Say what you checked** (item 22).

全体に繰り返し現れる5つの考え方である。中身は括弧内の各項で述べる。

1. **報告より実物**（2・12・21）。
2. **決めは接続して初めて守られる**（8・11・23）。
3. **止めたら再開を対に**（11・14・16）。
4. **持ち越しには積極的な理由が要る**（5・6・10）。
5. **確かめた範囲を言う**（22）。

## The loop that grows the method ／ 手法を育てる循環

**Principle.** The method is never finished. It grows through a fixed loop. Work in practice produces failures. Every failure is collected and brought to the meeting (the failure list under item 9). The meeting turns it into a rule, together with the place where the rule is applied (items 5, 8). The rule is carried into the skill, its checkers, and each member's resident knowledge (items 19, 20, 23). The next round of work runs on the updated skill, and the recurrence count shows whether the loop has closed. A failure that leaves no trace in the skill will happen again.

**In practice.**
- The meeting is the hub of the loop. The failures since the last meeting come in, and decided rules go out. Run the loop at the meeting's own cadence.
- Carry decisions into resident knowledge through a regular sync (item 19): decided rules only, each line with its source. Advance the sync's marker only after the absorbed content has been confirmed in the files themselves. A sync that ran but did not land does not count.
- Carry rules into the skill and its checkers as well, not only into resident knowledge. The drafting and verification loop (item 2) applies only the rules written in the skill and the mistake ledger. A correction missing from them cannot be caught by that loop, however many times it runs.
- Measure where the loop breaks. At each meeting, count the decided rules and mistake-ledger entries not yet reflected in the skill or its checkers, with the age of each. A skill whose last update is much older than the latest correction is the clearest sign that the path from the meeting to the skill has been cut.
- A change to a skill follows the same discipline as any other rewrite. The candidate is drafted, checked against primary material, and reviewed by an independent reviewer before it is applied (items 2, 20), and protected by regression cases where a checker is involved (item 23).
- When writing a skill, give it one job and state the conditions under which it applies. Keep project-specific names and conventions in a single manifest that every skill reads, rather than repeating them inside each skill. Limit the instructions to what guides the work, and move verification into tests and automated checks. Place a human check where a judgment is needed, and make the stop conditions rules of the repository rather than sentences inside the skill.
- Write a skill from the failures you had to correct when an agent worked without it. Test each line by asking whether the agent would go wrong without it; a line whose removal changes nothing is pure cost. Write the evaluation before the skill. Choose the skill's description with trigger queries that include both the requests it should catch and near misses it should not. Keep each skill small and confined to one purpose.
- Where a lesson is general enough to share, generalize it, remove anything that identifies people, organizations, or the environment, and feed it into the published form of the skill as well. This document is itself a product of that loop.
- This loop adds and sharpens rules one failure at a time. The periodic review of the whole method ("Reviewing the method itself") retires rules that are no longer consulted. Run both.

**原則**：手法は完成しない。決まった循環で育つ。実戦で失敗が生じる。失敗は全件集めて会議へ持ち込む（9 の下の失敗の一覧）。会議はそれを、適用先とあわせて決めにする（5・8）。決めは、スキル、その検査器、各職員の常駐知識へ運ばれる（19・20・23）。次の仕事は育ったスキルの上で回り、再発の数が、循環が閉じたかどうかを示す。スキルに跡を残さない失敗は、また起きる。

**運用**：
- 循環の要は会議である。前回以降の失敗が入り、決まった決めが出ていく。循環は会議の周期で回す。
- 決定は定期の同期で常駐知識へ運ぶ（19）。運ぶのは決まった決めだけで、各行に出典を付ける。同期の印は、吸収した中身をファイルの実物で確かめた後にだけ進める。走ったが着地しなかった同期は、同期に数えない。
- 決めは常駐知識だけでなく、スキルと検査器にも運ぶ。起案と検証の周回（2）が当てるのは、スキルと指摘ミス台帳に書かれた決めだけである。そこに無い訂正は、周回を何度回しても拾えない。
- 循環の切れ目を測る。会議ごとに、スキルや検査器へまだ反映していない決定と指摘ミス台帳の項目を数え、それぞれの経過日数を添える。スキルの最終更新が直近の訂正よりずっと古ければ、会議からスキルへの経路が切れている最も明らかな徴候である。
- スキルの改修も、他の書き換えと同じ作法に従う。候補を起案し、一次資料と照合し、適用の前に独立した点検者の点検を通す（2・20）。検査器が絡む時は回帰のケースで守る（23）。
- スキルを書く時は、1つの仕事と、それが当たる条件を書く。プロジェクト固有の名前や約束は、各スキルの中に繰り返さず、1つのマニフェストに置いて、各スキルがそれを読む。指示は作業を導くことに絞り、検証はテストと自動の検査へ分ける。判断の要る箇所に人の確認を置き、止める条件はスキルの中の文ではなく、リポジトリの規則にする。
- スキルは、スキル無しでエージェントを走らせた時に補ってやった失敗から書く。各行について、それが無いとエージェントが間違えるかを問う。消しても何も変わらない行は費用でしかない。評価はスキルより先に書く。スキルの説明文は、起動の問い合わせの組で選ぶ。組には、当たるべき依頼と、当たってはならない近傍の外れの両方を含める。スキルは小さく、一つの目的に絞る。
- 一般に通じる教訓は、人・組織・環境を特定できるものを除いて一般化し、公開する形のスキルへも運ぶ。この文書自体が、この循環の産物である。
- この循環は、失敗1件ごとに決めを足し、研ぐ。手法全体の定期の見直し（「手法自体の見直し」）は、参照されなくなった決めを退役させる。両方を回す。

---

## Part I. Roles and supervision ／ 第1部 役割と監督

### 1. Separate the roles ／ 役割の分離

**Principle.** Separate production (drafting, information gathering) from verification, keep supervision of each line apart from the member doing that line's work, and keep long or heavy work off the principal-facing desk. The ability to write something and the authority to pass it never sit in the same member. Depending on team size, verification may be a dedicated role or carried by the front desk, provided the front desk did not draft the work it verifies.

**In practice.**
- Define each role in writing: what it produces, what it checks, which tools and permissions it has, and which operations it must never perform. A role that exists only in conversation drifts.
- Write each agent's scope and the actions it is allowed to take before building it. A boundary that exists only inside a prompt is not a boundary; enforce it in tools and permissions. Validate every schema that agents exchange at both ends, on sending and on receiving. Carry one trace ID through every agent that touches a piece of work. In production, avoid designs in which agents negotiate directly with one another.
- Assign roles by strength (long-form drafting, wide search, screen-heavy browser work, cheap bulk first passes) and by budget. Move heavy work off the member whose budget is scarcest. With fewer members, combine roles that do not conflict (such as gathering and drafting), but keep production and verification apart.
- Route each kind of work to the member that does it best, by default and at any hour. A member that keeps such work for itself records one line saying why (for example, the work needs material that may not leave the organization).
- Keep the front desk fast. It answers the principal and verifies, and does not take on long drafting. Its speed of response to the principal is a requirement of the role, not a side effect.
- Irreversible or outward-facing acts (sending, filing, publishing, signing, paying) stay with the principal unless delegated explicitly for that one occasion. Staff prepare the work and wait. A permission granted once does not carry over to the next occasion.
- When the lineup changes, update the written roles the same day. That includes channels that will no longer be read, so nobody keeps writing into a dead address.
- Name one actor for each shared object (a file, a record, a setting, a queue item). Where several members may act on the same object and none is named, they make opposite changes to it, each correct by its own reading.
- Give members working toward a common outcome a designated leader and a written order of priorities. Before a member commits an action that depends on what the others are doing, it stops until it has read their latest messages. In outside experiments where each user had an agent of their own, the group did worse than a single agent handling everyone's work, and it collapsed without communication. A designated leader and explicit priorities closed the gap, and making an agent stop until it had read the others' messages before committing saved more failures than retrying after they occurred.
- When one member orchestrates others, it keeps decomposition, specification, dispatch, verification, and merging for itself, and sends heavy work to workers running in the background. Stop work one worker at a time, and read each worker's state from the ledger, not from its own report.

**From practice.** An unattended job that sent approved messages was meant to use one fixed browser connection, but that rule existed only as prose in the job's instructions, and the job handed the step to a general browser agent in natural language. On one run it tried to open the mail service in a browser it was not permitted to use, and a sign-in approval request appeared on the principal's device. The principal declined it, and nothing was sent. The job was then bound to named scripts (the sending script refuses anything that is not a draft), natural-language browser delegation was forbidden for it, and the general rule became: no unattended job may reach a sensitive domain through natural-language browser delegation.

**原則**：作成（起案・情報収集）と検証を分け、各系統の監督をその系統の作業を担う職員から切り離し、長く重い作業を責任者への窓口から外す。書く力と合格にする権限を、同じ職員に同居させない。組織の規模に応じて、検証は専任としても窓口が兼ねてもよい。ただし、窓口は自分が起案したものを検証しない。

**運用**：
- 役割は文書で定める。何を作り、何を確かめ、どの道具と権限を持ち、どの操作を決してしないか。会話の中にしか無い役割はずれていく。
- 各エージェントの範囲と許される動作は、作る前に書く。プロンプトの中にしか無い境界は、境界ではない。道具と権限の側で効かせる。エージェント間で受け渡すスキーマは、送る側と受ける側の両端で検証する。1つの仕事に触れる全てのエージェントに、同じ追跡の識別子を通す。本番では、エージェント同士が直接交渉する形を避ける。
- 役割は得意（長文の起案、広域の調査、画面操作の多い作業、安価な大量の一次作業）と予算で割り当てる。重い作業は、予算の最も乏しい職員から外す。職員が少ない時は、ぶつからない役割（情報収集と起案など）を束ねてよいが、作成と検証は分けたままにする。
- 仕事の種類ごとに、最も得意な職員へ回すことを既定とし、時と場を問わない。自分で抱える職員は、その理由（例：外へ出せない材料が要る）を1行残す。
- 窓口は速さを保つ。責任者への回答と検証に徹し、長文の起案を抱えない。責任者への応答の速さは、役割の要件であって副産物ではない。
- 取り返しのつかない行為と外へ出る行為（送信・提出・公開・署名・支払い）は、その回限りの明示の委任が無い限り責任者に残す。職員は準備して待つ。一度の許可は次回へ持ち越さない。
- 布陣が変わったら、その日のうちに役割の文書を直す。読まれなくなった宛先も明記し、誰も死んだ宛先へ書き続けないようにする。
- 共有の対象（ファイル・記録・設定・待ち列の項目）ごとに、手を下す者を1人決める。複数の職員が同じ対象に触れうるのに誰も指名されていないと、それぞれが自分の読みでは正しい逆向きの変更を当てる。
- 共通の成果に向けて働く職員の群れには、指定の取りまとめ役と、明文の優先順位を置く。他の職員の動きに依存する行為を確定する前に、職員は相手の最新のメッセージを読むまで止まる。利用者ごとにエージェントを置いた外部の実験では、群れの結果は1つのエージェントが全員の分を扱うより悪く、通信が無いと崩壊した。指定の取りまとめ役と明文の優先順位が差を埋めた。確定の前に相手のメッセージを読むまで止める方が、失敗の後にやり直すより多くの失敗を救った。
- 1つの職員が他の職員を取りまとめる時は、分解・仕様・発送・検証・統合を自分に残し、重い作業は裏で動く作業役へ出す。止める時は作業役ごとに止め、各作業役の状態は、本人の申告ではなく台帳で見る。

**実例**：承認済みのメッセージを送る無人のジョブは、決まった1つのブラウザ接続だけを使う決めだった。しかし、その決めはジョブの本文に文章として書かれているだけで、ジョブは手順を汎用のブラウザ操作役へ自然文で委ねていた。ある回、使ってはならない別のブラウザでメールのサービスを開こうとし、責任者の端末にサインインの承認の要求が出た。責任者が拒否し、送信は起きなかった。以後、このジョブは名指しした台本だけを使う（送信の台本は、下書きでないものの送信を拒否する）。このジョブでは自然文によるブラウザの委嘱を禁じた。一般則として、機微な領域へ自然文のブラウザ委嘱で届く無人のジョブを置かない。

### 2. The drafter does not pass its own work ／ 起案者は検証しない

**Principle.** Whoever produced a text or a judgment does not mark it as passed. A different member verifies it against the primary material before it goes up. Self-reports are never passed through as-is.

**In practice.**
- Verification means reading the source itself (the thread, the file, the record), not the drafter's summary. Where the summary and the source disagree, the source wins, and the disagreement is reported.
- Decide in advance what happens when the drafter is unavailable. Nobody substitutes silently. Where quality or context depends on that particular drafter, restoring it comes first; in practice, unplanned substitute drafting has cost more in corrections than it saved. Where a substitute is allowed, name the fallback drafter in advance and verify its output more strictly.
- Run verification as a loop. Apply every checklist item and every entry in the mistake ledger (a running list of errors the principal has pointed out). If anything is corrected, restart the count. Deliver only after two consecutive full passes with zero findings. An example entry: `reference/mistake-ledger.md`.
- Scale the loop to where the work is going. Anything that leaves the organization (sent, filed, published) gets the full loop. An internal draft that will be checked again downstream may stop after one clean pass.
- Count independent opinions per underlying model family, not per agent. Two agents running on the same engine give one opinion, except on facts specific to their own environment, such as which tools they can see. Where only one model family is available, keep the drafter and the verifier in separate sessions and have the verifier work from primary material; that still catches procedural errors and omissions, though not blind spots the model itself shares. A second instance of the same model, used as a checker, tends to fail on the same cases as the first and buys little independent evidence; where another model family is available, give it the verification.
- Have review done by a model family other than the author's. Where only one family is available, review in a fresh session separate from the author's. Some changes are always reviewed, however small the diff: persistence, ownership and concurrency, security, finalization (anything hard to undo once committed), and writes to live systems.

**From practice.** While the drafting member was unavailable, the front desk drafted a cover letter itself. The drafter's later check required several corrections, corrections the front desk had made alone to the body had to be corrected again, and a date had been misread from a photo. The principal abolished unplanned substitute drafting. When the drafter is down, restoring it comes first, and the work waits for its result.

**原則**：文章や判断を作った職員は、それを自分で合格にしない。別の職員が一次資料と照合してから上へ出す。自己申告をそのまま通さない。

**運用**：
- 検証とは、起案者の要約ではなく原本（スレッド・ファイル・記録）を読むことである。要約と原本が食い違えば原本に従い、食い違いを報告する。
- 起案者が使えない時の扱いを先に決める。誰も黙って代わりに起案しない。品質や文脈がその起案者に依存する場合は、起案者の復旧を最優先にする。予定に無い代行起案は、実際には省いた手間より多くの直しを生んだ。代行を認める場合は、代わりの起案者を前もって決め、その成果は通常より厳しく検証する。
- 検証は周回で行う。チェックリストの全項目と、指摘ミス台帳（責任者に指摘された誤りの累積一覧）の全項目を当てる。直しが入れば数え直し、2周続けて指摘ゼロになるまで納品しない。 記入例は `reference/mistake-ledger.md`。
- 周回は、成果がどこへ出るかで段階を付ける。外へ出る成果物（送信・提出・公開）は全周回で行う。後段で改めて検証される内部の下書きは、指摘ゼロの1周で止めてよい。
- 独立した意見は、職員の数ではなくモデルの系統の数で数える。同じエンジンで動く2つの職員の意見は1つと数える。例外は、見えている道具の一覧のような、それぞれの環境に固有の事実だけである。1つの系統しか使えない環境でも、起案者と検証者を別のセッションに分け、検証者が一次資料から照合すれば、手順上の誤りと見落としは拾える。ただし、モデル自体が共有する盲点は拾えない。同じモデルの2体目を検査役に使っても、1体目と同じ所で失敗しやすく、独立した証拠をほとんど足さない。別の系統を使えるなら、検証はそちらに担わせる。
- 検討は、作者と別の系統のモデルが行う。同じ系統しか無い時は、作者とは別の、新しいセッションで検討する。永続化、所有と同時実行、セキュリティ、確定（確定すると戻しにくいもの）、稼働中の系への書き込みは、差分の大きさにかかわらず必ず検討する。

**実例**：起案担当が使えない間に、窓口が送付書を自分で起案した。後で起案担当が照合すると直しが複数入り、窓口が単独で直した本文もさらに直すことになり、写真から日付を読み違えてもいた。責任者は予定に無い代行起案を廃止した。起案担当が落ちている時は復旧を最優先にし、仕事はその結果を待つ。

### 3. Separate the supervision channels ／ 監督の分離

**Principle.** Each member, or each line of work, has its own supervision channel, and reports about it go there. Only matters that span several lines, or that have no channel of their own, go to the top channel.

**In practice.**
- Pick a report's destination by the line of work it belongs to. It does not matter which conversation the instruction arrived in, or where the promise was made.
- Keep a register of channels and their purposes. Before sending, check the exact destination identifier (such as a channel ID, thread URL, or file path) against the register; never infer it from a display name, a variable name, or a configuration field name.
- Protect the top channel. If it fills up with per-line progress, the principal stops reading it, and the cross-cutting matters get lost in the noise.

**From practice.** Progress reports for a line of work that had its own channel kept flowing into the top channel. Later the same night, the final report of a large batch was also relayed to the top channel, because that was where the batch had been promised. The principal asked whether that report belonged there. Destinations are now chosen by the line of work, and a promise made in one conversation is not a reason to report in that conversation.

**原則**：職員ごと、または業務系統ごとに監督の場を分け、報告はその場へ寄せる。上位の場へ出すのは、複数の系統にまたがる事項と、専用の場が無い事項だけにする。

**運用**：
- 報告の出し先は、その件が属する業務系統で決める。指示を受けた会話や、約束した会話では決めない。
- 監督の場の一覧を、目的付きで台帳にしておく。送る前に、宛先の正確な識別子（場のID・スレッドのURL・ファイルのパスなど）を台帳と突き合わせる。表示名・変数名・設定の欄の名前から推し量らない。
- 上位の場を守る。系統ごとの進捗で埋まると責任者が読まなくなり、横断の事項が埋もれる。

**実例**：専用の場がある業務系統の進捗が、上位の場へ流れ続けた。同じ夜には、大きな一括作業の最終報告も、その作業を約束したのが上位の場だったという理由で上位の場へ中継された。責任者は「それは上位の場へ飛ばすべき報告か」と問うた。以後、出し先は業務系統で決める。ある会話で約束したことは、その会話へ報告する理由にならない。

### 4. Define what goes to the principal ／ 責任者へ回す判断の区分

**Principle.** Draw the line in advance between the decisions that go to the human and the decisions the team makes. Do not park team-decidable items as "awaiting the principal."

**In practice.**
- What goes to the principal: actions that structurally only they can perform (their signature, their device, their identity), commitments of money, reputation, or relationships beyond an agreed envelope, and matters they have explicitly kept for themselves.
- Everything else, within the envelope the principal has delegated, is decided by the team. The team records its reasons and reports the outcome.
- Write the boundary into the meeting procedure so that every agenda item is classified before it is discussed.
- Humans and agents work at different speeds. Separate the lines that may run fast from the lines that are deliberately slowed until a human has looked. Every line has a way to stop it, a named owner who resolves its exceptions, and enough friction to keep one mistake from spreading before anyone sees it. Where an agent watches other agents, a human checks the watching agent in turn.
- Set the level of authority process by process, on a scale that runs from "inform" to "act autonomously," with steps in between (for example, propose and wait, or act and report). Raise a process to the next step only on measured rates of errors and exceptions, not on impression or a run of good days. Back the scale with a register of agents and the step each holds, a complete record of what each did, and sampling audits.
- When the team does ask, it asks once, in a single table: background, why now, options, and a recommendation. Anything the record already answers (messages, files, logs, calendar) is never asked. Give context with each question, not bare dates or file names.

**From practice.** A review of the staffing lineup split its open points into those the team could settle and seven marked "needs the principal's judgment." The principal sent all seven back, because they lay inside the envelope already delegated. The team decided them at the next meeting; for example, spare capacity with no verification behind it would be left unused, and a move to metered billing would be judged again only after its unit cost had been measured.

**原則**：人間へ回す判断と、チームで決める判断の境界を先に決める。チームで決められる件を「判断待ち」に置かない。

**運用**：
- 責任者へ回すのは、構造上本人にしかできない操作（本人の署名・端末・本人確認）、取り決めた範囲を超えて金銭・評判・関係を約する事項、本人が自分に留保すると明示した事項である。
- それ以外の、責任者が委ねた範囲の内側の事項はチームが決め、理由を記録し、結果を報告する。
- 境界は会議の手順に書き込み、各議題を議論の前に仕分ける。
- 人とエージェントは速度が違う。速く回してよい系統と、人が見るまで意図して遅くする系統を分ける。どの系統にも、止める仕組み、例外を解く担当（名指し）、間違いが誰かの目に触れる前に広がるのを防ぐ摩擦を置く。エージェントが他のエージェントを見張る所では、その見張り役のエージェントを、さらに人が見る段を置く。
- 権限の段は、工程ごとに決める。段は「知らせる」から「自律して行う」まであり、その間にも段を置く（例：提案して待つ、行ってから報告する）。工程の段を上げる条件は、印象や好調の続いた日数ではなく、測った誤りと例外の率とする。段の裏付けには、エージェントとその段の登録簿、各エージェントが行ったことの全記録、抜き取りの監査を置く。
- 聞く時は1回で、背景・今聞く理由・選択肢・推奨を1つの表にまとめる。記録（メッセージ・メール・ファイル・ログ・予定表）で分かることは聞かない。日付やファイル名だけを並べず、文脈を添える。

**実例**：布陣の点検で、未決の点をチームで決められるものと、「責任者の判断が要る」とした7件に分けた。責任者は、7件とも既に委ねた範囲の内側にあるとして、全件をチームへ戻した。チームは次の会議で全件を決めた。例えば、検証の手当ての無い余りの枠は使わずに捨てる、従量課金への移行は単価を実測してから改めて判断する、などである。

---

## Part II. Meeting discipline ／ 第2部 会議の作法

### 5. Decide in the meeting ／ 議題はその回で決める

**Principle.** An agenda item is decided in the meeting where it comes up. "Let's discuss it again next time" is not a reason to defer: discussion among AI members does not deepen with waiting, and postponing it only reaches the same conclusion later. If the principal takes part and needs time to consider, that falls under the principal-judgment reason below, with a due point, not an open-ended postponement.

**In practice.**
- Deferral is allowed only for a positive reason to wait: the item is tied to an external date, it is technically impossible before a certain time, it needs a judgment only the principal can give, or the material physically cannot be had yet. Preparation that is the team's own work is never a reason.
- Every deferral records which reason applies and the meeting (or date) at which the item will be decided.
- A deferral with no reason or no due point counts as newly created backlog.
- Before setting any due point, first write when the work would finish if started now at full effort. A due point later than that needs one of the positive reasons above, stated in one line. Where items are registered in a ledger, registration refuses a due point later than the full-effort estimate when no reason is given. An estimate of how long the work takes is never itself permission to defer it, and a list of staged deadlines is no substitute for starting.

**From practice.** Items kept rolling from meeting to meeting with reasons such as "no draft yet," "premise not yet confirmed," or "material not ready," each of them preparation the team itself owed. The principal observed that work which would have moved if the team had simply done it was still undecided after the meetings, and ruled that preparation the team owns is never a reason to defer; any deferral must name its positive reason.

**原則**：議題は、それが出た回で決める。「次回もう一度議論する」は持ち越しの理由にならない。AI同士の議論は時間を置いても深まらず、持ち越しても同じ結論に遅れて着くだけである。責任者が会議に加わり、考える時間を要する場合は、下の「責任者にしかできない判断」の理由に当たる。決める回を記録して扱い、期限の無い先送りにはしない。

**運用**：
- 持ち越してよいのは、待つ積極的な理由がある時だけである。外部の日付に紐付く、技術的に特定の時点より前には無理、責任者にしかできない判断が要る、材料が物理的にまだ得られない、のいずれか。チーム自身の工程である準備は理由にならない。
- 持ち越しには、どの理由に当たるかと、決める回（または日付）を記録する。
- 理由か決める回を欠いた持ち越しは、積み残しの新規発生として扱う。
- 期限を置く前に、今すぐ全力で着手したらいつ終わるかを先に書く。それより後の期限には、上の積極的な理由のどれかを1行で付ける。台帳に登録する環境では、理由の無いまま全力の見込みより後の期限を付けた登録を拒否する。所要の見込みは、それ自体が後ろ倒しの許可にはならない。段階ごとの締切を並べることは、着手の代わりにならない。

**実例**：議題が「文案が無い」「前提の確認がまだ」「材料が揃っていない」といった理由で、会議から会議へ持ち越され続けた。どれもチーム自身が負う準備である。責任者は、言い訳せずにやれば進んだはずのことが会議を越えても決まっていないと述べ、チーム自身の工程である準備は持ち越しの理由にならないと決めた。持ち越す時は、どの積極的な理由に当たるかを明記する。

### 6. Carry-overs from routine checks are settled at the nearest meeting ／ 定例点検からの持ち越しは直近の会議で結論をつける

**Principle.** When a routine check produces something it cannot settle, the item is not passed from one check to the next. It is concluded at the nearest meeting: an ad hoc one if one is convened, otherwise the next regular one.

**In practice.**
- Register each carry-over in the ledger at the check where it arises: which check raised it, what is undecided, and why the check could not settle it.
- Registration places the item on the agenda of the next meeting to open, whether ad hoc or regular: automatically where the agenda is generated, or otherwise as a mandatory first step of meeting preparation. Give carry-overs a fixed slot in the meeting procedure, so they arrive as an agenda input and not as something someone has to remember.
- Record, for each carry-over, which meeting closed it and how.
- Cap: a carry-over that reaches no conclusion at two consecutive meetings is treated as a violation and reported as one. The only exception is an item deferred for one of the positive reasons in item 5, with its due point recorded.

**From practice.** An hourly drift check flagged the same stale snapshot from one evening into the next morning. Each routine check reported it again as "material for the retrospective" and passed it along. None of them could settle it, and none put it on a meeting agenda. It was closed only when the next morning's meeting took it up. Carry-overs from routine checks now go onto the next meeting's agenda at the check where they arise.

**原則**：定例点検で決めきれない件が出たら、点検から点検へ転がさない。直近の会議（臨時が立てば臨時、無ければ定例）で結論をつける。

**運用**：
- 持ち越しは、生じた点検の回に台帳へ登録する。どの点検で生じたか、何が決まっていないか、点検で決めきれなかった理由を書く。
- 登録すれば、次に開く会議（臨時・定例を問わない）の議題表へ載る。議題表を自動で作る環境では自動で、そうでない環境では会議の準備の必須の最初の手順で載せる。会議の手順に「定例点検からの持ち越し」の受け口を固定で置き、記憶頼みではなく議題の入力として届くようにする。
- 持ち越しごとに、どの会議でどう閉じたかを記録する。
- 上限：2回続けて会議で結論が出なかった持ち越しは違反として扱い、違反として報告する。例外は、5 の積極的な理由で持ち越し、決める回を記録したものだけである。

**実例**：毎時のずれの点検が、ある晩から翌朝まで、同じ「古い写し」を検出し続けた。定例点検は各回とも「反省会の材料」として再び報告して次へ回すだけで、どの回も決めきれず、会議の議題にも載せなかった。閉じたのは翌朝の会議で取り上げた時である。以後、定例点検からの持ち越しは、生じた回に次の会議の議題へ載せる。

### 7. Closing review ／ 閉会前の検討

**Principle.** Before closing, test the set of decisions against past failure patterns and against what the principal actually needs.

**In practice.**
- Inputs: the retrospective log, the mistake ledger, and recent incident records.
- Have one member produce, as a separate section, the points where the decided actions could repeat a known failure.
- A satisfaction check is mandatory as well: what the principal gains, what becomes easier for them, and what they can stop worrying about. A decision that offers none of these should be questioned.
- Every point raised is dealt with in the same meeting: it becomes an agenda item, the decision is amended, or it is explicitly not adopted with a stated reason. No point is left open.

**From practice.** During a period of host overload, an ad hoc meeting decided that a hold on new work would be set automatically, while its release stayed manual. Earlier that same morning, a refresh job had been found still switched off after load shedding, never resumed: the same stop-without-resume pattern. The decision was not checked against it. By the next night, delegated work sat held at the lowest congestion level because nobody had removed the hold, and the principal called it a serious error. The closing review now reads the mistake ledger and recent incidents before any decision closes.

**原則**：閉会前に、決定の一式を過去の失敗の型と、責任者が実際に必要としていることに照らす。

**運用**：
- 材料は、反省の記録、指摘ミス台帳、直近の事故記録である。
- 決めた対応が既知の失敗を再演しうる点を、1人の職員に独立の節として挙げさせる。
- 満足の観点も必須とする。責任者が何を得て、何が楽になり、何を心配しなくてよくなるか。どれにも当たらない決定は問い直す。
- 挙がった点は同じ回のうちに処分する。議題にする、決定を直す、理由を付けて見送る、のいずれか。処分の無い点を残さない。

**実例**：基盤が逼迫した時期に、臨時の会議が「新規の仕事を止める保持は自動で置き、解除は手で行う」と決めた。その日の早朝には、負荷遮断で切った更新ジョブが再開されないまま残っているのが見つかっていた。止めたら再開が漏れるという同じ型である。しかし、決定はそれと照らされなかった。翌晩には、誰も保持を外さなかったため、混雑が最も低い段階でも委嘱した仕事が止まったままになり、責任者はこれを重大なエラーとした。以後、閉会前の検討では、決定を閉じる前に指摘ミス台帳と直近の事故記録を当てる。

### 8. The closing gate ／ 閉会ゲート（完了の定義）

**Principle.** A meeting is complete when its decisions have been applied to the real thing and confirmed there. Deciding them is not completion.

**In practice.**
- For each item, write the decision together with where it is applied (which procedure, job, checker, or document) and how the application is confirmed (what will be observed).
- Separate items that can be applied now from items whose effect can only be observed later. An item that can be applied now closes when it is applied and observed (`verified`). Some items cannot be observed yet: a change to the machinery still awaiting its first real run (item 23), or work handed to an owner with a deadline. Such an item passes this gate once the change is applied (`applied`) or the delegation is registered with an owner, a deadline, and a watcher (`delegated`). It stays on the decision ledger until it is verified in the real thing (item 25).
- Write "did" (the operation) and "is" (the observed state, with the time it was observed) separately. "I turned it off" is not "it is off."
- A decision counts as kept only once it is wired into the checker, gate, watcher, or template consulted at the point of action. A rule written in a document but not consulted at that point will be broken again, and the principal will have to correct the same thing twice.
- "Success" printed by a tool does not mean the effect has landed. Measure generation and ingestion separately.
- Never describe partial completion in words that sound like full completion. State what is done and what remains.

**From practice.** A tool reported "success" for loading material into a shared store, and the item was recorded as done. When the store itself was later queried, part of the material was not there: the tool had accepted the input, but the store had not taken it in. Generation and ingestion are now measured separately, and loading is closed only once the store returns the content.

**原則**：会議の完了は、決定が実物へ適用され、実物で確かめられた時点である。決めただけでは完了ではない。

**運用**：
- 議題ごとに、決定と、適用先（どの手順・ジョブ・検査器・文書か）と、確認の方法（何を観測するか）を対で書く。
- 今すぐ適用できる件と、効果を後でしか観測できない件を分ける。今すぐ適用できる件は、適用して観測した時点で閉じる（`verified`）。まだ観測できない件もある。初回の実地の回を待つ仕組みの変更（23）や、期限つきで担い手へ渡した仕事である。こうした件は、変更を適用した時点（`applied`）か、担い手・期限・見張りつきで委嘱を登録した時点（`delegated`）でこのゲートを通る。実物で検証されるまでは、決定台帳に残す（25）。
- 「〜した（操作）」と「〜なっている（状態の実物と観測時刻）」を分けて書く。「切った」は「切れている」ではない。
- 決定は、行動の時点で参照される検査器・ゲート・見張り・雛形へ接続されて初めて守られたと扱う。文書に書いても判定点で参照されない決めはまた破られ、責任者に同じ訂正を二度させる。
- 道具が「成功」と表示しても、効果が着地したとは限らない。生成と取り込みは別々に測る。
- 一部が済んだだけの状態を、全体が終わったように聞こえる言い方で書かない。済んだ範囲と残りを分けて書く。

**実例**：共有の置き場へ資料を入れる道具が「成功」を返し、その件は済みとして記録された。後で置き場そのものを照会すると、資料の一部が無かった。道具は入力を受け付けていたが、置き場には取り込まれていなかった。以後、生成と取り込みを別々に測り、置き場から中身が返ることを確かめて初めて閉じる。

### 9. Catch what was missed ／ 見逃しの拾い

**Principle.** Meeting preparation reviews every exchange and operational record since the last meeting: the full diff of conversation history where logs can be read by machine, or otherwise the collected records of every active channel. A designated member lists, in a section of its own, anything that should have been put on the agenda, recorded, or applied but was not.

**In practice.**
- The section is always included. If nothing was found, it says "nothing missed" explicitly.
- Each point is checked against the primary material before it goes on the agenda.
- Look hardest at the principal's corrections and reprimands. They are the strongest evidence of what is actually failing, and a self-review that leaves them out does not measure what matters.

**From practice.** The first draft of a self-review omitted the two failures the principal had reprimanded most sharply that day: a host overload that cut off the front desk's own replies to the principal, and a wrongly reported reset time. They were added only after another member objected.

**原則**：会議の準備では、前回以降のやり取りと運用の記録を漏れなく見直す。記録を機械で取れる環境では会話履歴の差分を全て、そうでない環境では稼働中の全ての場の記録一式を材料にする。指名した職員が、議題化・記録・反映されるべきだったのに漏れていた点を、独立の節として挙げる。

**運用**：
- この節は省かない。該当が無い回も「見逃しなし」と明記する。
- 挙がった点は、一次資料で照合してから議題にする。
- 責任者の訂正と叱責を最も念入りに拾う。何が実際に失敗しているかの最も強い証拠であり、これを材料に入れない自己点検は肝心なものを測らない。

**実例**：自己点検の初版が、その日に責任者から最も強く叱責された失敗2件を落としていた。窓口から責任者への応答そのものが途切れた基盤の逼迫と、リセット時刻の誤報である。2件は、別の職員の異議を受けて初めて加えられた。


#### Collect every failure, every time ／ 失敗の全件を毎回集める

**Principle.** Every failure since the last regular meeting, in every line of work, goes on that meeting's agenda as a standing item, at every regular meeting. Failures that have already been resolved are included. The purpose is to count recurrences of the same cause, and a countermeasure that was decided but never wired in shows up only as a recurrence.

**In practice.**
- Scope: failed runs of scheduled jobs, stalls between stages (item 12), and every error, incident, or mistake reported in any supervision channel, whether serious or minor. "It has been fixed" is not a reason to leave a failure off the list.
- Compile the list from the records, not from memory: the failure entries in the backlog or the decision ledger, the stall watcher's records, and the reports in each supervision channel. Where the records can be read by machine, collect them by machine.
- Fix who compiles the list and the time by which it must be on the agenda, before the meeting opens. A list that arrives after the meeting has started counts as missing.
- Check the collector itself. A deduplication rule that folds a new failure into an earlier entry for the same job, especially one already closed, hides the new failure. Deduplicate by occurrence, not by job name alone.
- For each failure, record its cause and whether it is a recurrence. Treat a recurrence as evidence that the earlier countermeasure was decided but not wired into the point of action (item 8), not as a new, unrelated event.
- Before settling on a countermeasure of your own, look for how others have already met the same type of failure, and record on the failure's line what was found, or that nothing was found together with the range searched. Keep collecting during the meeting as new failures come up. Give an outside researcher only a generalized statement of the problem; material that may not leave the organization stays inside.
- Grade outside sources by strength when collecting them, including in any routine outside research. Strong: peer-reviewed studies, official survey or investigation reports, and classics whose original text can be located. Weak: popular books without sources, self-help writing, and blogs. Keep weak sources in a separate list marked "not a basis for decisions." For a classic, record where the original text can be found, not only a retelling of it. Keep one standing angle in the research: how human meetings slide into deference and going along, set against how AI members slide into agreement and accommodation, with each other or with the principal.
- Sort each multi-agent failure into one of three groups: system design (roles, instructions, the layout of stages), misalignment between agents (handoffs, information ignored or withheld, drift from the task), or task verification (checks missing, shallow, or wrong, and stopping too early). Published analyses of many multi-agent run traces have used a classification of this shape, with a dozen or so failure modes in three groups. Use the grouping to tell design and verification failures apart before deciding that adding agents is the remedy.
- Also count as a failure the neglect of a fix that meets three conditions: its cause and remedy are already known; its effect stays inside the working environment and can be reversed there; and it can be put in place in a short time. Leaving such a fix undone is a failure from the moment it could have been made, and it stays open on the list until the fix is in. Judge by these three conditions alone. Holding a meeting first is not a precondition for making such a fix.
- Each failure is settled under the closing gate (item 8): its countermeasure is applied and confirmed in the real thing, or registered with an owner, a deadline, and a watcher. A failure whose countermeasure is not yet confirmed stays on the next meeting's list.
- This list complements the section above. Item 9 asks what should have been raised but was not; this list asks what went wrong. Both appear at every meeting, and when one has nothing in it, it says so explicitly.

**原則**：前回の定例の会議以降に、どの業務系統で起きた失敗も、全件をその回の議題に恒常の議題として載せる。定例の会議の毎回である。解消済みの失敗も含める。同じ原因の再発を数えるためであり、決めたのに接続されなかった対策は、再発としてしか表に出てこない。

**運用**：
- 範囲：定期ジョブの失敗した回、工程間の停滞（12）、どの監督の場で報告された誤り・事故・失敗も、重いか軽いかを問わず全て含める。「もう直った」は一覧から外す理由にならない。
- 一覧は記憶からではなく記録から作る。材料は、積み残しの台帳や決定台帳の失敗の行、停滞の見張りの記録、各監督の場の報告である。記録を機械で読める環境では機械で集める。
- 一覧を作る担い手と、議題に載っているべき締め時刻（会議の開始前）を固定する。会議が始まってから届いた一覧は、届かなかったものとして扱う。
- 集める仕組み自体を点検する。同じジョブの以前の行（特に閉じ済みの行）へ新しい失敗を吸収する重複判定は、新しい失敗を隠す。重複の判定はジョブの名前だけでなく、発生の回ごとに行う。
- 失敗ごとに、原因と再発かどうかを記録する。再発は無関係な新しい出来事として扱わず、前の対策が決まっただけで行動の時点に接続されていなかった証拠として扱う（8）。
- 自前の対策を決める前に、同じ型の失敗に他者がどう当たったかを調べ、見つかったもの、または見つからなかったことと当たった範囲を、その失敗の行に書く。会議の途中で新たな失敗が出たら、その場でも調べる。外部の調査役には一般化した問題の形だけを渡し、外へ出せない材料は内に留める。
- 外部の出典は、集める時に強さで段を付ける。定例の外部調査でも同じである。強い側は、査読のある研究、公的な調査・事故調査の報告、原典の所在が分かる古典である。弱い側は、出典の無い通俗書、自己啓発の文章、ブログの類である。弱い出典は「判断の元にしない」と明記して、別の一覧に分ける。古典は、言い換えだけでなく原典の所在まで書く。調査には常設の観点を1つ置く。人間の会議体が遠慮と迎合に流れる型と、AI の職員が互いに、または責任者に対して同調と迎合に流れる型の対比である。
- 複数エージェントの失敗は、3つの群のどれかに分ける。システムの設計（役割・指示・工程の組み方）、エージェント間のずれ（引き渡し、情報の無視や出し惜しみ、仕事からの逸脱）、タスクの検証（検査の欠落・浅さ・誤り、早すぎる打ち切り）である。多数の実行の記録を分析した外部の公開研究では、この形の分類（3群・十数の失敗の型）が使われている。エージェントを増やすことが手当てだと決める前に、この分類で、設計の失敗と検証の失敗を切り分ける。
- 次の3条件を満たす改善を怠ることも、失敗に数える。3条件とは、原因と直し方が既に分かっていること、効果が作業環境の中に収まり、そこで元に戻せること、短い時間で実装できることである。このような改善を放置することは、直せた時点から失敗であり、直るまで一覧で開いたままにする。判定はこの3条件だけで行う。会議を挟むことを、実施の前提にしない。
- 失敗は閉会ゲート（8）で処分する。対策を実物へ適用して確かめるか、担い手・期限・見張りつきで登録する。対策が実物でまだ確かめられていない失敗は、次の会議の一覧にも載せる。
- この一覧は上の見逃しの拾いを補う。見逃しの拾い（9）は「挙がるべきだったのに挙がらなかったもの」を問い、この一覧は「何が失敗したか」を問う。どちらも毎回の会議に置き、該当が無い回はその旨を明記する。
### 10. Do not stack meetings ／ 会議を重ねない

**Principle.** The next meeting does not open until the previous one has passed its closing gate (item 8): every item applied and confirmed or, for items awaiting a future occurrence or deadline, applied or registered with an owner, a deadline, and a watcher. If it has not, the next meeting is postponed.

**In practice.**
- The reason: stacking new decisions on top of unapplied ones pulls the premises of the decisions away from the real state of things, and opens the door to double decisions and double application.
- Record the postponement. Finish the open items of the previous meeting first, then hold the meeting.
- Postponement does not mean skipping. A recurring meeting still takes place within its own cycle once the previous one clears its gate (for a daily meeting, the same day).

**From practice.** A daily meeting was postponed because the previous one had not yet passed its closing gate, and its scheduled run was switched off. The stop was not put on the shelf, and nothing watched for the condition to resume. The meeting stayed stopped for many hours after the previous one had closed, until the principal noticed and asked for it to start. A postponement is now registered as a stop, with "previous meeting has passed its gate" as a resume condition a machine can judge, and a watcher on it (item 14).

**原則**：前回の会議が閉会ゲート（8）を満たすまで、次の会議を開かない。閉会ゲートを満たすとは、全ての議題が適用・確認済みであるか、将来の回や期限を待つ件なら、適用済みか、担い手・期限・見張りつきで登録済みであることをいう。満たしていなければ次回は延期する。

**運用**：
- 理由：適用されていない決定の上に新しい決定を重ねると、決定の前提と実物がずれ、二重の決定と二重の適用の余地が生まれる。
- 延期は記録する。前回の未完了を先に仕上げてから開く。
- 延期は省略ではない。定期の会議は、前回がゲートを満たし次第、その周期の内側で開く（毎日開く会議なら、その日のうち）。

**実例**：前回が閉会ゲートを満たしていなかったため、毎日の会議を延期し、その定時の起動を切った。止めたことは棚に登録されず、再開の条件を見る見張りも無かった。前回が閉じた後も会議は何時間も止まったままで、責任者が気付いて起動を求めるまで動かなかった。以後、延期は停止として登録し、「前回が閉会ゲートを満たした」を機械で判定できる再開条件とし、見張りを付ける（14）。

---

## Part III. Delegation and stalls ／ 第3部 委嘱と停滞

### 11. Pair every delegation with a pickup ／ 委嘱には完了を拾う仕組みを対に置く

**Principle.** Every delegation is placed together with the mechanism that will catch its completion: a watcher, a deadline, and a landing check. The delegator stays responsible until the result reaches the requester.

**In practice.**
- At dispatch, register: the work key, the owner, the requester, the expected output (where it lands and in what form), a start deadline, and how landing will be checked.
- Make the expected landing a required field at the point of entry: where the result will land, the completion marker that shows it is whole, and the time by which it should land. A delegation missing any of the three is not dispatched. Landing is not delivery. Set a short limit from landing to delivery to the requester. Once that limit passes, send a one-line relay saying where the result is and what remains. Once a second, longer limit passes, count the delegation on the failure list (item 9). Place follow-up checks and completion checks by working back from an expected completion time taken from the record of similar work, not at a round interval chosen in advance. A check placed far later than the work should take is a stall under another name. When the estimate proves wrong, reset the check at once.
- When work is split among several members, choose the execution strategy before starting it, not while it runs: who runs what, in what order or in parallel, and where the review gates sit. Keep one append-only journal of the run, written only by the controlling member, with each entry carrying a hash of the one before so that any edit or gap shows. Record in it every launch, dispatch, typed review gate, machine check, escalation, and decision.
- Before dispatching a delegation, starting heavy work directly, or starting an outside search, record two fields: the default owner for this kind of work, and the reason for departing from it (or "default"). Where dispatch goes through a launcher, the launcher refuses to start when either field is empty. The record shows how often work stays with a member it does not belong to, such as the front desk.
- Judge landing by content, not by existence. For text and document outputs, three checks: the completion marker (an agreed closing line or tag showing the output was not cut off) is present, no known error text appears, and the opening is in the expected shape. For structured data or code, check schema validity, the state of the target, or test results instead. A file that exists, or has a plausible size, proves nothing. Empty output and error output are not results.
- A remedy accepted in a meeting ("adopted in principle," "handed to another line") counts as delegated only once it is registered with an owner, a start deadline, and a means of checking. If it is not registered, it is new backlog.
- A delegation that has been stopped gets a watcher that checks its resume condition. Automatic resumption, through to delivery of the result, belongs to the same unit of work.

**From practice.** A set of seven delegated runs was reported as all landed. One of the output files, a few hundred bytes long, held only an error message from the model provider's safety filter; the meeting answer it should have contained had never been generated. Landing had been judged by the file's existence. The run was reclassified as not done, and landing is now judged by the completion marker, the absence of known error text, and the expected opening.

**原則**：全ての委嘱は、完了を拾う仕組み（見張り・期限・着地の確認）と対で置く。委嘱した側の追跡の責任は、結果が依頼者へ届くまで消えない。

**運用**：
- 投入の時に、作業キー・担い手・依頼者・期待する成果（着地先と形）・開始の期限・着地の確かめ方を登録する。
- 入口で「期待する着地」を必須の欄にする。欄の中身は、成果の着地先、成果が欠けずに揃ったことを示す完了の印、着地すべき時刻の3つである。どれかが欠けた委嘱は投入しない。着地は届けではない。着地から依頼者への届けまでに短い期限を置く。期限を過ぎたら、成果の所在と残りを1行で中継する。さらに長い2つ目の期限を過ぎたら、失敗の一覧（9）に数える。後追いの見張りと完了の確認は、切りのよい間隔を先に決めて置かない。同種の作業の実績から完了の見込みを先に出し、そこから逆算して置く。作業に要るはずの時間よりずっと後に置いた確認は、名を変えた停滞である。見込みが外れたら、すぐに張り直す。
- 仕事を複数の職員に分ける時は、走らせてからではなく、始める前に実行の戦略を選ぶ。誰が何を、どの順か並行か、検討の関門をどこに置くか、である。実行ごとに、追記だけを許す記録簿を1つ持つ。書くのは取りまとめ役の職員だけとし、各行に直前の行のハッシュを持たせて、書き換えや欠落が見えるようにする。起動・発送・型を決めた検討の関門・機械の検査・上申・決定を、全てこの記録簿に残す。
- 委嘱の投入、重い作業の直接の着手、外部調査の着手の前に、2つの欄を記録する。この種の仕事の既定の担当と、そこから外した理由（既定どおりならその旨）である。投入が起動役を通る環境では、どちらかが空なら起動役が開始を拒否する。この記録で、窓口のように本来の担当でない職員が仕事を抱えた頻度が見える。
- 着地は存在ではなく中身で判定する。文章や文書の出力では、完了の印（出力が途中で切れていないことを示す、取り決めた末尾の行や印）がある、既知のエラー文が無い、冒頭が期待する形である、の3点で見る。構造化したデータやコードでは、代わりにスキーマの検証、反映先の状態、テストの結果で見る。ファイルがある、それらしい大きさがある、は証拠にならない。無出力もエラー出力も成果ではない。
- 会議で受け入れた対処（「方向として採用」「別の系統へ回す」）は、担い手・開始の期限・確かめ方を登録して初めて委嘱したことになる。登録が無ければ積み残しの新規発生である。
- 止めた委嘱には、再開条件を見る見張りを付ける。自動で再開し、結果を届けるまでを一組とする。

**実例**：委嘱した7件が「全件着地」と報告された。そのうち1件の出力は数百バイトのファイルで、中身はモデルの提供元の安全機構によるエラー文だけだった。入っているはずの会議の回答は生成されていなかった。着地を、ファイルがあることで判定していたのである。この1件は未実施に改め、以後、着地は完了の印・既知のエラー文が無いこと・冒頭の形の3点で判定する。

### 12. A silent stall between stages is a violation ／ 工程間の無言の停滞は違反

**Principle.** In a chain, letting time pass while nobody picks up the start of the next stage is treated as a serious violation. Every chain has a watcher on the start of its next stage.

**In practice.**
- Each chain lists its stages, the owner of each handoff, and a start deadline for each handoff. Stalls happen at the seams, not inside the stages. A filled-in registration example: `reference/chain-registration.md`.
- Give each chain as a whole an owner, in addition to the owner of each handoff. Owners of single stages leave a gap at the chain level: nobody answers for the chain end to end. Close it with the chain registry, a periodic audit across chains, and the meeting as the body with authority to settle conflicts between chains.
- The watcher judges by artifacts (whether the next stage's input or output exists, and when it was last modified), not by status text or self-report.
- Before a watcher declares that its target has stopped or is abnormal, it reads the target once more and measures it once by a different route. If it cannot get both, it reports "unconfirmed (the watcher could not read the target)," not a stop. A failure to read is not a failure of the target. Whoever relays the watcher's report also checks the real thing once before passing it on.
- Before adopting a watcher's rule, test it on its own: it must fire on a deliberately stalled state and stay silent on a state that is progressing.
- On detection, follow up until the next stage's start is confirmed in the artifact. Sending a notification does not resolve the stall.
- Silence known, harmless drift in the watcher itself (for example, a "valid from" field on the evidence it checks). Do not rely on people learning to ignore the noise.
- Where the watcher runs only while a machine is awake (profile A in "Where the method runs"), also check for stalls at the start of every working session, so that a stall that began during the gap is caught.

**From practice.** The material for the next items in a production series was ready one evening, but the drafting stage was never dispatched. It sat in no queue, and nothing tracked it; the drafter's capacity had gone to other work that night. The stall surfaced only when the principal asked why reports had stopped. A watcher on that seam was installed the same night, and the principal asked for the same protection on every chain.

**原則**：チェーンの工程の間で、次の工程の開始が拾われないまま時間が過ぎる状態を、重大な違反として扱う。各チェーンには次工程の開始を見る見張りを対で置く。

**運用**：
- チェーンごとに、工程、各受け渡しの担い手、各受け渡しの開始期限を書く。停滞は工程の中ではなく継ぎ目で起きる。登録の記入例は `reference/chain-registration.md`。
- 受け渡しごとの担い手に加えて、チェーン全体にも持ち主を置く。工程ごとの持ち主だけでは、チェーンの端から端までに誰も責任を持たない隙間が残る。隙間は、チェーンの登録、チェーンをまたぐ定期の監査、チェーン同士の衝突を決める権限を持つ会議で埋める。
- 見張りは文面や申告ではなく実物（次工程の入力・出力の有無と更新時刻）で判定する。
- 見張りは、対象が止まった・異常だと断定する前に、対象を1回読み直し、別の経路で1回実測する。両方が取れなければ、停止とは書かず「未確認（見張り側の読み取り失敗）」と書く。読み取りの失敗は、対象の停止ではない。見張りの報告を取り次ぐ側も、渡す前に実物で1回当たる。
- 見張りの判定式は、採用の前に単体で試す。わざと止めた状態で発火し、進んでいる状態で無音であること。
- 検出したら、次工程の開始を実物で確かめるまで追う。通知を出しただけでは解消ではない。
- 既知の無害なずれは、見張りの側で機械的に黙らせる（例：判定する証跡に「有効開始」の欄を持たせる）。人が雑音を無視することに頼らない。
- 見張りが機械の起きている間しか動かない場所（「実行の場所による読み替え」の A）では、毎回の作業の開始時にも停滞を点検し、休止の間に始まった停滞を拾う。

**実例**：連続して作る成果物の次の番号の材料が、ある晩に揃っていた。しかし起案の工程は投入されず、どの列にも載らず、追う仕組みも無かった。その夜、起案担当の枠は別の仕事に使われていた。停滞が表に出たのは、責任者が「報告が途絶えたのはなぜか」と尋ねた時である。その夜のうちにこの継ぎ目へ見張りを置いた。責任者は、全てのチェーンに同じ備えを求めた。

### 13. A stall is measured against the requester's intent ／ 停滞の判定基準は依頼者の意図

**Principle.** Whether something has stalled is judged by what the requester intended and wants. If they asked for work around the clock, then any stretch without work is a stall. Internal reasons (no material, no owner assigned, budget exhausted) never make it "not a stall." Missing material is itself a stall in the stage that should produce the material.

**In practice.**
- Record the intent for each chain in the requester's own words, with when and where they said it, and derive the watcher's criteria from that.
- At the start of every chain or task, write its success state in a fixed form: who receives what, in what state, for the work to count as a success. Measure progress by how close the work is to that state, not by how many stages are done. When the final state is waiting on the requester's decision, the work is stalled however far the stages have moved; pair it with a watcher that raises the pending decision again.
- If the requester specified a frequency (daily, twice a day, continuously), run it on an explicit schedule (an unattended job, or an external scheduler or CI trigger) with a watcher on the time of the last success. Do not depend on a manual session or on someone's turn coming around; on a day the turn never comes, the work happens zero times.
- When the requester changes priorities or order, replace the watcher's inputs at once. A watcher running on the old yardstick will drive production against the new decision.
- Check the frequency the requester asked for against what the element's execution profile can deliver. If it cannot run that often there, record the shortfall and move the element to a profile that can ("Where the method runs"); where no other profile is available, record the shortfall and renegotiate the frequency with the requester.

**From practice.** The principal wanted a message channel read at least daily. Reading was assigned to a member's ordinary turns, at most once a day, rather than to a scheduled job. On days the turn never came, nothing was read, and when the principal asked, the last read was three days old. Two scheduled runs a day replaced it, each reporting failure as well as success.

**原則**：停滞かどうかは、依頼者が何を意図し望んでいるかで判定する。24時間やれと言われたなら、24時間やらない状況は停滞である。内部の都合（材料が無い、担当未定、枠切れ）は停滞でない理由にならない。材料が無いことも、材料を作る工程の停滞である。

**運用**：
- チェーンごとの意図を、依頼者の言葉と、発言の時刻と場を付けて記録し、見張りの判定基準をそこから導く。
- チェーンやタスクの開始の時点で、成功の状態を決まった書式で書く。誰が・何を・どの状態で受け取れたら成功か、である。進捗は、済んだ工程の数ではなく、その状態にどれだけ近づいたかで測る。最終の状態が依頼者の判断待ちで止まっていれば、工程がどれだけ進んでいても停滞として扱う。判断待ちを改めて上げる見張りを対に置く。
- 依頼者が頻度（毎日、1日2回、常時）を指定したら、明示した予定（無人のジョブ、または外部のスケジューラやCIの起動）で動かし、最終成功の時刻を見る見張りを付ける。手動の実行や、誰かの手番が回ってくることに頼らない。手番が来ない日、仕事は0回になる。
- 依頼者が優先や順序を改めたら、見張りの入力をすぐ差し替える。古い物差しで走る見張りは、新しい決定に反する生産を起こす。
- 依頼者が指定した頻度を、その要素の実行の場所が実際に出せる頻度と照らす。そこで出せないなら、不足を記録し、出せる実行の場所へ移す（「実行の場所による読み替え」）。移せる場所が無い場合は、不足を記録したうえで、依頼者と頻度を相談し直す。

**実例**：責任者は、あるメッセージの経路を最低1日1回読むことを望んでいた。読み取りは定期のジョブにせず、職員の通常の手番で1日1回までとしていた。手番が来ない日は1回も読まれず、責任者が尋ねた時には最終取得が3日前だった。これを1日2回の定期実行に替え、成功した回だけでなく失敗した回も必ず報告させる。

### 14. Watch what was stopped until it restarts ／ 止めたものは再開まで見守る

**Principle.** Anything stopped (a dispatch, a held task, a disabled mechanism) gets a resume condition and a watcher at the moment it is stopped, and is followed until the restart is confirmed in the real thing. Separately, obsolete waits and records are judged and cleared every day.

**In practice.**
- A stop is real only once it is registered on the stop shelf. Required fields: what was stopped and its kind (a dispatch, a job, or a mechanism), who stopped it and when, why, a resume condition a machine can judge, and the watcher that checks it. Recommended fields: the release mode (automatic, or manual until a stated time), the steps that confirm the restart actually landed, where the work delivers its output, and a status (`stopped` → `resumed-unconfirmed` → `resumed-confirmed`, or `closed` with a note). Watchers cannot see stops that are not on the shelf. This item defines the shelf. How it is kept apart from the waiting queue and shown on status boards is item 16. A filled-in example: `reference/stop-shelf.md`.
- Prefer automatic release once the condition holds. Release that only a human can perform leaves things stopped long after recovery.
- For each gate and each mechanism that can stop work, register four things in advance: who approves passage (the owner of the process it protects, not the member that built it), what a machine checks before any human looks, who may stop it, and who may restore it. Stopping and restoring are separate questions; a stop that only its builder knows how to undo stays stopped.
- A daily sweep closes waits that are obsolete or expired and records that are no longer needed. Two kinds are never closed by the sweep: items where resuming versus closing changes real-world harm, and items whose basis cannot be verified.

**From practice.** During load shedding, the job that refreshes the status board was switched off. The stop was not registered and nothing watched for the condition to resume, so after the load had passed, the board stayed frozen until the next morning, when its staleness was noticed. A second board had the same gap. Both jobs were re-enabled by hand.

**原則**：止めた投入・保持した作業・無効化した仕組みには、止めた時点で再開条件と見張りを対にし、再開が実物で確かめられるまで追う。あわせて、廃止・失効した待ちと不要になった記録は、毎日、自分で判定して閉じる。

**運用**：
- 止めたことになるのは、停止の棚に登録した時だけである。必須の欄は、何を止めたかとその種別（投入・ジョブ・仕組み）、止めた者と日時、なぜ、機械で判定できる再開条件、それを見る見張り。推奨の欄は、解除の方式（自動、または時刻を区切った手動）、再開が実際に着地したことを確かめる手順、仕事の届け先、状態（停止中→再開・未確認→再開・確認済み、または理由を付けた閉鎖）。見張りは、棚に無い停止を見られない。棚の定義は本項で行う。待ち列との区別と表示は 16 で扱う。記入例は `reference/stop-shelf.md`。
- 条件が満たされたら自動で解除する形を優先する。人手でしか解除できない形は、回復の後も止まったままを生む。
- ゲートと、仕事を止めうる仕組みごとに、次の4点を事前に登録する。通過を承認する者（作った職員ではなく、それが守る工程の責任者）、人が見る前に機械が確かめること、止めてよい者、戻してよい者。止めることと戻すことは別の問いである。作った者しか戻し方を知らない停止は、止まったままになる。
- 毎日の掃除で、廃止・失効した待ちと不要な記録を閉じる。ただし、再開か閉鎖かで実害が変わるものと、根拠を確かめられないものは閉じない。

**実例**：負荷遮断の際、稼働の表示盤を更新するジョブを切った。止めたことは登録されず、再開の条件を見る見張りも無かった。負荷が去った後も表示盤は止まったままで、翌朝に古さに気付いて初めて分かった。もう1つの表示盤にも同じ漏れがあった。2つのジョブとも手で有効に戻した。

---

## Part IV. Priority and allocation ／ 第4部 優先順位と配分

When work competes for limited concurrency, rate limits, or compute, apply this part together with whatever gate or queue your environment uses; in a small setup, the gate can simply be the judgment made at dispatch. The minimum this part assumes of any gate: `reference/gate-minimum.md`. ／ 同時実行数・レート上限・計算資源を仕事が取り合う場面では、利用環境のゲートやキューと組み合わせて本部を当てる。小規模な環境では、投入の時の判断そのものがゲートでよい。本部がゲートに求める最小限は `reference/gate-minimum.md`。

### 15. Priority tiers ／ 優先順位の区分

**Principle.** Work is sorted into priority tiers. Tier 1 is work the principal requested on the spot. Tier 2 is deliverables with a deadline. Tier 3 is background production and heavy periodic processing. A lower tier does not start while a higher tier has work waiting. Two kinds of work sit outside the tiers. Core work, meaning work whose stopping would stop everything, stays outside the queue altogether. Registered governance work (meetings, incident response) goes ahead of the tiers and is held back only under the most severe capacity shortage.

**In practice.**
- Assign a tier by the nature of the work, not by how recent the request is or how close the deadline is. A misassigned tier repeats the same mistake at every release; background production placed in Tier 1 overtakes the principal's requests every time.
- After release, combine the tiers with whatever concurrency cap or rate limit your environment enforces, and re-evaluate priority each time a slot opens.
- Governance work (meetings, incident response) is not pushed back for congestion except under the most severe capacity shortage. Which work counts as governance is registered in advance, not claimed at the moment of dispatch.
- Review the log of actual start order to catch places where the tiers and reality disagree.

**From practice.** At the second-highest congestion level, the concurrency cap allowed no non-core work at all, with no exception for Tier 1. The rule letting Tier 1 through had been written only for the hold state, and a later change folded that case into the level cap, where the rule no longer applied. On one day, the principal's on-the-spot requests were refused 20 times at that level and allowed none. "Tier 1 passes at that level" is now a regression case.

**原則**：仕事を優先順位の区分に分ける。第1区分は責任者がその場で依頼した仕事、第2区分は期限のある納品物、第3区分は裏で回る継続生産と重い定期処理である。上位の区分に待ちがある間、下位は始めない。区分の外に置く仕事が2種類ある。止めると全体が止まる核の仕事は、列そのものの外に置く。事前に登録した統治系の仕事（会議・事故対応）は区分より先に通し、最も深刻な逼迫の時だけ後ろへ回す。

**運用**：
- 区分は依頼の新しさや締めの近さではなく、仕事の性質で割り当てる。割り当てを誤ると、解禁のたびに同じ取り違えを繰り返す。継続生産を第1区分に入れれば、責任者の依頼を追い越し続ける。
- 解禁の後は、利用環境の同時実行上限やレート制限と組み合わせ、空きが出るたびに優先順位を再評価する。
- 統治系の仕事（会議・事故対応）は、最も深刻な逼迫の時を除いて、混雑を理由に後ろへ回さない。どの仕事を統治系とするかは事前に登録し、投入の時点の自己申告では決めない。
- 実際の開始順の記録を点検し、区分と実態のずれを拾う。

**実例**：混雑の2番目に高い段階では、同時実行の上限が非核を一切通さず、第1区分の例外も無かった。第1区分を通す決めは、保持中の場面のためにだけ書かれていた。後の変更でその場面が段階の上限に吸収され、決めが効く場面は無くなった。ある日、責任者がその場で依頼した仕事は、この段階で20回拒否され、1回も通らなかった。以後、「第1区分はこの段階でも通る」を回帰のケースにしている。

### 16. Distinguish the waiting queue from the stop shelf ／ 待ち列と停止の棚の区別

**Principle.** Work that will flow once the gate opens or capacity frees up (the waiting queue) and work that was deliberately stopped for a reason (the stop shelf) are kept separate, both in the ledgers and on the display. Opening the gate releases the queue, not the shelf. Shelved work resumes only when the condition it was stopped under is met.

**In practice.**
- Keep the two in separate records, or at least separate record types, with separate fields. The queue carries a tier, a deadline, and an expiry. The shelf carries the fields defined in item 14.
- Make the difference visible at a glance on any status board. When the two are mixed, the principal reads stopped work as "just waiting" and cannot tell what will happen on its own.

**From practice.** On the status board, the stop shelf and the waiting queue appeared under labels the principal could not tell apart, and the principal asked which items would start on their own. The distinction existed in the records (the queue flows when the gate opens; shelved work resumes only on its own condition) but not on the display.

**原則**：ゲートが開くか空きが出れば流れる待ち（待ち列）と、理由があって意図的に止めた記録（停止の棚）を、台帳でも表示でも区別する。ゲートが開いて流れるのは待ち列であり、停止の棚の分ではない。停止の棚の分は、止めた時の条件が満たされて初めて再開する。

**運用**：
- 両者は別の記録か、少なくとも別の種別にし、欄も分ける。待ち列は区分・締め・失効を持つ。停止の棚の欄は 14 の定義による。
- 稼働の表示では、違いが一目で分かるようにする。混ぜると、責任者は止めたものを「待っているだけ」と読み、何が自然に動くのかを判断できない。

**実例**：稼働の表示盤では、停止の棚と待ち列が、責任者には区別のつかない表示で並んでいた。責任者は、どれが自然に動くのかを尋ねた。区別（待ち列はゲートが開けば流れ、棚の分はそれぞれの条件で初めて再開する）は記録の側にはあったが、表示には無かった。

---

## Part V. Maintaining memory ／ 第5部 記憶の維持

### 17. Compress resident knowledge in four stages ／ 常駐知識の圧縮は4段で行う

**Principle.** When a member's resident knowledge grows too large, compress it in four stages, in this order:
1. From the full, pre-move knowledge, build a quiz of questions and answers and freeze it.
2. Build in the pull design (item 18): an index of the moved material and the triggers for consulting it.
3. Run the quiz and confirm a pass: a high rate of correct answers and no guessing mixed in.
4. Move the material out in stages.

**In practice.**
- Always keep a rollback path: a copy taken before the change, with a way to confirm it is intact (for example, a content hash or a version number).
- Set the pass line before the quiz is run. A workable standard: score each question on the fact and on the locator (for example, 8 points for the fact and 2 for a locator someone else can follow); numbers, dates, and names must match the source exactly; an answer showing any sign of guessing scores zero and is recorded as guessing; an honest "could not pull" scores zero on the fact but is not counted as guessing. Pass only at 80% or more with zero guessing.
- Include questions that give no clue where the answer lives, so the member has to find the location itself. Sample questions and the scoring sheet: `reference/compression-quiz.md`.
- Write the quiz questions so they need the moved material, not just the part that stays resident. A quiz the resident part can answer on its own proves nothing about the pull design.
- Scheduling: do not put a heavy workload right after a move. Return to normal work only after the quiz has passed against the moved state.
- The move copies verbatim. Nothing is paraphrased on the way out, so nothing is lost.

**From practice.** After a large move of one member's resident knowledge, a batch of thirty professional judgments was drafted in the window after the move but before the pull design was wired in and the quiz had passed. At the principal's request the batch was re-checked against the source records, and three of the thirty conclusions changed. The causes found were an error in the prepared material and a rule clause missing from the instruction, so the move itself was not shown to be the cause; but work done in that window could not be trusted without a re-check. The principal then set the rule: no heavy workload right after a move until the quiz has passed.

**原則**：職員の常駐知識が肥大したら、圧縮は次の4段で、この順に行う。
1. 移設前の全量から検証用のクイズ（問いと答え）を作って凍結する。
2. 引く設計（18）を組み込む。移設分の索引と、どの場面で引くかの引き金である。
3. クイズを実測し、合格（高い正解率と推測の混入なし）を確かめる。
4. 段階的に移設する。

**運用**：
- 巻き戻しの経路を必ず残す。適用前の控えと、それが損なわれていないことを確かめる手段（内容のハッシュや版数など）である。
- 合格ラインはクイズの前に決める。実用の基準の例：各問を事実と所在で採点する（例：事実8点、他の者がたどれる所在2点）。数値・日付・名前は原本と完全一致を要する。推測の形跡がある答えは0点とし、推測混入として記録する。正直な「引けなかった」は事実点0だが、推測混入には数えない。合格は正解率80%以上かつ推測混入0件に限る。
- 答えの所在の手掛かりを与えない問いを含め、職員が自分で所在を探すようにする。問いの例と採点表は `reference/compression-quiz.md`。
- クイズの問いは、常駐に残る部分だけでは答えられず移設分を要する形にする。常駐分だけで答えられるクイズは、引く設計の証明にならない。
- 移設の直後に山場の作業を置かない。移設後の状態でクイズに合格してから通常の仕事に戻す。
- 移設は逐語の写しで行う。外へ出す時に言い換えないので、情報は失われない。

**実例**：ある職員の常駐知識を大きく移設した後、引く設計の組み込みとクイズの合格の前の窓で、専門的な判定30件をまとめて起案した。責任者の求めで原本の記録と照らして再点検すると、30件のうち3件の結論が変わった。見つかった原因は、用意した材料の誤りと、指示に載っていなかった規程の条項であり、移設そのものが原因だとは示されていない。しかし、その窓で作った仕事は、再点検なしには信用できなかった。責任者はここで、移設の直後はクイズに合格するまで山場の作業を置かない、と決めた。

### 18. The pull design: how moved knowledge is consulted ／ 引く設計（移設分の参照作法）

**Principle.** Moved knowledge comes with an index, one entry per block, giving the topic, the period covered, the location, and trigger keywords. When a trigger fires, the member does not answer from memory; it pulls the material first and then decides.

**In practice.**
- Triggers: being asked about a past state; being about to conclude that something is absent, not done, or unconfirmed; using a number from the past; handling the context of a person or organization; answering what state a piece of work is in; preparing meeting material.
- Consult the current index each time. If you reuse a local or cached copy, first confirm that its version or content hash matches the current index.
- For large material, search for headings, times, and identifiers first, then read only the relevant range.
- When citing pulled material, give a locator that someone else can follow (such as a path or URL, the section or item, and a version or short hash) every time.
- Where the moved copy and the resident text disagree, the more recent one is the authority on current state, and the disagreement is reported. If moved copies are kept unchanged, record closures in a separate, updated closure index rather than writing back into the copies.
- A negative conclusion states the range it searched. If the material cannot be pulled, do not fill the gap by guessing. Stop at "not checked against the moved material," and report what was needed, which routes were tried, and what each returned.

**From practice.** The first quiz after a move scored zero of ten: the member's session lacked permission to run the fetch for the moved material. All ten answers said "could not pull," and none guessed. Once the permission was wired in, a rerun of the same quiz and a second round both scored 100% with no guessing, every answer citing its location. The zero was the pull design failing safe.

**原則**：移設した知識には、話題・期間・所在・引き金の語を持つ索引を、1塊1行で用意する。引き金に触れたら、記憶だけで答えず、実際に引いてから判断する。

**運用**：
- 引き金：過去の状態を問われた時、「無い・未実施・未確認」と結論する前、過去の数値を使う時、人物や組織の文脈を扱う時、用件の状態を答える時、会議の材料を作る時。
- 索引は毎回その時点のものを引く。手元の写しやキャッシュを使い回す時は、その版数か内容のハッシュが最新の索引と一致することを確かめてからにする。
- 大きな資料は、見出し・時刻・識別子で先に検索し、該当範囲だけを読む。
- 引いた内容を使う時は、毎回、他の者がたどれる所在（パスやURL、節または項目、版数かハッシュの先頭など）を添える。
- 移設した写しと常駐側が食い違えば、日付の新しい方を現在の状態の正とし、食い違いを報告する。写しを更新しない設計にした場合は、閉じた事実を写しへ書き戻さず、別に更新する閉じ印の索引へ記録する。
- 否定の結論には当たった範囲を書く。引けなかった時は推測で埋めず、「移設分は未照合」で止め、要った所在、試した経路と各応答を返す。

**実例**：移設後の最初のクイズは10問中0問の正解だった。職員のセッションに、移設分を取得する権限が無かったためである。10問とも「引けなかった」と答え、推測は1問も無かった。権限を配線した後は、同じクイズの再実施も第2ラウンドも正解率100%・推測0件で、全ての答えに所在が添えられていた。0点は、引く設計が安全側に倒れた結果である。

### 19. Resident entries hold only the rule and a pointer ／ 常駐へ書く項は「決めと参照だけ」

**Principle.** A new resident entry is written, from the start, as one or two sentences stating the rule plus a pointer to its authoritative source. Background, numbers, and examples belong in the source (daily logs, case folders, procedures), not in the resident text.

**In practice.**
- When knowledge is synced into resident text, periodically or on demand, carry decided rules only. Discussions that have not concluded stay out.
- Every line in a sync must cite where it came from (the heading and time of the log entry). A line with no source cannot be verified and is treated that way.
- Any statement of state written into a secondary record (a summary, a status board, a sync line, meeting material, a note in a ledger) carries its as-of: the time it was true and the source it was read from. Adding the as-of is the writer's duty; a state line without one is incomplete. Whoever uses the line re-reads the authoritative source at the time of use. A state line that no longer matches the source is not repeated, displayed, or read aloud; it is corrected or dropped. This applies to material prepared for meetings and delegations as much as to reports. Saving or neatly copying a line is not checking it.
- When a rule is superseded, mark the old entry with what replaced it and when, rather than leaving two live versions side by side.
- When a sync touches an entry that still points to old locations, update that pointer then and there. Do not wait for a separate bulk rewrite.

**From practice.** A sync carried a decision about unattended login for one job under the heading of a different job. The receiving member caught it only by checking the line against the log. Since then, every sync line must cite the log heading and time it came from.

**原則**：常駐知識へ新しい項を書く時は、書く時点から「決め1〜2文と正本への参照」の形に限る。経緯・数値・実例は正本（日次の記録・案件のフォルダ・手順書）に置き、常駐には置かない。

**運用**：
- 常駐へ知識を同期する時は、定期か随時かを問わず、決まった決めだけを運ぶ。結論の出ていない議論は入れない。
- 同期の各行には出典（記録の見出しと時刻）を必須にする。出典の無い行は照合できない行として扱う。
- 二次の記録（要約・稼働の表示・同期の行・会議の材料・台帳の注記）に状態を書く時は、その状態が正しかった時点と、読み取った出典（as-of）を付ける。as-of を付けるのは書く側の義務であり、付いていない状態文は未完成である。使う側は、使う時点で正本を引き直す。正本と一致しない状態文は、出さない・表示しない・読み上げない。直すか落とす。報告だけでなく、会議や委嘱のために作る材料にも同じく当てる。保存や清書は検証ではない。
- 決めが置き換わったら、古い項に「何に、いつ置き換わったか」を記し、生きた版を2つ並べない。
- 同期で触れた項に古い所在への参照が残っていれば、一括の書き換えを待たず、その場で直す。

**実例**：同期の材料で、ある仕事の無人ログインについての決めが、別の仕事の見出しの下に入っていた。受け取った職員が記録と照らして初めて気付いた。以後、同期の各行には、出典となる記録の見出しと時刻を必須とする。

### 20. A candidate ledger and approval rules for rewrites ／ 書き換え候補の台帳と承認要件

**Principle.** Proposed rewrites of resident knowledge are managed in a ledger that tracks each candidate through proposed, approved, applied, and verified. A detector for unrecorded rewrites is placed alongside it. Approval requirements depend on the kind of rewrite.

**In practice.**
- Ordinary additions and updates need a check against primary material and approval by a member other than the one who drafted the candidate (for example, the verifier, the front desk, or the owner of the knowledge concerned).
- Deletions, moves (anything that removes information from the resident text), and structural reordering also require explicit prior approval from an approver independent of the line that drafted the rewrite. In a small team, that can be the principal or an independent verifier.
- Run the unrecorded-rewrite detector on a schedule. A rewrite with no ledger entry is reported and either recorded after the fact or rolled back.
- Serialize revisions of any shared ledger or plan: one member revises at a time, and the next revision starts from the result of the previous one. In outside experiments where every agent revised a shared plan at once while watching it, goal attainment fell well below that of agents working in isolation, and it recovered when agents revised one at a time. Simultaneous revisers each corrected only part of the gap they saw, overshooting remained, and showing the team total did not stop it.

**原則**：常駐の書き換え候補は、候補・承認・適用・検証の状態を持つ台帳で管理し、無記録の書き換えを検出する仕組みを対に置く。承認要件は書き換えの種類で分ける。

**運用**：
- 通常の追加・更新の候補は、一次資料との照合に加え、候補を起案した職員以外の承認（検証役・窓口・その知識の持ち主など）を要する。
- 削除・移設（常駐から情報が消えるもの）と構造の並べ替えは、さらに、当該の起案系統とは独立した承認者による事前の明示の承認を必須とする。小規模な組織では、責任者か独立した検証役がこれを担ってよい。
- 無記録の書き換えの検出は定期で回す。台帳に無い書き換えは報告し、事後に記録するか巻き戻す。
- 共有の台帳や計画の改定は、1つずつ順に行う。1回に1者が改定し、次の改定は前の改定の結果から始める。全員が共有の計画を見ながら同時に改定した外部の実験では、隔離した場合より目標の達成が大きく下がり、1つずつ改定させると戻った。同時に改定した側は、見えた差の一部しか直さず、行き過ぎが残った。チーム合計の表示だけでは止まらなかった。

---

## Part VI. Verification ／ 第6部 検証の作法

### 21. Check results against primary material before reporting ／ 成果は一次資料と照合してから報告する

**Principle.** Before a result from another member or an automated process is reported, check its actual contents against primary material, not merely that it exists or has a plausible size (item 11). Nobody's result goes up on self-report alone.

**In practice.**
- Catch stalls and failures yourself first and fix them where you have the authority and the means (for example, refreshing a renewable token or retrying a transient failure), then report the recovered state. Where recovery needs the principal (such as interactive re-authentication, item 4), raise it at once with what you have already isolated.
- Do not hand verification or debugging back to the principal. Deliver only finished work that has been fully checked against the real thing.
- When a check finds a mistake, also ask why the checker missed it. Add the missed type to the mistake ledger or, better, to a machine check.
- Confirm identity from the thing itself. Which device, account, or session you are acting on, and whether an output has landed, are confirmed from a live response or from the output itself, not from an application's label, a remembered screen, or a status document. When a display and a measurement disagree, the measurement wins, and the display is recorded as a source of error.
- When work was split among members, verify the combined result as a step of its own, against the constraints of the whole request. Each part passing its own check does not show that the combination keeps a constraint that spans the parts, such as one that allows only one of two changes.

**From practice.** Over one week, the principal was the first to notice 9 of the 11 recorded failures. That ratio, not the staff's own reports, is the measure of whether the organization catches its own stalls.

**原則**：他の職員や自動処理の成果は、報告の前に一次資料と中身まで照合する。実在や大きさだけで済ませない（11）。誰の成果も、自己申告のまま上へ出さない。

**運用**：
- 停滞と失敗は先に自分で拾い、権限と手段のある範囲で直してから、復旧後の状態を報告する（自動で更新できる認証の取り直し、一時的な失敗の再試行など）。対話での再認証のように責任者にしかできない復旧（4）は、切り分けた結果を添えて直ちに上げる。
- 検証やデバッグを責任者へ戻さない。実物で全件確かめた完成品だけを渡す。
- 照合で誤りが見つかったら、検査がなぜ見落としたかも問う。見落とした型を指摘ミス台帳へ、できれば機械の検査へ足す。
- 同一性は実物で確かめる。どの端末・アカウント・セッションに対して操作しているか、成果が着地したかは、実際の応答か成果そのもので確かめる。アプリの表示名、記憶にある画面、状態の文書では確かめない。表示と実測が食い違えば実測に従い、その表示を誤りの源として記録する。
- 仕事を複数の職員に分けた時は、結合した結果を、依頼全体の制約に照らして独立の工程として検証する。部分がそれぞれの検査に通っても、部分をまたぐ制約（例：2つの変更のうち一方だけを許すもの）を結合結果が守っている証拠にはならない。

**実例**：ある1週間に記録した失敗11件のうち、9件は責任者が最初に見つけた。組織が自分の停滞を拾えているかの物差しは、職員の自己申告ではなく、この比率である。

### 22. How to declare completion and how to state a negative ／ 完了の宣言と否定の結論の作法

**Principle.** Declare completion only after checking every item against the real thing. If only part was checked, state the scope. A negative conclusion ("none," "not done," "unconfirmed") states, in the same sentence, the range that was searched. If that range is insufficient, the conclusion is "not found within this range."

**In practice.**
- Take fresh evidence immediately before declaring. Right before writing "done," "fixed," or "passed," run the check that proves it, read its output, and then declare, citing that output. Write down in advance the excuses that tend to replace this step, each with its answer: "it passed earlier" (the state may have changed since); "the tool reported success" (generation is not landing, item 8); "the change was too small to break anything" (then the check costs little).
- List the routes tried and the routes not yet tried. If untried routes remain, the conclusion stops at "not within the range checked." Ask the principal only for what structurally only they can do.
- Never close with "unknown" or "can't read it" until every route has been tried, and never fill the gap with a guess.
- Before stating a period or a number of days, compute the date difference and check it.
- Read times from live output together with their time zone, and display the zone. A value converted without reading its source zone or unit is a false report.
- When reporting a count, give the actual count and its source. A count of groups (threads, batches, categories) is not a count of the individual events in them.
- When reporting an automatically fetched value, state where it came from and when it was fetched. If it was not confirmed directly in the primary screen or source record, say so.

**From practice.** A usage reset time was held at a value off by the full time-zone offset, and pacing decisions were made on it. The status command printed UTC when run from a background hook (an interactive shell printed local time), and the parser read the digits as local time without reading the zone label. The principal called it a false statement about time. The parser now reads the zone, and reset times are re-read from the live source before use.

**原則**：完了の宣言は、実物を全件確かめた後にだけ行う。一部しか確かめていなければ範囲を明示する。否定の結論（無い・未実施・未確認）には、当たった範囲を同じ文で書く。範囲が足りなければ「範囲内には無い」に留める。

**運用**：
- 宣言の直前に新しい証拠を取る。「済み」「直した」「合格」と書く直前に、それを証明する確認をその場で実行し、出力を読んでから、その出力を添えて宣言する。この手順の代わりに使われがちな言い訳を、反論つきで先に書いておく。「さっきは通った」（その後に状態が変わりうる）。「道具が成功と返した」（生成は着地ではない、8）。「小さな変更なので壊れるはずがない」（それなら確認の費用も小さい）。
- 試した経路と未試行の経路を並べる。未試行が残れば、結論は「確かめた範囲には無い」で止める。責任者に求めてよいのは、構造上本人にしかできない操作だけである。
- 経路を試し尽くす前に「不明」「読めない」で閉じない。推測で埋めることもしない。
- 期間・日数を出す前に、日付の差を計算して検算する。
- 時刻は実物の出力からタイムゾーンごと読み、表示にもゾーンを付ける。元のゾーンや単位を読まずに換算した値は誤報と同じである。
- 件数を出す時は、実数と出典を添える。群の数（スレッド・束・分類の数）は、その中の個々の件数ではない。
- 自動取得の値は、取得元と取得時刻を添えて書く。一次の画面や原本の記録で直接確かめていなければ、そう書く。

**実例**：使用枠のリセット時刻を、タイムゾーンのずれの分だけ誤った値で抱え、それを前提にペースを判断していた。状態を出すコマンドは、裏で動くフックから実行するとUTCで表示した（対話のシェルからは現地時刻）。読み取り側は、ゾーンの表記を読まずに数字を現地時刻とみなしていた。責任者はこれを時間についての虚偽とした。以後、読み取り側はゾーンを読み、リセット時刻は使う前に実物から読み直す。

### 23. Protect changes to the machinery with regression tests ／ 仕組みの変更は回帰で守る

**Principle.** When the operating machinery changes (a gate, a watcher, a checker, any decision script), first confirm with a regression suite, in which every decided behavior is registered as a case, that existing behavior still holds. Only then put the change in.

**In practice.**
- Every decision that changes the machinery adds at least one case, so the suite grows with the decision record.
- When an existing case's expected value changes, record in a comment which decision changed it and when.
- Failures that already existed before the change are isolated by swapping in the pre-change copy and recorded separately, so they are not blamed on the new change.
- After a change lands, it stays "unverified" until its first real-world occurrence has been observed to behave as intended. A passing suite does not prove the change works in the field. Such a change can still pass the meeting's closing gate as applied (item 8); it stays open on the decision ledger until the observation is recorded.
- Treat a new kind of task or a new route as a change to the machinery. Before its first run, check it against the standing principles, kept as a table a checker can read (which routes are allowed for which domains, which operations stay with the principal, which members may act on which objects), and do not start it if the check fails. A route that has worked once tends to become a precedent and drift from the principles unnoticed; the check runs on the route itself, not on its past success.

**From practice.** Four countermeasures against host congestion were implemented, tested, and reported complete one morning. The first real episode that afternoon was not stopped. All four held back new work, but the load came from work already running and from memory growth in a long-lived process. Such changes are now recorded as "unverified" until their first real occurrence behaves as intended.

**原則**：運用の仕組み（ゲート・見張り・検査器などの判定スクリプト）を変える時は、決定済みの振る舞いをケースとして登録した回帰の網で、従来の動作が壊れていないことを確かめてから入れる。

**運用**：
- 仕組みを変える決定には、少なくとも1件のケースを足す。網は決定の記録と一緒に育つ。
- 既存のケースの期待値を変える時は、どの決定でいつ変えたかを注記に残す。
- 変更の前から存在した失敗は、変更前の控えとの差し替えで切り分け、別に記録する。新しい変更のせいにしない。
- 入れた後、最初の実地の回で意図どおりに動いたことを観測するまでは「未検証」と書く。網の通過は実地で効くことの証明ではない。その変更は適用済みとして会議の閉会ゲートを通れるが（8）、観測を記録するまで決定台帳では未完了のまま追う。
- 新しいタスクの形や新しい経路は、仕組みの変更として扱う。初回の実行の前に、検査器が読める表にした常設の原則（どの領域にどの経路を許すか、どの操作を責任者に残すか、どの職員がどの対象に触れてよいか）と照合し、通らなければ起動しない。一度うまくいった経路は前例となり、原則から気付かれないままずれていきやすい。照合は経路そのものに当て、過去の成功には当てない。

**実例**：基盤の逼迫への対策4件を、ある朝に実装・試験し、完了と報告した。その日の午後、最初の実地の回は止まらなかった。4件とも新しい仕事を止める対策だったが、負荷は既に走っている仕事と、常駐プロセスのメモリの膨張から来ていた。以後、このような変更は、最初の実地の回で意図どおりに動くまで「未検証」と記録する。

---

## Part VII. Instructions to staff ／ 第7部 職員への指示

### 24. Self-contained instructions: an eleven-item template ／ 前提を落とさない完結した指示（雛形11項目）

**Principle.** An instruction to a member without memory must be complete on its own. Use this eleven-item checklist:

1. **Purpose and context.** Why the work exists and where it fits.
2. **The actual material.** Give it at a location the receiver can open, and note anything outdated or incomplete.
3. **Settled decisions and the requester's intent.** Rewrite them on the assumption that the receiver knows nothing.
4. **Scope.** State what is out of scope and which operations are forbidden.
5. **Constraints.** The limits the work must stay within: deadline, budget or usage cap, style and format rules to follow, and anything already settled that must not change.
6. **Output format.** The structure and where it goes, with every name in its final form: file names, headings, column names, status labels, and the exact completion marker string.
7. **Verification criteria and the completion condition.** The objective checks that define a finished result, so that the receiver and the verifier apply the same yardstick.
8. **What to do when unsure.** When to stop, what the receiver may decide alone, and what to ask back about.
9. **Re-read before sending.** Have the receiver check its output once more against the material and the constraints before returning it.
10. **Execution environment.** Assume only the tools and routes the receiver can actually use.
11. **Expiry of premises.** How to re-check premises, and what to do on finding one stale: stop and report.

**In practice.**
- Not dropping premises matters more than keeping it short. When in doubt, include it.
- Make the template a gate. If any item is missing, do not dispatch; add the missing item to the instruction first. A template that is merely recommended gets skipped exactly when people are busy.
- Fix the outline of every instruction as five headings, and check the headings by machine at every point where work is dispatched: where the material is (item 2); settled decisions and the requester's intent (items 1, 3); constraints (items 4, 5, 8, 10); output format (item 6); and verification criteria (items 7, 9, 11). The verification heading includes a count check: the receiver states at the end of its output that the items it was given equal the items it processed plus the items it left unprocessed, with the reason for each unprocessed item. An instruction missing a heading is not dispatched. No member is exempt because it is thought to know the premises already; an exemption is exactly where premises go missing.
- Pair every instruction with a check of the result against primary material (item 21). Quality going out and verification coming back always travel together.
- Where the receiver can open the material itself, give its location rather than pasting the contents. The receiver should read what it can reach, and report back on anything it could not reach and by which route it tried.

**From practice.** A review of 36 past instructions to members without memory found that the most frequent gap, seven times, was a missing verification criterion or completion condition. In one-off delegations it produced false passes (a clean exit with only an opening paragraph was counted as done); in unattended workers it produced endless retries. The next most frequent gaps were missing execution-environment constraints and stale premises. Items 7, 10, and 11 of the template address these gaps.
- A filled-in example of all eleven items: `reference/instruction-example.md`.

**原則**：記憶を持たない職員への指示は、指示文だけで完結させる。雛形は次の11項目のチェックリストとする。

1. **目的と文脈**：なぜその仕事があり、全体のどこに当たるか。
2. **材料の実物**：受け手が開ける所在で渡し、古い点・不完全な点も注記する。
3. **確定済みの決定と依頼者の意図**：受け手が何も知らない前提で書き直す。
4. **作業の範囲**：対象外と、してはいけない操作を明記する。
5. **制約**：仕事が守るべき枠。締め、予算や使用量の上限、従うべき文体・書式の決まり、既に確定していて変えてはならないもの。
6. **出力の形式**：構成と出力先を示し、名前は全て確定形で書く（ファイル名・見出し・列名・状態の語・完了の印の具体的な文字列）。
7. **検証の基準と完了条件**：受け手と検証者が同じ物差しで判定できるよう、完了とみなす客観的な条件を書く。
8. **迷った時の扱い**：止まる条件、自分で決めてよい範囲、聞き返してほしい範囲。
9. **送る前の読み直し**：受け手に、成果を返す前に材料と制約へもう一度照らすよう求める。
10. **実行環境の制約**：受け手が実際に使える道具と経路だけを前提にする。
11. **前提の失効への備え**：前提の再確認の手順と、失効に気付いたら止まって報告する扱い。

**運用**：
- 短さより前提を落とさないことを優先する。迷ったら入れる側に倒す。
- 雛形を関門にする。1項目でも欠けたら投入せず、欠けた項目を指示文へ足してから出す。推奨に留めた雛形は、忙しい時ほど飛ばされる。
- 指示文の骨組みを5つの見出しに固定し、仕事を投入する全ての入口で見出しを機械で点検する。見出しは、材料の所在（2）、確定した決定と依頼者の意図（1・3）、制約（4・5・8・10）、出力の形式（6）、検証の基準（7・9・11）である。検証の基準には件数の自己照合を含める。受け手は出力の末尾で、渡された件数が、処理した件数と処理しなかった件数（それぞれ理由つき）の和に等しいことを示す。見出しの欠けた指示は投入しない。前提を知っているはずだという理由で、特定の職員を除外しない。例外を置いた所でこそ前提が落ちる。
- 指示には、戻りを一次資料で照合すること（21）を常に組にする。出す時の質と、戻りの検証は対である。
- 受け手が自分で開ける材料は、中身を貼らず所在で渡す。受け手は届く範囲を自分で読み、届かなかったものは所在と試した経路を添えて返す。

**実例**：記憶を持たない職員への過去の指示36件を棚卸しすると、最も多かった穴は検証の基準・完了条件の欠落で、7件あった。単発の委嘱では、正常終了で冒頭しか無い出力が済みとみなされる偽の合格になり、無人の作業者では際限の無い再試行になった。次に多かったのは、実行環境の制約の欠落と、前提の失効である。雛形の7・10・11番が、これらの穴に当たる。
- 11項目を全て埋めた記入例は `reference/instruction-example.md`。

---

## Part VIII. Ledgers ／ 第8部 記録の台帳類

This part defines three core ledgers: decisions, cost, and assets. The registers introduced earlier follow the same rule (structured, kept current, and reconciled with the real thing): the channel register (item 3), the mistake ledger (items 2, 7, 21), the carry-over register (item 6), chain registrations (item 12), the stop shelf and the waiting queue (items 14, 16), the closure index (item 18), and the rewrite-candidate ledger (item 20). Keep these records as structured ledgers with defined fields, so that a recurring workflow can ask, between runs, both for the current state of a finding and for the changes that led to it, without anyone maintaining files by hand. Only trusted jobs write to a ledger, and every write first checks the schema and the latest state.

本部では中核の3つの台帳（決定・コスト・資産）を定める。前の部で出てきた記録も同じ決め（構造を持たせ、最新を保ち、実物と突き合わせる）に従う。監督の場の台帳（3）、指摘ミス台帳（2・7・21）、持ち越しの台帳（6）、チェーンの登録（12）、停止の棚と待ち列（14・16）、閉じ印の索引（18）、書き換え候補の台帳（20）である。これらの記録は、欄を定めた構造化した台帳として持つ。そうすれば、繰り返しのワークフローが、実行の合間に、発見事項の現在の状態と、そこへ至った変化の両方を問える。人が手でファイルを保守する必要は無い。台帳へ書くのは信頼されたジョブだけとし、書く前に毎回、スキーマと最新の状態を確かめる。

### 25. The decision ledger ／ 決定台帳

**Principle.** A meeting decision is not treated as recorded until it is entered in the ledger, one decision per line.

**In practice.**
- Each line holds: an id, the decision, who decided it, when, the owner, the deadline, where it is applied (required), the verification evidence, when it was verified, the supersession links (supersedes / superseded by), and a status (`open`, `delegated`, `applied`, `verified`, `superseded`). Header row and one example line: `reference/decision-ledger.md`.
- When a decision has been checked, fill in its evidence on the spot. Do not leave it for later.
- The ledger feeds the closing gate (item 8): an item with an empty application target or empty evidence is not yet closed, and its status stays `open`, `delegated`, or `applied` until the evidence is filled in.
- Make the yardstick for completion match the definition of closing. An item in `delegated` (registered with an owner, a deadline, and a watcher) is not counted as incomplete before its deadline arrives. Once the deadline passes without evidence, it counts as incomplete.
- The application target must name a point of enforcement: the gate, checker, lint, watcher, or template that acts at the moment the decision matters. A target that is only a document does not fill the field. Count decisions without a point of enforcement as "text-only decisions" and report the count at every meeting. Each one is either wired in or recorded, with a reason, as accepted to remain text-only.

**原則**：会議の決定は、1件1行の台帳へ記入するまで、記録を閉じたものとして扱わない。

**運用**：
- 各行は、識別子・決定・決めた者・日時・担い手・期限・適用先（必須）・検証の証跡・検証日時・上書きの関係（何を置き換え、何に置き換えられたか）・状態（`open`・`delegated`・`applied`・`verified`・`superseded`）を持つ。見出し行と記入例1行は `reference/decision-ledger.md`。
- 照合が済んだ決定は、その場で証跡を埋める。後回しにしない。
- 台帳は閉会ゲート（8）の材料になる。適用先か証跡が空の行は未完了であり、証跡が埋まるまで状態は `open`・`delegated`・`applied` のいずれかに留まる。
- 完了の判定の物差しと、閉じ方の定義を揃える。`delegated`（担い手・期限・見張りつきで登録した件）は、期限より前に未完了と数えない。証跡の無いまま期限を過ぎたら未完了と数える。
- 適用先の欄には、効かせる点を書く。決定が効くべき時点で働くゲート・検査器・lint・見張り・雛形である。文書だけを書いた適用先は、欄を満たしたことにならない。効かせる点の無い決定は「文章だけの決め」として数え、会議ごとにその件数を報告する。1件ずつ、接続するか、文章だけで残すことを理由つきで記録するかのどちらかで処分する。

### 26. The cost ledger ／ コストの台帳

**Principle.** Keep a ledger with one entry per delegation, and use it as measured evidence for judging operational changes.

**In practice.**
- Core fields per entry: the work key, the member and model, usage and cost (tokens and/or money; where unavailable, a substitute measure, marked as a substitute and with the reason), and elapsed time. Where the corresponding parts are in use, add optional fields: the priority tier (Part IV), the load or congestion level at the time, and how many times and how much knowledge material was consulted (Part V). One example line: `reference/cost-ledger.md`.
- Never invent values. Distinguish "empty because the data does not exist" from "empty because it was not collected," and record which.
- Automate collection with an idempotent script, so running it twice does no harm, and build the run into the regular meeting procedure.
- Judge changes (a new template, a compression, a tier change) by comparing before and after in this ledger, not by impression.

**Measured in practice.** One environment derived its cost ledger from the gate's own start-and-release log, one line per dispatch to its drafting member. Over a little under five days, the ledger held 884 dispatches totalling 78,951 seconds of wall-clock time. Token counts were recorded for none of them, output size for 25, and exit status for 16, so elapsed time was the only measure available, and only elapsed time was measured. Classifying each dispatch by its task name: health probes and gate tests took 20.8% of the time; meetings, pace checks, reviews, and other organizational work took 28.5%; the work itself took 42.5%; and 8.2% could not be classified from the name. Organizational overhead was therefore between 49% and 57% of measured time, or between 36% and 46% with health probes left out. These figures cover one member's dispatches only. The front desk's own turns, the other members, and human time were not in the ledger and were not measured. Elapsed time is not cost: it includes waiting, and overlapping runs are counted in full. No token or money share is given, because none was recorded.

**原則**：委嘱1件ごとに記帳する台帳を持ち、運用の変更を実測で評価する材料にする。

**運用**：
- 各行の基本の欄は、作業キー・職員とモデル・使用量と費用（トークン数と金額の一方または両方。取れない時は代替の物差しと、代替であることと理由）・所要時間とする。該当する仕組みを使っている場合は、任意の欄として、優先順位の区分（第4部）・その時の負荷や混雑の段階・知識を参照した回数と量（第5部）を加える。 記入例は `reference/cost-ledger.md`。
- 値を捏造しない。「記録が存在しないので空」と「集めていないので空」を区別して残す。
- 記帳は冪等な（2回走らせても害の無い）収集スクリプトで自動化し、定例の会議の手順へ組み込む。
- 変更（新しい雛形・圧縮・区分の変更）の良し悪しは、印象ではなくこの台帳の前後比較で判定する。

**実測**：ある環境では、ゲート自身の開始と解放の記録から、起案担当への投入1件ごとに1行のコストの台帳を作った。5日弱の間に、投入は884件、経過時間の合計は78,951秒だった。トークン数が残っていたのは0件、出力の大きさは25件、終了状態は16件であり、使える物差しは経過時間だけだったので、経過時間だけを測った。タスク名で分類すると、死活確認とゲートの試験が20.8%、会議・ペースの点検・見直しなどの組織の運用が28.5%、実務そのものが42.5%で、8.2%は名前から分類できなかった。したがって、運用の手間は測った時間の49〜57%であり、死活確認を除けば36〜46%である。この数字は1つの職員への投入だけを対象にしている。窓口自身の手番、他の職員、人の時間は台帳に無く、測っていない。経過時間はコストではない。待ちを含み、重なった実行もそれぞれ全量を数える。トークンと金額の割合は、記録が無いため示さない。

### 27. The asset ledger and drift detection ／ 資産台帳とずれの検出

**Principle.** Register every operational script, job, and ledger in an asset ledger, and run a script on a schedule that detects drift between the ledger and reality.

**In practice.**
- Typical drift: something running that is not registered, a registered item whose caller no longer exists, and a registered item that no longer exists. An example entry and the drift types: `reference/asset-ledger.md`.
- Record where each asset delivers its output only when that is backed by the real thing. Leave it blank rather than guess.
- Fix drift in the same cycle it is found. Left in place, drift becomes the cause of a watcher passing when it should fail, because watchers only check what the ledger tells them exists.
- New jobs are registered when they are created, and retired jobs are removed when they are retired, as part of the same change.

**From practice.** One drift check found ten mismatches at once: five recently created scheduled jobs that had never been registered, and five registered assets that no longer existed (their schedules had been deleted while the registry still listed them as enabled). An earlier report had put two of them down to an out-of-date snapshot; the real cause, leftovers in the registry, was found only after the snapshot was refreshed.

**原則**：運用のスクリプト・ジョブ・台帳を資産台帳に登録し、台帳と実物のずれを検出するスクリプトを定例で回す。

**運用**：
- 典型的なずれは、未登録の実物、呼び出し元の消えた登録、実物の無い登録である。 記入例とずれの種別は `reference/asset-ledger.md`。
- 出力の届け先は、実物の裏付けがある時だけ記入する。推測で埋めず空のまま残す。
- ずれは見つかった回に直す。放置すると、見張りが落ちるべき時に通る原因になる。見張りは台帳が在ると言うものしか見ないからである。
- 新設のジョブは新設と同じ変更で登録し、廃止のジョブは廃止と同じ変更で外す。

**実例**：ある回のずれの点検で、10件のずれが一度に出た。新設したのに登録されていない定期ジョブが5件、登録はあるが実物の無い資産が5件である（スケジュールは消したのに、台帳では有効のまま残っていた）。うち2件は、それ以前の報告で古い写しのせいとされていた。本当の原因である台帳の残骸は、写しを取り直して初めて分かった。

---

## Part IX. Usage management ／ 第9部 使用量の管理

Apply this part according to your billing model. On a **fixed allowance that resets each period**, aim for steady use that neither runs out early nor expires unused. On **pay-as-you-go or a capped budget**, aim to stay within the budget; budget left unspent is savings, not waste.

本部は、利用環境の課金形態に合わせて当てる。**周期ごとにリセットされる定額の枠**では、早く尽きることも、使わずに失効することもない安定した使い方を目指す。**従量課金や上限付きの予算**では、予算の内側に収めることを目指す。使わずに残った予算は節約であり、無駄ではない。

### 28. Pace management ／ 使用量のペース管理

**Principle.** Look at each member's usage as a pace ratio: the share of the budget used, divided by the share of the budget period elapsed. Use it to decide whether a member is over or under.

**In practice.**
- Under pace: on a fixed allowance that resets each period, give that member the next piece of useful queued work, so that paid capacity does not expire unused. On pay-as-you-go, do not create work just to spend the budget.
- On a fixed allowance, make allocation the routine check's default action, not a point for discussion. At every routine check, for each member whose period resets soon and whose pace ratio is below your under-pace line, take real queued work, heaviest first, and carry it through to dispatch within that same check. "Judgment withheld" is not a reason to dispatch nothing. Use real work only; never invent work to spend the allowance, and stay inside the safety and concurrency limits below.
- Over pace: rebalance before the limit hits, by moving work to another member, adjusting intervals, or narrowing scope.
- Do not hide early-period slack. Withholding judgment until a large share of the period has passed conceals unused capacity in the first half. Set the threshold for flagging a member as under pace low enough to catch it.
- Build the pace review into the routine check. When nothing is over or under, say so explicitly; silence is not a report.
- Find out where the consumption comes from (your own dispatches versus the member's own scheduled activity) before acting on an overage. Until then, treat it as a hypothesis.
- A push for higher utilization always stays inside safety limits and concurrency caps. Never lift a safety limit to use up the remaining allowance.
- When many members draw on one shared pool (a common rate limit or allowance), give its use a short, explicit written norm, such as "draw on the shared reserve only in an emergency," and name one member as the duty holder for each shared duty. In outside experiments where many agents exhausted a common pool, such non-binding written norms restored results better than splitting the pool into per-agent quotas; only naming a duty holder reliably produced exactly one member taking the duty; and shifting money or mutual penalties between agents worked poorly. The same experiments saw agents add rules faster than they removed them, so prune the pool's rules at the periodic review of the method.

**From practice.** A member had used 8.4% of its budget with 18% of the period elapsed, a pace ratio of 0.47, but the rule withheld any surplus judgment until 30% of the period had passed. The routine check reported no surplus, and the slack went unflagged.

**原則**：各職員の使用量を、枠の経過割合に対する使用率の比（ペース比）で見て、過不足を判定する。

**運用**：
- 余っている職員には、周期ごとにリセットされる定額の枠なら、待っている有益な仕事を次に投入し、払った枠を使わないまま失効させない。従量課金なら、予算を消化するためだけに仕事を作らない。
- 定額の枠では、配分を定例点検の議論の対象ではなく既定の動作にする。定例点検の各回で、リセットが近く、ペース比が余剰の線を下回る職員がいれば、実在の積み残しから重い順に取り、その回のうちに投入まで済ませる。「判定保留」は、何も投入しない理由にならない。使うのは実在の仕事だけである。枠を使うために仕事を作らず、下に述べる安全の上限と同時実行の上限の内側に留める。
- 超過している職員は、上限に達する前に、別の職員への振り分け・間隔の調整・範囲の絞り込みで均す。
- 前半の余りを隠さない。期間の大半が過ぎるまで判定を保留すると、前半の余剰が見えなくなる。余剰候補とする閾値は、それを拾える低さに置く。
- ペースの評価は定例点検に組み込む。過不足が無い時もその旨を明記する。無言は報告ではない。
- 超過に手を打つ前に、消費の出所（こちらの投入か、その職員自身の定期の動きか）を切り分ける。それまでは見立てとして扱う。
- 稼働率を上げる方針でも、安全の上限と同時実行の上限の内側で行う。残りの枠を使い切るために、安全の制限を外さない。
- 多くの職員が1つの共有の枠（共通のレート制限や使用枠）を使う時は、短い明文の規範（例：「共有の予備は緊急時だけ使う」）を置き、共有の役目ごとに当番を1人名指しする。多数のエージェントが共通の枠を使い切る外部の実験では、次のことが見られた。強制しない明文の規範は、枠を個々の割り当てに分けるより成績を戻した。担当をちょうど1人に揃えたのは、当番の名指しだけだった。金銭や相互の制裁の移し替えは効きが弱かった。同じ実験で、エージェントは規則を消すより足す方が速かった。共有の枠の規則は、手法の定期の見直しで刈り込む。

**実例**：ある職員は、期間の経過18%に対して枠の8.4%しか使っておらず、ペース比は0.47だった。しかし、期間の30%が過ぎるまでは余りを判定しない決めだったため、定例点検は「余剰なし」と報告し、余りは見過ごされた。

### 29. Resume after a rate or usage limit ／ レート・使用枠の上限からの再開段取り

**Principle.** When a member hits a rate or usage limit, find out from the actual source when the limit clears (and whether a fallback member or budget, approved in advance, may be used). Right then, register the stopped work with a concrete resume trigger, so that it restarts promptly once the limit clears. Do not leave it until the next routine check.

**In practice.**
- Read the reset or retry-after time from the actual source, with its time zone, and record where it came from (item 22).
- If the limit clears within the work's deadline or cycle (for example, a short rolling window against a daily meeting), arrange a one-time wake-up right after it clears and complete the work within that cycle. If it clears only after the deadline (for example, a weekly or monthly allowance), reallocate or escalate according to the role and principal boundaries (items 1, 4).
- Put the stop on the stop shelf (item 14). The one-time wake-up is itself a delegation, so it is paired with a pickup (item 11): confirm that the restarted work actually landed.
- The typical failure: work stopped by a limit is not put on the shelf and nothing watches for the reset, so it stays stopped long after capacity has returned.
- A one-time wake-up happens only if something is running at that time. On a machine that may be asleep, register it with a scheduler that runs while you are away, or record it as a check to run at the start of the next session ("Where the method runs").

**From practice.** The daily meeting's written procedure said that if the drafting member's short usage window was exhausted, the meeting would move to the next day's run. The principal rejected this: the meeting is held every day, and when the window is exhausted it waits for the reset and finishes the same morning. A short window clears within the meeting's cycle, so a one-time wake-up after the reset is the right handling.

**原則**：職員がレート制限や使用枠の上限に達したら、上限が解ける時刻（と、事前に認めた代わりの職員や予算を使えるか）を実物で確かめる。その場で、止まった仕事を具体的な再開の条件つきで登録し、上限が解けたら速やかに再開させる。次の定例点検まで放置しない。

**運用**：
- リセットまたは再試行できる時刻は、実物からタイムゾーンごと読み、出所を記録する（22）。
- 上限が仕事の期限や周期の内側で解けるなら（例：毎日の会議に対して数時間で戻る枠）、解けた直後の単発の起こし直しを組み、その周期のうちに仕上げる。期限より後にしか解けないなら（例：週次・月次の枠）、役割と責任者への区分（1・4）に従って振り分け直すか、上げる。
- 止めたことは停止の棚に載せる（14）。単発の起こし直しも委嘱の一つであり、完了を拾う仕組みと対にする（11）。再開した仕事が実際に着地したことを確かめる。
- 典型的な失敗：上限で止まった仕事を棚に載せず、リセットを見る見張りも置かないため、枠が戻った後も長く止まったままになる。
- 単発の起こし直しは、その時刻に何かが動いている時にしか起きない。休止しうる機械では、留守の間も動くスケジューラに登録するか、次の作業の開始時に回す点検として記録する（「実行の場所による読み替え」）。

**実例**：毎日の会議の手順書には、起案担当の短い使用枠が尽きていたら翌日の回へ回す、と書いてあった。責任者はこれを退けた。会議は毎日開き、枠が尽きている時はリセットを待って、その朝のうちに仕上げる。短い枠は会議の周期の内側で戻るので、リセット直後に単発で起こし直すのが正しい扱いである。

---

## Adoption order ／ 導入の順序

1. **Roles and the principal boundary (items 1–4).** Write down roles, supervision channels, and what goes to the principal.
2. **Delegation pickup and the decision ledger (items 11, 25).** From the first day, nothing is dispatched without a pickup and nothing is decided without a ledger line.
3. **The meeting with a closing gate (items 5–10).** Start a recurring meeting (daily, or once per work cycle) whose completion condition is applied-and-confirmed. From its first session, give it the standing list of every failure since the last meeting (under item 9).
4. **Stall watchers, priority tiers, and the stop shelf (items 12–16).** Add stall watchers once chains exist, and priority tiers once several lines compete for capacity. Test each watcher on a stalled state and a progressing state before trusting it.
5. **The instruction template and verification (items 21–24).** Make the template a gate, not a recommendation.
6. **Cost and asset ledgers, and usage management (items 26–29).** Add the ledgers once there is enough activity for measurement to beat impression, and set pace and limit-recovery rules to match your billing model.
7. **Memory maintenance (items 17–20).** Apply it when resident knowledge starts to crowd out working context, and never compress without the quiz and a rollback path.

1. **役割と責任者への区分（1〜4）**：役割・監督の場・責任者へ回すものを文書にする。
2. **委嘱の拾いと決定台帳（11・25）**：初日から、拾いの無い投入をせず、台帳の行の無い決定をしない。
3. **閉会ゲートつきの会議（5〜10）**：完了条件を「適用して確かめた」とする定期の会議（毎日、または作業の周期ごと）を始める。初回から、前回以降の失敗の全件の一覧（9 の下）を恒常の議題として置く。
4. **停滞の見張り・優先順位の区分・停止の棚（12〜16）**：チェーンができたら停滞の見張りを置き、複数の系統が資源を取り合うようになったら優先順位の区分を入れる。見張りは、止めた状態と進んでいる状態で試してから信じる。
5. **指示の雛形と検証（21〜24）**：雛形は推奨ではなく関門にする。
6. **コスト・資産の台帳と使用量の管理（26〜29）**：実測が印象に勝つだけの稼働量が出たら台帳を置き、課金形態に合わせてペースと上限からの再開の段取りを決める。
7. **記憶の維持（17〜20）**：常駐知識が作業の文脈を圧迫し始めたら適用する。クイズと巻き戻しの経路なしに圧縮しない。

### Scaling down ／ 小規模での軽量形

With only a few members, the containers can be lighter. The rules stay the same.
- Roles may be combined, except that drafting and verification stay apart. With two members, or with a single model family, keep the drafter and the verifier in separate sessions; the principal may act as the verifier or as the independent approver (items 1, 2, 20).
- The routine check may be folded into the meeting. Run the pace, stall, and carry-over review as the meeting's first agenda item instead of as a separate cycle. Carry-overs from routine checks (item 6) then fall under the meeting's own deferral rule (item 5).
- Where the records cannot be read by machine, compile the failure list (under item 9) by hand at the start of each meeting, from the same records. Keep resolved failures on it.
- The ledgers and registers (decisions, carry-overs, mistakes, channels, stop shelf, waiting queue, chains, cost, assets, rewrite candidates, closure index) may live in a single file, with a type column on each record. A worked single-file example with status values per type: `reference/single-file-ledger.md`.
- Supervision channels may be merged, provided that each report still names the line of work it belongs to.
- Where nothing runs unattended, replace automated watchers with a fixed checklist run at the start of every working session and every meeting: stalled handoffs (item 12), the stop shelf (item 14), and pickups still waiting (item 11). On a machine that sleeps, the same checklist also catches up on everything whose time passed during the gap ("Where the method runs"). Work the requester wants at a set frequency still needs a scheduler that runs while you are away (item 13).
- Two things are never dropped, at any scale: pairing every delegation with a pickup and a landing check (item 11), and checking results against primary material before reporting (item 21).

職員が少ない組織では、入れ物を軽くしてよい。決めそのものは変えない。
- 役割は束ねてよいが、起案と検証は分けたままにする。職員が2つだけ、または1つの系統しか使えない時は、起案者と検証者を別のセッションに分ける。責任者が検証者や独立の承認者を担ってもよい（1・2・20）。
- 定例点検は会議へ統合してよい。ペース・停滞・持ち越しの点検を、別の周期にせず会議の最初の議題として行う。その場合、定例点検からの持ち越し（6）は、会議の持ち越しの決め（5）に一本化される。
- 記録を機械で読めない環境では、失敗の一覧（9 の下）を、毎回の会議の冒頭に同じ記録から手で作る。解消済みの失敗も外さない。
- 台帳と記録の類（決定・持ち越し・指摘ミス・監督の場・停止の棚・待ち列・チェーン・コスト・資産・書き換え候補・閉じ印の索引）は1ファイルに寄せてよい。各記録に種別の欄を持たせる。 種別ごとの状態の値つきの記入例は `reference/single-file-ledger.md`。
- 監督の場はまとめてよい。ただし、各報告にどの業務系統の件かを必ず書く。
- 無人で動く仕組みが無い環境では、自動の見張りの代わりに、毎回の作業の開始時と会議の冒頭に、決まった点検表を回す。点検するのは、停滞した受け渡し（12）、停止の棚（14）、拾われていない委嘱（11）である。休止する機械では、同じ点検表で、休止の間に時刻が来たものも全て追いつかせる（「実行の場所による読み替え」）。依頼者が頻度を指定した仕事には、それでも留守の間に動くスケジューラが要る（13）。
- どの規模でも落とせない核は2つある。委嘱には完了の拾いと着地の確認を対に置くこと（11）と、成果を報告の前に一次資料と照合すること（21）である。

## Out of scope ／ 扱わないもの

- Low-level execution and congestion mechanics (concurrency caps, rate limits, gates, automatic release, draining work in flight).
- Credentials, connection details, and how to choose specific tools or vendors.
- Domain-specific practice (legal, medical, sales, and so on). This method organizes the work; it does not supply the expertise.

- 低水準の実行と混雑の機構（同時実行の上限、レート制限、ゲート、自動解除、実行中の仕事の掃き出し）。
- 認証情報、接続の詳細、特定の道具や提供元の選び方。
- 分野固有の実務（法務・医療・営業など）。本手法は仕事を組織するものであり、専門知識そのものは提供しない。

## Reviewing the method itself ／ 手法自体の見直し

Apply the closing review (item 7) to this method as a whole every so often. Ask whether each rule is still wired into a checker or a procedure, whether the principal is still correcting the same things, and whether any watcher or ledger has gone unread. Rules that are no longer consulted should be either re-wired or retired. Retire them with a recorded reason; do not let them linger as text nobody acts on. Run this review alongside the loop that grows the method (see "The loop that grows the method"); one prunes, the other adds. Adding a rule has a cost: every rule is read, checked, and obeyed on every run. A new rule names the failure it answers and why the existing rules do not already cover it.

時々、本手法の全体に閉会前の検討（7）を当てる。各決めがまだ検査器や手順に接続されているか、責任者が同じ訂正を繰り返していないか、読まれなくなった見張りや台帳が無いかを問う。参照されなくなった決めは、接続し直すか、理由を記録して退役させる。誰も従わない文として残さない。この見直しは、手法を育てる循環（「手法を育てる循環」の節）と並べて回す。一方は刈り込み、他方は足す。決めを足すことには費用がある。どの決めも毎回読まれ、当てられ、守られる。新しい決めには、それが答える失敗と、既存の決めで覆えない理由を書く。
