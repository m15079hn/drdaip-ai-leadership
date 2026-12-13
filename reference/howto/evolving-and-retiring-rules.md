# Growing the Skill from Failures and Retiring Stale Rules ／ 手法を育てる循環と手法自体の見直し・退役

> **Standalone how-to unit (`drdaip-ai-leadership`, The Loop That Grows the Method & Reviewing the Method Itself)** — Apply this unit when rules stop feeding back into skills and checkers, when authoring new skills, or when pruning obsolete rules that linger unread. Applies regardless of OS or agent runtime. (Core terms such as *principal*, *member*, *meeting*, and *resident knowledge* are defined in [`SKILL.md`](../../SKILL.md).)
> **独立した how_to 単位（`drdaip-ai-leadership`、手法を育てる循環・手法自体の見直し）** — 失敗からスキル・検査器への還流が切れている時、新しいスキルを書く時、形骸化した決めを退役させたい時に単独で適用できる。OS・実行環境を問わない（責任者・職員・会議・常駐知識等の基本用語は [`SKILL.md`](../../SKILL.md) を参照）。

---

## Problem you are facing ／ 直面する課題

- **Broken feedback loop from failure to skill:** Corrections are decided in meetings or patched into one agent's chat, yet the skill and its checkers stay stale — so the drafting/verification loop keeps missing the same class of mistake.
- **Rule accumulation & dead prose:** Rules keep being added without pruning; every unused line still consumes context and checking cost on every run, or stays around as prose nobody consults.

- **失敗からスキル・検査器への還流の断絶**：会議で訂正が決まってもスキルや検査器へ反映されず、起案・検証の周回を何度回しても同じ誤りを拾えない。
- **決めの肥大と形骸化**：決めを足す一方で刈り込まないため、誰も参照しない文が毎回の読み込み・点検の費用を食い続ける。

---

## Solution ／ 解決（どうするか）

### The loop that grows the method ／ 手法を育てる循環

**Principle.** The method is never finished. It grows through a fixed loop. Work in practice produces failures. Every failure is collected and brought to the meeting (the failure list under item 9, [`failure-collection-and-review.md`](failure-collection-and-review.md)). The meeting turns it into a rule, together with the place where the rule is applied (items 5, 8, [`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)). The rule is carried into the skill, its checkers, and each member's resident knowledge (items 19, 20: [`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md); item 23: [`machinery-regression.md`](machinery-regression.md)). The next round of work runs on the updated skill, and the recurrence count shows whether the loop has closed. A failure that leaves no trace in the skill will happen again.

**In practice.**
- The meeting is the hub of the loop. The failures since the last meeting come in, and decided rules go out. Run the loop at the meeting's own cadence. (If you do not hold formal meetings, use a scheduled review checkpoint as the hub and carry decided rules directly into your skill, checkers, and instructions.)
- Carry decisions into resident knowledge through a regular sync (item 19, [`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md)): decided rules only, each line with its source. Advance the sync's marker only after the absorbed content has been confirmed in the files themselves. A sync that ran but did not land does not count.
- Carry rules into the skill and its checkers as well, not only into resident knowledge. The drafting and verification loop (item 2, [`verification-and-reporting.md`](verification-and-reporting.md)) applies only the rules written in the skill and the mistake ledger. A correction missing from them cannot be caught by that loop, however many times it runs.
- Measure where the loop breaks. At each meeting, count the decided rules and mistake-ledger entries not yet reflected in the skill or its checkers, with the age of each. A skill whose last update is much older than the latest correction is the clearest sign that the path from the meeting to the skill has been cut.
- A change to a skill follows the same discipline as any other rewrite. The candidate is drafted, checked against primary material, and reviewed by an independent reviewer before it is applied (item 2, [`verification-and-reporting.md`](verification-and-reporting.md); item 20, [`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md)), and protected by regression cases where a checker is involved (item 23, [`machinery-regression.md`](machinery-regression.md)).
- **When writing a skill:** Give it one job and state the conditions under which it applies. Keep project-specific names and conventions in a single manifest that every skill reads, rather than repeating them inside each skill. Limit the instructions to what guides the work, and move verification into tests and automated checks. Place a human check where a judgment is needed, and make the stop conditions rules of the repository rather than sentences inside the skill.
- **Build skills from real failures:** Write a skill from the failures you had to correct when an agent worked without it. Test each line by asking whether the agent would go wrong without it; a line whose removal changes nothing is pure cost. Write the evaluation before the skill. Choose the skill's description with trigger queries that include both the requests it should catch and near misses it should not. Keep each skill small and confined to one purpose.
- Where a lesson is general enough to share, generalize it, remove anything that identifies people, organizations, or the environment, and feed it into the published form of the skill as well. This skill is itself a product of that loop.
- Treat any leak of personal or internal information into a published form as the most serious class of incident, above every other defect, and prevent it by structure, not by care. The same class covers a leak into a pre-publication copy or review material, even when nothing reached the public repository. Keep an allow-list of the files that may be published; adding a file to it is a deliberate, separate act. Before anything is sent, the upload step checks every file against the list and runs an identifier scan (internal paths, internal role names, channel identifiers, real addresses, personal contacts, names and places); if a single file fails either check, nothing is uploaded. Keep working documents, apply scripts, and backups outside the folder that holds the published files, and build review material only from published or to-be-published files.
- When writing the growth record of a unit (failure → the principal's correction → the mechanism), rebuild it from the primary record: the correction and the decision in their original recorded words, not impressions or later summaries, which carry hindsight. Publish only a generalized, anonymized derivative; the internal record itself never leaves. The derivative passes the same allow-list, identifier scan, and independent review as any other published change.
- This loop adds and sharpens rules one failure at a time. The periodic review of the whole method below retires rules that are no longer consulted. Run both.

**原則**：手法は完成しない。決まった循環で育つ。実戦で失敗が生じる。失敗は全件集めて会議へ持ち込む（9 の下の失敗の一覧、[`failure-collection-and-review.md`](failure-collection-and-review.md)）。会議はそれを、適用先とあわせて決めにする（5・8、[`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)）。決めは、スキル、その検査器、各職員の常駐知識へ運ばれる（19・20：[`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md)、23：[`machinery-regression.md`](machinery-regression.md)）。次の仕事は育ったスキルの上で回り、再発の数が、循環が閉じたかどうかを示す。スキルに跡を残さない失敗は、また起きる。

**運用**：
- 循環の要は会議である。前回以降の失敗が入り、決まった決めが出ていく。循環は会議の周期で回す（定期の会議を持たない場合は、決まった見直しの場を代わりの要とし、決めたルールをスキル・検査器・指示書へ直接運ぶ）。
- 決定は定期の同期で常駐知識へ運ぶ（19、[`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md)）。運ぶのは決まった決めだけで、各行に出典を付ける。同期の印は、吸収した中身をファイルの実物で確かめた後にだけ進める。走ったが着地しなかった同期は、同期に数えない。
- 決めは常駐知識だけでなく、スキルと検査器にも運ぶ。起案と検証の周回（2、[`verification-and-reporting.md`](verification-and-reporting.md)）が当てるのは、スキルと指摘ミス台帳に書かれた決めだけである。そこに無い訂正は、周回を何度回しても拾えない。
- 循環の切れ目を測る。会議ごとに、スキルや検査器へまだ反映していない決定と指摘ミス台帳の項目を数え、それぞれの経過日数を添える。スキルの最終更新が直近の訂正よりずっと古ければ、会議からスキルへの経路が切れている最も明らかな徴候である。
- スキルの改修も、他の書き換えと同じ作法に従う。候補を起案し、一次資料と照合し、適用の前に独立した点検者の点検を通す（2：[`verification-and-reporting.md`](verification-and-reporting.md)、20：[`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md)）。検査器が絡む時は回帰のケースで守る（23、[`machinery-regression.md`](machinery-regression.md)）。
- **スキルを書く時の作法**：1つの仕事と、それが当たる条件を書く。プロジェクト固有の名前や約束は、各スキルの中に繰り返さず、1つのマニフェストに置いて、各スキルがそれを読む。指示は作業を導くことに絞り、検証はテストと自動の検査へ分ける。判断の要る箇所に人の確認を置き、止める条件はスキルの中の文ではなく、リポジトリの規則にする。
- **実戦の失敗から書く**：スキルは、スキル無しでエージェントを走らせた時に補ってやった失敗から書く。各行について、それが無いとエージェントが間違えるかを問う。消しても何も変わらない行は費用でしかない。評価はスキルより先に書く。スキルの説明文は、起動の問い合わせの組で選ぶ。組には、当たるべき依頼と、当たってはならない近傍の外れの両方を含める。スキルは小さく、一つの目的に絞る。
- 一般に通じる教訓は、人・組織・環境を特定できるものを除いて一般化し、公開する形のスキルへも運ぶ。本スキル自体が、この循環の産物である。
- 公開物への個人情報・内部情報の混入は、他のどの欠陥よりも上の、最も重い事故として扱い、注意ではなく構造で防ぐ。公開前の写しや点検材料への混入も、同じ事故の型として扱う。公開してよいファイルの肯定リストを持ち、リストへの追加は意図した別の手順とする。アップロードの段は、送る前に全ファイルをリストと照合し、識別子の走査（内部のパス・内部の役割名・場の識別子・実アドレス・個人の連絡先・氏名と地名）を行う。どちらかで1件でも当たれば、何もアップロードしない。作業文書・適用の台本・バックアップは、公開物を置くフォルダの外に置く。点検の材料は、公開物または公開予定物だけから組む。
- 単位の成長の軌跡（失敗→責任者の指摘→仕組み化）を書く時は、一次記録から組み直す。指摘と決定を、記録された原文のまま材料にする。後からの視点が混じる印象や要約からは組まない。公開するのは一般化・匿名化した派生物だけで、内部の記録そのものは外へ出さない。派生物も、他の公開の変更と同じく、肯定リスト・識別子の走査・独立した点検を通す。
- この循環は、失敗1件ごとに決めを足し、研ぐ。下の手法全体の定期の見直しは、参照されなくなった決めを退役させる。両方を回す。

### Say what a new safeguard does: four functions ／ 新しい失敗防止の仕組みは働きを先に言う（4つの働き）

**Principle.** Before adding any safeguard (a checker, watcher, gate, ledger, or rule), say which of four functions it serves, and judge it by that function's yardstick. The four borrow their shape from an immune system; the analogy is a sorting aid, not a claim that the two work alike.

**In practice.**
- **Screening at the entrance** keeps known sources of error out (an allow-list before publishing, a template gate before dispatch). Its yardstick is whether the count of actual leaks stays at zero, not whether a mechanism exists.
- **Learned defense** turns a failure into a mechanism (the loop above). It is complete only when a measured recurrence count shows the failure has stopped, not when the mechanism has been built. Test it at a cadence fixed in advance by replaying a real failure in the shape it actually took, not only with synthetic cases.
- **Surveillance of internal decay** catches staleness, unapplied decisions, and stalls while they are small. Watch for the appearance of abnormal signals, and also for expected normal signals that fail to arrive: a completion report that never came, a high-water mark that stopped moving, a scheduled heartbeat that was skipped. Give each expected signal a deadline, and treat its absence at the deadline as the alarm (a "missing-self" check: the alarm is the missing sign of health, not the presence of a sign of trouble).
- **Tolerance** keeps the defenses from harming the organization they protect. Watchers multiplying, false alarms, and the load and inattention they cause are an overreaction. Give new watchers an entry condition: they name the failure they answer, why no existing watcher covers it, where they report, and when they close. Bundle watchers that fire on the same root cause into one, and fix the cause. A watcher that keeps firing because its own specification contradicts a standing rule (for example, it is told to check something another rule forbids it to read) is fixed by correcting its target definition, not by getting used to the noise.

**原則**：失敗防止の仕組み（検査器・見張り・ゲート・台帳・決め）を足す前に、4つの働きのどれを担うかを言い、その働きの物差しで測る。4つの形は免疫の仕組みに倣ったものだが、整理の補助であり、両者が同じに働くという主張ではない。

**運用**：
- **入口での排除（検疫）**：既知のエラー源を入れない（公開前の肯定リスト、投入前の雛形の関門など）。物差しは、仕組みがあることではなく、漏れの実例が0のまま保てているかである。
- **失敗を仕組みに変える（獲得免疫）**：上の循環がこれに当たる。完了は仕組みを作った時点ではなく、再発の数を測って止まったと確かめた時点とする。先に決めた周期で、実際に起きた失敗をその形のまま再現して試す。作った試験の場面だけに頼らない。
- **内から出る劣化の監視（腫瘍監視）**：陳腐化・未適用・停滞を小さいうちに拾う。異常な信号が出ることだけでなく、来るはずの正常な信号が来ないことも拾う。届くはずの完了の報告、進むはずの到達点、定時の生存報告などである。来るはずの信号には期限を付け、期限までに来ないこと自体を警報とする（missing-self 型。警報の元は、異常の兆しが出たことではなく、健全の印が欠けたことである）。
- **守りが組織を害さないための調整（自己寛容）**：見張りの増殖と誤警報、それが生む負荷と注意の浪費は、守りの過剰として扱う。新しい見張りには入口の条件を置く。答える失敗、既存の見張りで覆えない理由、報告の届け先、閉じる条件の4つを書けた時だけ置く。同じ根原因で鳴る見張りは1つに束ね、原因の側を直す。仕様の矛盾で鳴り続ける見張り（例：ほかの決めで読んではならない対象を見張り対象に含めている）は、雑音に慣れるのではなく、対象の定義を直す。

### Reviewing the method itself ／ 手法自体の見直し

**Principle & in practice.** Apply the closing review (item 7, [`failure-collection-and-review.md`](failure-collection-and-review.md)) to the method as a whole every so often:
- Ask whether each rule is still wired into a checker or a procedure, whether the principal is still correcting the same things, and whether any watcher or ledger has gone unread.
- Rules that are no longer consulted should be either re-wired or retired. Retire them with a recorded reason; do not let them linger as text nobody acts on.
- Run this review alongside the loop that grows the method above; one prunes, the other adds.
- Adding a rule has a cost: every rule is read, checked, and obeyed on every run. A new rule names the failure it answers and why the existing rules do not already cover it.
- Pair every addition with a pruning step. A change that adds a rule names, in the same change, an existing rule it replaces, merges, or retires, or records that none could be retired and why. Outside studies of agent groups found rules being added far more often than removed, so that today's fix becomes tomorrow's procedural bloat; they also found that a written assignment of who does what worked better than payments or mutual sanctions.

**原則と運用**：時々、本手法の全体に閉会前の検討（7、[`failure-collection-and-review.md`](failure-collection-and-review.md)）を当てる。
- 各決めがまだ検査器や手順に接続されているか、責任者が同じ訂正を繰り返していないか、読まれなくなった見張りや台帳が無いかを問う。
- 参照されなくなった決めは、接続し直すか、理由を記録して退役させる。誰も従わない文として残さない。
- この見直しは、上の手法を育てる循環と並べて回す。一方は刈り込み、他方は足す。
- 決めを足すことには費用がある。どの決めも毎回読まれ、当てられ、守られる。新しい決めには、それが答える失敗と、既存の決めで覆えない理由を書く。
- 追加には必ず刈り込みを対にする。決めを足す変更では、同じ変更の中で、置き換える・統合する・退役させる既存の決めを名指しする。退役させられる決めが無ければ、その旨と理由を記録する。エージェントの群れについての外部の研究では、決めは消されるよりはるかに多く足され、今日の対策が次の手続きの肥大になっていた。同じ研究では、誰が何をするかを書面で指定する方が、金銭や相互の制裁より効いた。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Evidence status:** *Two standalone `From practice` incidents are attached below (the case of internal documents beside the published files, and the watcher that alarmed against the team's own rules).* The rest of this meta-unit rests on this published skill itself — most of whose operational items carry anonymized accounts of real failures — as a direct product of running the growth loop alongside periodic pruning. Parts of the review section also rest on published outside studies, as touched on there.

- **裏付けの扱い**：*単独の実例記録が2件ある（公開物の隣に置かれた内部文書の件と、チーム自身の決めに逆らって鳴り続けた見張りの件。下に収録）。* それ以外の部分は、本公開スキルそのもの（運用項目の多くに実際の失敗を起源とする匿名化実例を備える構造）が、この循環と定期の刈り込みを回し続けた直接の産物であることに拠る。見直しの節の一部は、節中で触れる外部の公開研究にも拠る。
- **Loop — From practice (internal documents beside the published files):** Internal working documents and apply scripts had accumulated in the local folder that held the published skill files. Nothing reached the public repository, but an evaluation copy assembled from that folder carried them. The front desk moved the documents aside and added a sentence to the checklist, and stopped there. The principal ranked the case as the most serious class of incident and pointed out that structural prevention had been possible as soon as the documents were found. An allow-list and an identifier scan that stop the whole upload were put in place the same day and tested against the quarantined documents.
- **循環・実例（公開物の隣に置かれた内部文書）**：公開しているスキルのファイルを置くローカルのフォルダに、内部の作業文書と適用の台本が溜まっていた。公開のリポジトリには届いていなかったが、そのフォルダから組んだ評価用の写しには入っていた。窓口は文書を隔離し、点検手順に一文を足すところで止まった。責任者はこれを最も重い事故と格付けし、文書を見つけた時点で構造による防止ができたはずだと指摘した。アップロード全体を止める肯定リストと識別子の走査は、同じ日に入れ、隔離した文書で試した。
- **Four functions — From practice (a watcher alarming against the team's own rules):** A watcher reported "incomplete" several times a day, run after run, because one of its targets was a channel that a standing rule forbade it to read. Each run was logged as a failure, and the noise competed for attention with real failures. The remedy is in the watcher's definition of its target, not in learning to ignore it. The four-function framing itself was adopted on design grounds.
- **4つの働き・実例（チーム自身の決めに逆らって鳴り続けた見張り）**：ある見張りは、対象の1つが、常設の決めで読んではならない場だったため、1日に何度も「未完了」と報告し続けた。各回が失敗として記帳され、本物の失敗と注意を奪い合った。直すのは見張りの対象の定義であり、無視に慣れることではない。4つの働きによる整理そのものは、設計上の理由で採ったものである。

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Failure collection and pre-closing review: [`failure-collection-and-review.md`](failure-collection-and-review.md)
- Decision ledger & text-only-decision tracking: [`meetings-and-closing-gate.md`](meetings-and-closing-gate.md), [`reference/decision-ledger.md`](../decision-ledger.md)
- Regression protection for checker/skill changes: [`machinery-regression.md`](machinery-regression.md)
