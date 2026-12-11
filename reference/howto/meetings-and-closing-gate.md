# Meetings, Closing Gate, and Decision Ledger ／ 会議の決定・閉会ゲート・決定台帳

> **Standalone how-to unit (`drdaip-ai-leadership`, items 5, 6, 8, 10, 25)** — Apply this unit on its own without adopting the rest of the method. Applies regardless of OS or agent runtime. (Core terms such as *principal*, *member*, *meeting*, and *routine check* are defined in [`SKILL.md`](../../SKILL.md).)
> **独立した how_to 単位（`drdaip-ai-leadership`、項目 5・6・8・10・25）** — 他の単位や全体の仕組みを導入せず、この単位だけで適用できる。OS・実行環境を問わない（責任者・職員・会議・定例点検等の基本用語は [`SKILL.md`](../../SKILL.md) を参照）。

---

## Problem you are facing ／ 直面する課題

- **Endless deferral:** Agenda items roll from session to session with excuses like "no draft yet" or "not confirmed yet" — even though AI discussion does not deepen with waiting — and unresolved findings from routine checks bounce endlessly without ever hitting a meeting agenda.
- **Decisions that exist only in text:** A decision is agreed upon and written in notes, or a tool prints "success," yet the decision is never wired into a gate, checker, watcher, or template — so the same failure happens again.
- **Stacked meetings on stale state:** A new meeting opens before the previous meeting's decisions were applied, creating conflicting or duplicate decisions.

- **終わらない先送り**：AI同士の議論は時間を置いても深まらないのに、「文案が無い」「確認中」といったチーム自身の準備不足を理由に持ち越しが続き、定例点検で出た未決も点検から点検へ転がり続ける。
- **文書止まりの決定**：会議で決めたことや道具の「成功」表示を完了とみなし、検査器・ゲート・見張り・雛形へ接続しないまま閉じて同じ失敗を繰り返す。
- **未適用の上に重なる会議**：前回の決定が実物へ適用されないまま次の会議を開き、前提と実物がずれて二重決定や二重適用が起きる。

---

## Solution ／ 解決（どうするか）

### 5. Decide in the meeting ／ 議題はその回で決める

**Principle.** An agenda item is decided in the meeting where it comes up. "Let's discuss it again next time" is not a reason to defer: discussion among AI members does not deepen with waiting, and postponing it only reaches the same conclusion later. If the principal takes part and needs time to consider, that falls under the principal-judgment reason below, with a due point, not an open-ended postponement.

**In practice.**
- Deferral is allowed only for a positive reason to wait: the item is tied to an external date, it is technically impossible before a certain time, it needs a judgment only the principal can give, or the material physically cannot be had yet. Preparation that is the team's own work is never a reason.
- Every deferral records which reason applies and the meeting (or date) at which the item will be decided.
- A deferral with no reason or no due point counts as newly created backlog.
- Before setting any due point, first write when the work would finish if started now at full effort. A due point later than that needs one of the positive reasons above, stated in one line. Where items are registered in a ledger, registration refuses a due point later than the full-effort estimate when no reason is given. An estimate of how long the work takes is never itself permission to defer it, and a list of staged deadlines is no substitute for starting.

**原則**：議題は、それが出た回で決める。「次回もう一度議論する」は持ち越しの理由にならない。AI同士の議論は時間を置いても深まらず、持ち越しても同じ結論に遅れて着くだけである。責任者が会議に加わり、考える時間を要する場合は、下の「責任者にしかできない判断」の理由に当たる。決める回を記録して扱い、期限の無い先送りにはしない。

**運用**：
- 持ち越してよいのは、待つ積極的な理由がある時だけである。外部の日付に紐付く、技術的に特定の時点より前には無理、責任者にしかできない判断が要る、材料が物理的にまだ得られない、のいずれか。チーム自身の工程である準備は理由にならない。
- 持ち越しには、どの理由に当たるかと、決める回（または日付）を記録する。
- 理由か決める回を欠いた持ち越しは、積み残しの新規発生として扱う。
- 期限を置く前に、今すぐ全力で着手したらいつ終わるかを先に書く。それより後の期限には、上の積極的な理由のどれかを1行で付ける。台帳に登録する環境では、理由の無いまま全力の見込みより後の期限を付けた登録を拒否する。所要の見込みは、それ自体が後ろ倒しの許可にはならない。段階ごとの締切を並べることは、着手の代わりにならない。

### 6. Carry-overs from routine checks are settled at the nearest meeting ／ 定例点検からの持ち越しは直近の会議で結論をつける

**Principle.** When a routine check produces something it cannot settle, the item is not passed from one check to the next. It is concluded at the nearest meeting: an ad hoc one if one is convened, otherwise the next regular one.

**In practice.**
- Register each carry-over in the ledger at the check where it arises: which check raised it, what is undecided, and why the check could not settle it.
- Registration places the item on the agenda of the next meeting to open, whether ad hoc or regular: automatically where the agenda is generated, or otherwise as a mandatory first step of meeting preparation. Give carry-overs a fixed slot in the meeting procedure, so they arrive as an agenda input and not as something someone has to remember.
- Record, for each carry-over, which meeting closed it and how.
- Cap (a policy value, not environment-dependent): a carry-over that reaches no conclusion at two consecutive meetings is treated as a violation and reported as one. The only exception is an item deferred for one of the positive reasons in item 5, with its due point recorded.

**原則**：定例点検で決めきれない件が出たら、点検から点検へ転がさない。直近の会議（臨時が立てば臨時、無ければ定例）で結論をつける。

**運用**：
- 持ち越しは、生じた点検の回に台帳へ登録する。どの点検で生じたか、何が決まっていないか、点検で決めきれなかった理由を書く。
- 登録すれば、次に開く会議（臨時・定例を問わない）の議題表へ載る。議題表を自動で作る環境では自動で、そうでない環境では会議の準備の必須の最初の手順で載せる。会議の手順に「定例点検からの持ち越し」の受け口を固定で置き、記憶頼みではなく議題の入力として届くようにする。
- 持ち越しごとに、どの会議でどう閉じたかを記録する。
- 上限（環境依存ではない方針の値）：2回続けて会議で結論が出なかった持ち越しは違反として扱い、違反として報告する。例外は、5 の積極的な理由で持ち越し、決める回を記録したものだけである。

### 8. The closing gate ／ 閉会ゲート（完了の定義）

**Principle.** A meeting is complete when its decisions have been applied to the real thing and confirmed there. Deciding them is not completion.

**In practice.**
- For each item, write the decision together with where it is applied (which procedure, job, checker, or document) and how the application is confirmed (what will be observed).
- Separate items that can be applied now from items whose effect can only be observed later. An item that can be applied now closes when it is applied and observed (`verified`). Some items cannot be observed yet: a change to the machinery still awaiting its first real run (item 23, [`machinery-regression.md`](machinery-regression.md)), or work handed to an owner with a deadline. Such an item passes this gate once the change is applied (`applied`) or the delegation is registered with an owner, a deadline, and a watcher (`delegated`). It stays on the decision ledger until it is verified in the real thing (item 25 below).
- Write "did" (the operation) and "is" (the observed state, with the time it was observed) separately. "I turned it off" is not "it is off."
- A decision counts as kept only once it is wired into the checker, gate, watcher, or template consulted at the point of action. A rule written in a document but not consulted at that point will be broken again, and the principal will have to correct the same thing twice.
- "Success" printed by a tool does not mean the effect has landed. Measure generation and ingestion separately.
- Never describe partial completion in words that sound like full completion. State what is done and what remains.

**原則**：会議の完了は、決定が実物へ適用され、実物で確かめられた時点である。決めただけでは完了ではない。

**運用**：
- 議題ごとに、決定と、適用先（どの手順・ジョブ・検査器・文書か）と、確認の方法（何を観測するか）を対で書く。
- 今すぐ適用できる件と、効果を後でしか観測できない件を分ける。今すぐ適用できる件は、適用して観測した時点で閉じる（`verified`）。まだ観測できない件もある。初回の実地の回を待つ仕組みの変更（23、[`machinery-regression.md`](machinery-regression.md)）や、期限つきで担い手へ渡した仕事である。こうした件は、変更を適用した時点（`applied`）か、担い手・期限・見張りつきで委嘱を登録した時点（`delegated`）でこのゲートを通る。実物で検証されるまでは、決定台帳に残す（下の25）。
- 「〜した（操作）」と「〜なっている（状態の実物と観測時刻）」を分けて書く。「切った」は「切れている」ではない。
- 決定は、行動の時点で参照される検査器・ゲート・見張り・雛形へ接続されて初めて守られたと扱う。文書に書いても判定点で参照されない決めはまた破られ、責任者に同じ訂正を二度させる。
- 道具が「成功」と表示しても、効果が着地したとは限らない。生成と取り込みは別々に測る。
- 一部が済んだだけの状態を、全体が終わったように聞こえる言い方で書かない。済んだ範囲と残りを分けて書く。

### 10. Do not stack meetings ／ 会議を重ねない

**Principle.** The next meeting does not open until the previous one has passed its closing gate (item 8): every item applied and confirmed or, for items awaiting a future occurrence or deadline, applied or registered with an owner, a deadline, and a watcher. If it has not, the next meeting is postponed.

**In practice.**
- The reason: stacking new decisions on top of unapplied ones pulls the premises of the decisions away from the real state of things, and opens the door to double decisions and double application.
- Record the postponement together with the condition for resuming ("previous meeting has passed its gate") — if using a stop shelf (item 14, [`stop-shelf-and-queue.md`](stop-shelf-and-queue.md)), register the postponed meeting there with a watcher. Finish the open items of the previous meeting first, then hold the meeting.
- Postponement does not mean skipping. A recurring meeting still takes place within its own cycle once the previous one clears its gate (for a daily meeting, the same day).

**原則**：前回の会議が閉会ゲート（8）を満たすまで、次の会議を開かない。閉会ゲートを満たすとは、全ての議題が適用・確認済みであるか、将来の回や期限を待つ件なら、適用済みか、担い手・期限・見張りつきで登録済みであることをいう。満たしていなければ次回は延期する。

**運用**：
- 理由：適用されていない決定の上に新しい決定を重ねると、決定の前提と実物がずれ、二重の決定と二重の適用の余地が生まれる。
- 延期は再開の条件（「前回が閉会ゲートを満たした」）とあわせて記録する（停止の棚〔14、[`stop-shelf-and-queue.md`](stop-shelf-and-queue.md)〕を使う場合は、見張りつきで棚へ登録する）。前回の未完了を先に仕上げてから開く。
- 延期は省略ではない。定期の会議は、前回がゲートを満たし次第、その周期の内側で開く（毎日開く会議なら、その日のうち）。

### 25. The decision ledger ／ 決定台帳

**Principle.** A meeting decision is not treated as recorded until it is entered in the ledger, one decision per line.

**In practice.**
- Each line holds: an id, the decision, who decided it, when, the owner, the deadline, where it is applied (required), the verification evidence, when it was verified, the supersession links (supersedes / superseded by), and a status (`open`, `delegated`, `applied`, `verified`, `superseded`). Header row and one example line: [`reference/decision-ledger.md`](../decision-ledger.md).
- When a decision has been checked, fill in its evidence on the spot. Do not leave it for later.
- The ledger feeds the closing gate (item 8): an item with an empty application target or empty evidence is not yet closed, and its status stays `open`, `delegated`, or `applied` until the evidence is filled in.
- Make the yardstick for completion match the definition of closing. An item in `delegated` (registered with an owner, a deadline, and a watcher) is not counted as incomplete before its deadline arrives. Once the deadline passes without evidence, it counts as incomplete.
- The application target must name a point of enforcement: the gate, checker, lint, watcher, or template that acts at the moment the decision matters. A target that is only a document does not fill the field. Count decisions without a point of enforcement as "text-only decisions" and report the count at every meeting. Each one is either wired in or recorded, with a reason, as accepted to remain text-only.

**原則**：会議の決定は、1件1行の台帳へ記入するまで、記録を閉じたものとして扱わない。

**運用**：
- 各行は、識別子・決定・決めた者・日時・担い手・期限・適用先（必須）・検証の証跡・検証日時・上書きの関係（何を置き換え、何に置き換えられたか）・状態（`open`・`delegated`・`applied`・`verified`・`superseded`）を持つ。見出し行と記入例1行は [`reference/decision-ledger.md`](../decision-ledger.md)。
- 照合が済んだ決定は、その場で証跡を埋める。後回しにしない。
- 台帳は閉会ゲート（8）の材料になる。適用先か証跡が空の行は未完了であり、証跡が埋まるまで状態は `open`・`delegated`・`applied` のいずれかに留まる。
- 完了の判定の物差しと、閉じ方の定義を揃える。`delegated`（担い手・期限・見張りつきで登録した件）は、期限より前に未完了と数えない。証跡の無いまま期限を過ぎたら未完了と数える。
- 適用先の欄には、効かせる点を書く。決定が効くべき時点で働くゲート・検査器・lint・見張り・雛形である。文書だけを書いた適用先は、欄を満たしたことにならない。効かせる点の無い決定は「文章だけの決め」として数え、会議ごとにその件数を報告する。1件ずつ、接続するか、文章だけで残すことを理由つきで記録するかのどちらかで処分する。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Item 5 — From practice (team's own preparation used to defer repeatedly):** Items kept rolling from meeting to meeting with reasons such as "no draft yet," "premise not yet confirmed," or "material not ready," each of them preparation the team itself owed. The principal observed that work which would have moved if the team had simply done it was still undecided after the meetings, and ruled that preparation the team owns is never a reason to defer; any deferral must name its positive reason.
- **Item 6 — From practice (stale snapshot passed from check to check all night):** An hourly drift check flagged the same stale snapshot from one evening into the next morning. Each routine check reported it again as "material for the retrospective" and passed it along. None of them could settle it, and none put it on a meeting agenda. It was closed only when the next morning's meeting took it up. Carry-overs from routine checks now go onto the next meeting's agenda at the check where they arise.
- **Item 8 — From practice (tool "success" hid missing ingestion):** A tool reported "success" for loading material into a shared store, and the item was recorded as done. When the store itself was later queried, part of the material was not there: the tool had accepted the input, but the store had not taken it in. Generation and ingestion are now measured separately, and loading is closed only once the store returns the content.
- **Item 10 — From practice (postponement without a shelf entry stayed stopped for hours):** A daily meeting was postponed because the previous one had not yet passed its closing gate, and its scheduled run was switched off. The stop was not put on the stop shelf (the registry of stopped items defined in item 14), and nothing watched for the condition to resume. The meeting stayed stopped for many hours after the previous one had closed, until the principal noticed and asked for it to start. A postponement is now registered as a stop, with "previous meeting has passed its gate" as a resume condition a machine can judge, and a watcher on it (item 14, [`stop-shelf-and-queue.md`](stop-shelf-and-queue.md)).
- **Item 25 — Evidence status:** *No standalone `From practice` incident is recorded for item 25 (adopted on design grounds as the structured backing for item 8's closing gate).*

- **項目5・実例（チーム自身の準備不足を理由に先送りが続いた例）**：議題が「文案が無い」「前提の確認がまだ」「材料が揃っていない」といった理由で、会議から会議へ持ち越され続けた。どれもチーム自身が負う準備である。責任者は、言い訳せずにやれば進んだはずのことが会議を越えても決まっていないと述べ、チーム自身の工程である準備は持ち越しの理由にならないと決めた。持ち越す時は、どの積極的な理由に当たるかを明記する。
- **項目6・実例（同じずれが点検から点検へ一晩中転がった例）**：毎時のずれの点検が、ある晩から翌朝まで、同じ「古い写し」を検出し続けた。定例点検は各回とも「反省会の材料」として再び報告して次へ回すだけで、どの回も決めきれず、会議の議題にも載せなかった。閉じたのは翌朝の会議で取り上げた時である。以後、定例点検からの持ち越しは、生じた回に次の会議の議題へ載せる。
- **項目8・実例（道具の「成功」表示の裏で取り込みが漏れていた例）**：共有の置き場へ資料を入れる道具が「成功」を返し、その件は済みとして記録された。後で置き場そのものを照会すると、資料の一部が無かった。道具は入力を受け付けていたが、置き場には取り込まれていなかった。以後、生成と取り込みを別々に測り、置き場から中身が返ることを確かめて初めて閉じる。
- **項目10・実例（延期を停止の棚へ載せず何時間も止まった例）**：前回が閉会ゲートを満たしていなかったため、毎日の会議を延期し、その定時の起動を切った。止めたことは停止の棚（項目14で定める停止項目の登録台帳）に登録されず、再開の条件を見る見張りも無かった。前回が閉じた後も会議は何時間も止まったままで、責任者が気付いて起動を求めるまで動かなかった。以後、延期は停止として登録し、「前回が閉会ゲートを満たした」を機械で判定できる再開条件とし、見張りを付ける（14、[`stop-shelf-and-queue.md`](stop-shelf-and-queue.md)）。
- **項目25・裏付けの扱い**：*項目25には引用できる単独の実例記録は無い（項目8の閉会ゲートを支える構造上の設計によるものである）。*

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Decision ledger template: [`reference/decision-ledger.md`](../decision-ledger.md)
- Collecting every failure & pre-closing review: [`failure-collection-and-review.md`](failure-collection-and-review.md)
- Registering a postponed meeting on the stop shelf: [`stop-shelf-and-queue.md`](stop-shelf-and-queue.md)
