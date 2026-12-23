# Stopped jobs stay stopped after the problem is gone ／ 停止の棚と待ち列の分離（止めたら再開を対に）

> **Standalone how-to unit (`drdaip-ai-leadership`, items 14, 16)** — Apply this unit on its own without adopting the rest of the method. Applies regardless of OS or agent runtime. (Terms: *principal* = human owner, *member* = AI staff, *gate* = mechanism or human dispatch check; full glossary in [`SKILL.md`](../../SKILL.md).)
> **独立した how_to 単位（`drdaip-ai-leadership`、項目 14・16）** — 他の単位や全体の仕組みを導入せず、この単位だけで適用できる。OS・実行環境を問わない（用語：責任者＝人間、職員＝AI、ゲート＝投入可否の判定機構または人手の確認。全用語は [`SKILL.md`](../../SKILL.md) を参照）。

> **Reading guide:** To try this unit today, reading down to the end of "Minimum start (do only this today)" is enough. "Solution" and "Why it works (Evidence from practice)" are for when you apply a specific item.
> **読み方**：今日試すだけなら、読むのは「最小形（今日これだけやる）」の終わりまでで足りる。「解決（どうするか）」と「なぜ効くか（実地の裏付け）」は、個々の項目を実際に適用する時に開く。

---

## Problem you are facing ／ 直面する課題

- **Stopped jobs stay frozen after recovery:** During an incident or load shedding, a job or mechanism is turned off without registering a resume condition or watcher. Once the incident passes, nobody remembers to turn it back on, and dashboards or jobs sit frozen indefinitely.
- **Stop shelf and waiting queue look the same:** Work that will flow automatically when capacity opens up (waiting queue) and work that was deliberately stopped for a specific reason (stop shelf) are mixed in records or on status boards, so the human cannot tell what will resume on its own and what needs its own condition.

- **回復後も止まったままの放置**：障害対応や負荷遮断でジョブや仕組みを切ったのに再開条件と見張りを付けず、負荷が去った後も表示盤やジョブが止まったまま忘れられる。
- **待ち列と意図的停止の混同**：空きが出れば自然に流れる待ち（待ち列）と、固有の理由で意図的に止めた仕事（停止の棚）が台帳や表示上で区別できず、何が自動で動き出すのか判断できない。

---

## Minimum start (do only this today) ／ 最小形（今日これだけやる）

1. **One move today:** Whenever you disable a job or pause work today, write one stop-shelf line (what was stopped, why, a concrete resume condition, and who checks it) kept separate from your normal waiting list.
2. **How to check it worked:** Confirm you can tell at a glance what will resume automatically versus what stays stopped, and that the paused item is re-enabled and verified in the real output once its condition clears.
3. **Skip for now:** Daily automated sweeps, four-party gate stop/restore registries, and dedicated status dashboards can be added later.

1. **今日入れる1手**：今日ジョブや作業を止める時は、通常の待ち列とは別の場所に1行だけ「停止の棚」（何を止めたか・理由・具体的な再開条件・確認担当）を書いてから止める。
2. **確かめる印**：自然に流れる待ちと意図的な停止が一目で区別でき、条件が戻った後に止めた作業が放置されず実物で再開確認されることを確かめる。
3. **今日まだ要らないもの**：毎日の自動掃除スクリプト、ゲート別の4者登録簿、専用の状態表示盤は停止件数が増えてからでよい。

---

## Solution ／ 解決（どうするか）

### 14. Watch what was stopped until it restarts ／ 止めたものは再開まで見守る

**Principle.** Anything stopped (a dispatch, a held task, a disabled mechanism) gets a resume condition and a watcher at the moment it is stopped, and is followed until the restart is confirmed in the real thing. Separately, obsolete waits and records are judged and cleared every day.

**In practice.**
- A stop is real only once it is registered on the stop shelf.
  - **Required fields:** what was stopped and its kind (a dispatch, a job, or a mechanism), who stopped it and when, why, a resume condition a machine can judge (or, for a stop that will not resume, the reason for retiring it in `closed_note`), and the watcher that checks it (none needed once retired).
  - **Recommended fields:** the release mode (automatic, or manual until a stated time), the steps that confirm the restart actually landed, where the work delivers its output, the time last shown in the regular report (`presented_at`, required when the report section below is used), and a status (`stopped` → `resumed-unconfirmed` → `resumed-confirmed`, or `closed` with `closed_note`).
  - Watchers cannot see stops that are not on the shelf. A filled-in example: [`reference/stop-shelf.md`](../stop-shelf.md).
- A hold whose reason is "technically impossible before a certain time" records its fixed point and the evidence for it in `reason`, and the fixed point's arrival as its `resume_condition`, under the test defined once in item 5 ([`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)). A hold of that kind that names no fixed point is not registered; the item goes back into active work.
- Prefer automatic release once the condition holds. Release that only a human can perform leaves things stopped long after recovery.
- For each gate and each mechanism that can stop work, register four things in advance: who approves passage (the owner of the process it protects, not the member that built it), what a machine checks before any human looks, who may stop it, and who may restore it. Stopping and restoring are separate questions; a stop that only its builder knows how to undo stays stopped.
- A daily sweep closes waits that are obsolete or expired and records that are no longer needed. Two kinds are never closed by the sweep: items where resuming versus closing changes real-world harm, and items whose basis cannot be verified.
- Show what is stopped in its own section of a regular report the principal already reads: new stops every time the report goes out, and the full shelf on a fixed longer cycle. Every entry carries either a resume condition or, for a stop that will not resume, the reason for retiring it, together with the time it was last presented. An entry with neither is reported as incomplete.
- The shelf is complete only when a stop that is not on it can be found. On a schedule, compare the shelf with the real sources of stops (the scheduler's disabled and deleted jobs, held delegations, switched-off mechanisms) and register or report every stop missing from the shelf. Judge the shelf by this comparison, not by its number of entries.
- **Check your own side before shelving on someone else.** *(Proposed, not yet adopted as a standing rule; treat as an optional trial check.)* Before shelving an item as "awaiting the principal's decision" or "continuing," check in one line whether every piece of work on your own side that comes before that decision is finished: material gathered, drafts prepared, routes tried, and the question written in the form item 4 requires ([`role-and-boundary.md`](role-and-boundary.md)). If anything is unfinished, note on the item that own-side work is unfinished (in a ledger with a fixed status vocabulary, record it as work in progress with that work and its owner, not as a new status value), name that work and its owner, and keep it in the team's active work; the "awaiting decision" label does not cover it. Only the part that truly waits on someone else goes on the shelf.

**原則**：止めた投入・保持した作業・無効化した仕組みには、止めた時点で再開条件と見張りを対にし、再開が実物で確かめられるまで追う。あわせて、廃止・失効した待ちと不要になった記録は、毎日、自分で判定して閉じる。

**運用**：
- 止めたことになるのは、停止の棚に登録した時だけである。
  - **必須の欄**：何を止めたかとその種別（投入・ジョブ・仕組み）、止めた者と日時、なぜ、機械で判定できる再開条件（再開しない停止では代わりに廃止の理由 `closed_note`）、それを見る見張り（廃止して閉じた後は不要）。
  - **推奨の欄**：解除の方式（自動、または時刻を区切った手動）、再開が実際に着地したことを確かめる手順、仕事の届け先、定期の報告で最後に示した時刻（`presented_at`。下の定期報告の節を使う場合は必須）、状態（停止中→再開・未確認→再開・確認済み、または `closed_note` を付けた閉鎖）。
  - 見張りは、棚に無い停止を見られない。記入例は [`reference/stop-shelf.md`](../stop-shelf.md)。
- 理由が「技術的に特定の時点より前には無理」である保留は、固定点とその根拠を `reason` に、固定点の到来を `resume_condition` に書く。審査は項目5（[`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)）の1か所で定める。この種の保留で固定点を名指していないものは登録せず、その件を進行中の仕事に戻す。
- 条件が満たされたら自動で解除する形を優先する。人手でしか解除できない形は、回復の後も止まったままを生む。
- ゲートと、仕事を止めうる仕組みごとに、次の4点を事前に登録する。通過を承認する者（作った職員ではなく、それが守る工程の責任者）、人が見る前に機械が確かめること、止めてよい者、戻してよい者。止めることと戻すことは別の問いである。作った者しか戻し方を知らない停止は、止まったままになる。
- 毎日の掃除で、廃止・失効した待ちと不要な記録を閉じる。ただし、再開か閉鎖かで実害が変わるものと、根拠を確かめられないものは閉じない。
- 止まっている物は、責任者が既に読んでいる定期の報告の中に、独立の節として示す。新しい停止は報告の毎回、棚の全件は決まった長めの周期で示す。各行は、再開条件か、再開しない停止なら廃止の理由のどちらかを持ち、最後に示した時刻を添える。どちらも無い行は、未完成として報告する。
- 棚が完全と言えるのは、棚に無い停止を見つけられる時だけである。決まった周期で、棚を停止の実際の出どころ（スケジューラの無効化・削除したジョブ、保持した委嘱、切った仕組み）と突き合わせ、棚に無い停止を全て登録するか報告する。棚の判定は、行の数ではなく、この突き合わせで行う。
- **他者待ちで棚へ置く前に、自陣を点検する**：*（提案段階：恒常の決めとしては未採用。任意の試しの点検として扱う）* 件を「責任者の判断待ち」や「継続」として棚へ置く前に、その判断より手前にある自陣の作業が全て終わっているかを1行で点検する。材料を集めた、案を用意した、経路を試した、問いを項目4の形で書いた（[`role-and-boundary.md`](role-and-boundary.md)）、の各点である。終わっていない作業があれば、その件に自陣の作業が未完了であることを記し（固定語彙の台帳では、状態の新しい値としてではなく、進行中の作業としてその作業と担い手を記す）、その作業と担い手を名指して、チームの進行中の仕事に残す。「判断待ち」の札には入れない。棚へ置くのは、本当に他者を待つ部分だけである。

### 16. Distinguish the waiting queue from the stop shelf ／ 待ち列と停止の棚の区別

**Principle.** Work that will flow once the gate opens or capacity frees up (the waiting queue) and work that was deliberately stopped for a reason (the stop shelf) are kept separate, both in the ledgers and on the display. Opening the gate releases the queue, not the shelf. Shelved work resumes only when the condition it was stopped under is met.

**In practice.**
- Keep the two in separate records, or at least separate record types, with separate fields. The queue carries a tier, a deadline, and an expiry. The shelf carries the fields defined in item 14 above.
- Make the difference visible at a glance on any status board. When the two are mixed, the principal reads stopped work as "just waiting" and cannot tell what will happen on its own.
- **One priority queue per scarce delegate.** When a delegate can take only a little work at a time (a member with a small allowance, a single slow worker, an outside service with a tight cap), keep one queue for it, not one per requester. Order that queue by tier (item 15, [`priority-and-gate-contract.md`](priority-and-gate-contract.md)) and, before each dispatch, read the delegate's real remaining capacity (item 28, [`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)); dispatch only when the remaining amount covers the job. Requesters that each keep their own list for the same delegate cannot see one another's demand, and whoever sends first keeps the slot. An empty (zero-byte) or error-only return is a failure, not a result: the item goes back into the queue at its own tier, with the failed attempt recorded. When an item has been put back a set number of times, or the delegate answers with a limit or a credential failure, it leaves the queue for the stop shelf with a resume condition (item 29, [`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)). The number of put-backs allowed is a self-set valve (item 28, "Who may set limits and end conditions") and is reported as such when it is reached.
- **Work that waits for an approval waits on the stop shelf, not in the queue.** Work that pauses for a person's approval releases the capacity and the locks it holds while it waits. Because it must not resume merely when capacity opens, record it on the stop shelf with the approval's arrival as its resume condition (item 14), not in the waiting queue; once approval arrives, re-enter the gate or waiting queue to take capacity and locks again. On resuming, a step with an outside effect (a send, a write, a payment) that the record shows as done is not done again, and a step recorded as started but not confirmed is checked against the real thing before anything is repeated. The mechanism-layer form is in the sister skill `congestion-control` ([`concurrency-gate-and-classes.md`](https://github.com/m15079hn/congestion-control/blob/main/reference/howto/concurrency-gate-and-classes.md) and [`running-work-and-resident-restart.md`](https://github.com/m15079hn/congestion-control/blob/main/reference/howto/running-work-and-resident-restart.md)).

**原則**：ゲートが開くか空きが出れば流れる待ち（待ち列）と、理由があって意図的に止めた記録（停止の棚）を、台帳でも表示でも区別する。ゲートが開いて流れるのは待ち列であり、停止の棚の分ではない。停止の棚の分は、止めた時の条件が満たされて初めて再開する。

**運用**：
- 両者は別の記録か、少なくとも別の種別にし、欄も分ける。待ち列は区分・締め・失効を持つ。停止の棚の欄は 14 の定義による。
- 稼働の表示では、違いが一目で分かるようにする。混ぜると、責任者は止めたものを「待っているだけ」と読み、何が自然に動くのかを判断できない。
- **希少な委嘱先には、1つの優先待ち行列を置く**：一度に少ししか受けられない委嘱先（枠の小さい職員、1本ずつしか流せない担い手、上限の厳しい外部サービス）には、依頼元ごとではなく、委嘱先ごとに1つの待ち行列を持つ。順序は区分（15、[`priority-and-gate-contract.md`](priority-and-gate-contract.md)）に従い、出す前に毎回、委嘱先の実質の残量を読み（28、[`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)）、残量が仕事を賄える時だけ出す。依頼元がそれぞれ同じ委嘱先への一覧を持つと、互いの需要が見えず、先に送った側が枠を取り続ける。空（0バイト）やエラー文だけの戻りは、成果ではなく失敗である。その件は同じ区分のまま待ち行列へ戻し、失敗した試行を記録する。決めた回数だけ戻した件や、委嘱先が上限・認証の失敗を返した件は、待ち行列から外し、再開の条件を付けて停止の棚へ移す（29、[`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)）。戻してよい回数は自ら置いた弁であり（28、「上限・終了条件を置ける者」）、達した時はその旨を報告する。
- **承認待ちは、待ち列ではなく停止の棚に置く**：人の承認で止まった仕事は、待っている間、抱えている枠とロックを放す。空きが出ただけで再開してはならないため、待ち列ではなく「承認の到着」を再開条件とする停止の棚（14）へ置き、承認が下りた後に改めてゲートまたは待ち列へ入れて枠とロックを取り直す。再開の時は、記録が「済んだ」と示す外への作用（送信・書き込み・支払い）の段を、もう一度行わない。「始めた」とだけ記録され、済んだことが確かめられていない段は、何かをやり直す前に実物で確かめる。機構の層での形は、姉妹スキル `congestion-control` にある（[`concurrency-gate-and-classes.md`](https://github.com/m15079hn/congestion-control/blob/main/reference/howto/concurrency-gate-and-classes.md)・[`running-work-and-resident-restart.md`](https://github.com/m15079hn/congestion-control/blob/main/reference/howto/running-work-and-resident-restart.md)）。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Item 14 — From practice (unregistered stop left a dashboard frozen overnight):** During load shedding, the job that refreshes the status board was switched off. The stop was not registered and nothing watched for the condition to resume, so after the load had passed, the board stayed frozen until the next morning, when its staleness was noticed. A second board had the same gap. Both jobs were re-enabled by hand.
- **Item 14 — From practice (stopped items invisible as a set):** Jobs had been stopped or deleted in several places over time, and no one view showed them together; the principal could not tell what was stopped, why, or whether it would come back. The report section, the resume-or-retire field, and the comparison against the real sources of stops were added together.
- **Item 14 — Evidence status (own-side check before shelving; proposal):** *Proposed by a team member acting as an outside observer of the team's work, who noted that items labeled "awaiting the principal" or "continuing" sometimes still had preparation the team itself owed. No standalone incident has yet been recorded against this check, and whether to adopt it has not been decided.*
- **Item 16 — From practice (records separated them, but the status board did not):** On the status board, the stop shelf and the waiting queue appeared under labels the principal could not tell apart, and the principal asked which items would start on their own. The distinction existed in the records (the queue flows when the gate opens; shelved work resumes only on its own condition) but not on the display.
- **Item 16 — From practice (a scarce member, several senders, an empty return):** Work for one drafting member with a limited allowance reached it from several lines of work, and one delegated task came back as a zero-byte file. The team decided to hold work for that member in a single priority queue that reads the remaining allowance before each dispatch, and to treat a zero-byte return as a failure that goes back into the queue. *The queue was adopted as a direction; its first full run has not yet been recorded.*
- **Item 16 — Evidence status (approval waits and outside effects on resume):** *No standalone incident is cited. Added on design grounds; the mechanism-layer note is recorded in the sister skill.*

- **項目14・実例（棚に登録せず切った表示盤更新ジョブが翌朝まで止まった例）**：負荷遮断の際、稼働の表示盤を更新するジョブを切った。止めたことは登録されず、再開の条件を見る見張りも無かった。負荷が去った後も表示盤は止まったままで、翌朝に古さに気付いて初めて分かった。もう1つの表示盤にも同じ漏れがあった。2つのジョブとも手で有効に戻した。
- **項目14・実例（止まっている物が一覧で見えなかった例）**：時期も場所もばらばらに止めた・消したジョブがあり、まとめて見る面が無かった。責任者は、何が・なぜ止まっていて、戻るのかどうかを判断できなかった。報告の節、再開か廃止かの欄、停止の実際の出どころとの突き合わせを一度に足した。
- **項目14・根拠の状態（棚へ置く前の自陣の点検。提案）**：*チームの仕事を外から見る立場の職員が提案した。「責任者の判断待ち」「継続」の札の付いた件に、チーム自身が負う準備がまだ残っていることがある、という気づきである。この点検に当てた単独の実例はまだ記録しておらず、採るかどうかも決まっていない。*
- **項目16・実例（記録では分けていたが表示で区別できなかった例）**：稼働の表示盤では、停止の棚と待ち列が、責任者には区別のつかない表示で並んでいた。責任者は、どれが自然に動くのかを尋ねた。区別（待ち列はゲートが開けば流れ、棚の分はそれぞれの条件で初めて再開する）は記録の側にはあったが、表示には無かった。
- **項目16・実例（希少な担い手・複数の送り手・空の戻り）**：使用枠の限られた起案担当の職員へ、仕事が複数の系統から届いていた。委嘱した仕事の1件は、0バイトのファイルで戻った。チームは、その職員への仕事を、出す前に毎回残量を読む1つの優先待ち行列で持ち、0バイトの戻りは失敗として待ち行列へ戻す、と決めた。*待ち行列は方向として採ったものであり、全体を通した初回の稼働はまだ記録していない。*
- **項目16・根拠の状態（承認待ちと、再開時の外への作用）**：*引用できる単独の実例は無い。設計上の理由で足した。機構の層の根拠の状態は、姉妹スキルの側に記録した。*

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Stop shelf example entry: [`reference/stop-shelf.md`](../stop-shelf.md)
- Single-file ledger keeping `stop` and `queue` as distinct types: [`reference/single-file-ledger.md`](../single-file-ledger.md)
- Minimum gate contract (G4, G5 for queue/shelf separation and automatic release): [`reference/gate-minimum.md`](../gate-minimum.md)
- Other silent-stop causes — handoff stalls between stages: [`stalls-and-chains.md`](stalls-and-chains.md)
- Other silent-stop causes — pairing delegations with pickups and resume watchers: [`self-contained-delegation.md`](self-contained-delegation.md)
- Resuming work stopped by rate/usage limits: [`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)
