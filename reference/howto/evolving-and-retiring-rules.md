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
- この循環は、失敗1件ごとに決めを足し、研ぐ。下の手法全体の定期の見直しは、参照されなくなった決めを退役させる。両方を回す。

### Reviewing the method itself ／ 手法自体の見直し

**Principle & in practice.** Apply the closing review (item 7, [`failure-collection-and-review.md`](failure-collection-and-review.md)) to the method as a whole every so often:
- Ask whether each rule is still wired into a checker or a procedure, whether the principal is still correcting the same things, and whether any watcher or ledger has gone unread.
- Rules that are no longer consulted should be either re-wired or retired. Retire them with a recorded reason; do not let them linger as text nobody acts on.
- Run this review alongside the loop that grows the method above; one prunes, the other adds.
- Adding a rule has a cost: every rule is read, checked, and obeyed on every run. A new rule names the failure it answers and why the existing rules do not already cover it.

**原則と運用**：時々、本手法の全体に閉会前の検討（7、[`failure-collection-and-review.md`](failure-collection-and-review.md)）を当てる。
- 各決めがまだ検査器や手順に接続されているか、責任者が同じ訂正を繰り返していないか、読まれなくなった見張りや台帳が無いかを問う。
- 参照されなくなった決めは、接続し直すか、理由を記録して退役させる。誰も従わない文として残さない。
- この見直しは、上の手法を育てる循環と並べて回す。一方は刈り込み、他方は足す。
- 決めを足すことには費用がある。どの決めも毎回読まれ、当てられ、守られる。新しい決めには、それが答える失敗と、既存の決めで覆えない理由を書く。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Evidence status:** *No single standalone `From practice` incident is attached to this meta-unit.* Rather, this published skill itself — whose operational items carry anonymized accounts where documented failures exist — is a direct product of running the growth loop alongside periodic pruning.

- **裏付けの扱い**：*本単位には引用できる単独の実例記録は無い。* 本公開スキルそのもの（運用項目の多くに実際の失敗を起源とする匿名化実例を備える構造）が、この循環と定期の刈り込みを回し続けた直接の産物である。

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Failure collection and pre-closing review: [`failure-collection-and-review.md`](failure-collection-and-review.md)
- Decision ledger & text-only-decision tracking: [`meetings-and-closing-gate.md`](meetings-and-closing-gate.md), [`reference/decision-ledger.md`](../decision-ledger.md)
- Regression protection for checker/skill changes: [`machinery-regression.md`](machinery-regression.md)
