# Changing a gate or watcher broke an older rule ／ 運用の仕組みの変更を回帰で守る

> **Standalone how-to unit (`drdaip-ai-leadership`, item 23)** — Apply this unit on its own without adopting the rest of the method. Applies regardless of OS or agent runtime. (Core terms such as *principal*, *member*, *gate*, and *meeting* are defined in [`SKILL.md`](../../SKILL.md).)
> **独立した how_to 単位（`drdaip-ai-leadership`、項目 23）** — 他の単位や全体の仕組みを導入せず、この単位だけで適用できる。OS・実行環境を問わない（責任者・職員・ゲート・会議等の基本用語は [`SKILL.md`](../../SKILL.md) を参照）。

> **Reading guide:** To try this unit today, reading down to the end of "Minimum start (do only this today)" is enough. "Solution" and "Why it works (Evidence from practice)" are for when you apply a specific item.
> **読み方**：今日試すだけなら、読むのは「最小形（今日これだけやる）」の終わりまでで足りる。「解決（どうするか）」と「なぜ効くか（実地の裏付け）」は、個々の項目を実際に適用する時に開く。

---

## Problem you are facing ／ 直面する課題

- **Silent regressions when editing scripts or adding routes:** Changing a gate, watcher, checker, or decision script quietly breaks an older rule, or a new task route that happened to work once becomes a precedent that drifts away from standing safety principles.
- **Test pass mistaken for field effectiveness:** Countermeasures pass tests and get reported "complete," then fail to stop the very first real-world incident because live failure conditions differed from the test assumptions.

- **スクリプト変更や新経路での退行と原則逸脱**：ゲート・見張り・検査器・判定スクリプトを変えたら過去の決めが壊れる、あるいは一度動いた新しい経路が前例となって常設の原則から気付かれないままずれていく。
- **試験の通過を実地での完了と誤認**：試験に通った対策を「完了」と報告したが、最初の実地の回では想定外の発生源から障害が起きて止まらなかった。

---

## Minimum start (do only this today) ／ 最小形（今日これだけやる）

1. **One move today:** Before editing any gate, checker, watcher, or dispatch script today, write down one concrete input/expected-output test case for the rule you must not break, and mark the shipped change `unverified` until its first live run.
2. **How to check it worked:** Run that case before and after the edit to verify no regression, then clear `unverified` only after observing the first real occurrence.
3. **Skip for now:** Full standing-principle lookup tables and multi-route pre-run checkers can grow one case per decision over time.

1. **今日入れる1手**：今日ゲート・検査器・見張り・投入台本を触る前に、壊してはならない決め1つを入力と期待結果のテスト1件に書き、入れた変更は初回の実地観測まで「未検証」と記す。
2. **確かめる印**：変更前後でそのテストが通ることを確認し、実地で最初の1回が意図どおりに動いた後に初めて「未検証」を外す。
3. **今日まだ要らないもの**：常設原則の機械可読テーブル整備や新経路の事前自動照合器は、決定ごとにケースを1件ずつ足しながら育てればよい。

---

## Solution ／ 解決（どうするか）

### 23. Protect changes to the machinery with regression tests ／ 仕組みの変更は回帰で守る

**Principle.** When the operating machinery changes (a gate, a watcher, a checker, any decision script), first confirm with a regression suite, in which every decided behavior is registered as a case, that existing behavior still holds. Only then put the change in.

**In practice.**
- Every decision that changes the machinery adds at least one case, so the suite grows with the decision record.
- When an existing case's expected value changes, record in a comment which decision changed it and when.
- A failing case gets a tracking row — on its failure chain (item 12, [`stalls-and-chains.md`](stalls-and-chains.md)) or the failure list — in the same run in which it fails, with an owner. A failing case with no tracking row does not carry over to the next run; if it fails again on the next run and still has no row, that is counted as a failure of its own. To decide what to fix, compare the failing case with the decision behind it. If the implementation departs from a standing decision, fix the implementation. If the test still looks for something a later decision changed (a rule that moved, a location that changed), fix the test, and its note must name that decision; a test changed without the note is refused. Never change a test only to make it pass.
- Failures that already existed before the change are isolated by swapping in the pre-change copy and recorded separately, so they are not blamed on the new change.
- After a change lands, it stays "unverified" until its first real-world occurrence has been observed to behave as intended. A passing suite does not prove the change works in the field. Such a change can still pass the meeting's closing gate as `applied` (item 8, [`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)); it stays open on the decision ledger (or your change-tracking record if you do not keep a decision ledger) until the observation is recorded.
- Treat a new kind of task or a new route as a change to the machinery. Before its first run, check it against the standing principles, kept as a table a checker can read (which routes are allowed for which domains, which operations stay with the principal, which members may act on which objects), and do not start it if the check fails. A route that has worked once tends to become a precedent and drift from the principles unnoticed; the check runs on the route itself, not on its past success.
- **Enforce rules outside the prompt, and replay a rule change on recorded runs before rolling it out.** A rule the team relies on is enforced by the checker, gate, or permission that acts outside a member's instructions (item 1, [`role-and-boundary.md`](role-and-boundary.md): a boundary that exists only inside a prompt is not a boundary). Each such rule carries an owner, a version, and a review: a change to it is a reviewed change, and the previous version is kept. Before a changed rule goes live, replay it against recorded traces of past runs (the inputs and actions as they actually happened) and compare what it would have allowed or refused with what actually happened. A refusal of work that was in fact correct, or an allowance of an action that was in fact a failure, is a finding to settle before rollout. The replay is added to the regression suite; it does not replace the first-real-occurrence check above.
- When defining a warning condition, test at definition time that it stays silent in the normal state, using real examples of normal operation (a negative test), as well as that it fires on the case it is meant for. A warning whose premise is not checked against the normal state ends up lit all the time, and people learn to ignore it. Register the negative case in the regression suite together with the positive one. This is the same test asked of stall watchers in [`stalls-and-chains.md`](stalls-and-chains.md), applied to every warning condition.

**原則**：運用の仕組み（ゲート・見張り・検査器などの判定スクリプト）を変える時は、決定済みの振る舞いをケースとして登録した回帰の網で、従来の動作が壊れていないことを確かめてから入れる。

**運用**：
- 仕組みを変える決定には、少なくとも1件のケースを足す。網は決定の記録と一緒に育つ。
- 既存のケースの期待値を変える時は、どの決定でいつ変えたかを注記に残す。
- 落ちたケースには、落ちたその回のうちに、担い手つきの追跡の行を立てる（その失敗の鎖〔12、[`stalls-and-chains.md`](stalls-and-chains.md)〕か、失敗の一覧）。追跡の行の無い落ちを、次の回へ持ち越さない。次の回にも落ち、なお行が無ければ、それ自体を1件の失敗として数える。何を直すかは、落ちたケースを、その裏の決定と照らして決める。実装が常設の決定から外れていれば、実装を直す。試験が、後の決定で変わったもの（移った決め、変わった所在）をまだ見ていれば、試験を直す。その時、試験の注記にはその決定を必ず書く。注記の無い試験の書き換えは拒否する。通すためだけに試験を書き換えない。
- 変更の前から存在した失敗は、変更前の控えとの差し替えで切り分け、別に記録する。新しい変更のせいにしない。
- 入れた後、最初の実地の回で意図どおりに動いたことを観測するまでは「未検証」と書く。網の通過は実地で効くことの証明ではない。その変更は適用済み（`applied`）として会議の閉会ゲートを通れるが（8、[`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)）、観測を記録するまで決定台帳（決定台帳を持たない環境では変更の追跡記録）で未完了のまま追う。
- 新しいタスクの形や新しい経路は、仕組みの変更として扱う。初回の実行の前に、検査器が読める表にした常設の原則（どの領域にどの経路を許すか、どの操作を責任者に残すか、どの職員がどの対象に触れてよいか）と照合し、通らなければ起動しない。一度うまくいった経路は前例となり、原則から気付かれないままずれていきやすい。照合は経路そのものに当て、過去の成功には当てない。
- **規則はプロンプトの外で効かせ、規則の変更は記録済みの実行で再生してから展開する**：チームが頼る規則は、職員の指示文の外で働く検査器・ゲート・権限で効かせる（1、[`role-and-boundary.md`](role-and-boundary.md)。プロンプトの中にしか無い境界は、境界ではない）。そうした規則には、それぞれ担い手・版・検討を持たせる。規則の変更は検討を経た変更とし、前の版を残す。変えた規則を効かせる前に、過去の実行の記録（実際に起きた入力と動作）に対して再生し、その規則が何を許し何を拒んだかを、実際に起きたことと比べる。実際には正しかった仕事を拒む、または実際には失敗だった動作を許す結果が出たら、展開の前に処分する指摘とする。再生は回帰の網へ加えるものであり、上の「最初の実地の回」の確認の代わりにはしない。
- 警告の条件を定める時は、狙った場面で鳴ることに加えて、平常の状態では鳴らないことを、平常の実例で、定める段階で確かめる（負のテスト）。前提を平常の状態に当てていない警告は、常に点いたままになり、やがて無視される。負のケースは、正のケースと一緒に回帰の網へ登録する。これは、[`stalls-and-chains.md`](stalls-and-chains.md) で停滞の見張りに求めている試験を、全ての警告条件に広げたものである。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Item 23 — From practice (four tested countermeasures missed the real afternoon episode):** Four countermeasures against host congestion were implemented, tested, and reported complete one morning. The first real episode that afternoon was not stopped. All four held back new work, but the load came from work already running and from memory growth in a long-lived process. Such changes are now recorded as "unverified" until their first real occurrence behaves as intended.
- **Item 23 — Evidence status (rules outside the prompt, per-rule owner, replay before rollout):** *No standalone incident is cited. Added on design grounds.* As background, a trade-press article reports an analyst firm's proposal that rules written in prompts cannot fully govern agents, that enforcement belongs to the platform outside the agent, and that each rule should have an owner, versioned and reviewed changes, and testing against recorded execution traces before deployment (["そのルール、AIエージェントは回避できる　プロンプト頼みの統制の限界をIDCが指摘"](https://www.itmedia.co.jp/enterprise/articles/2612/18/news036.html), ITmedia Enterprise, 2026, relaying an IDC blog post by Matthew Flug, 2026). *The analyst firm's original was not read, and the incident figure the article quotes is not used; the article is background only and not a basis for the rule.*
- **Item 23 — From practice (failing cases with nothing tracking them):** Several regression cases failed, and some of them failed again the next day, but no tracking row had been opened for them, so the recurrences had nowhere to be counted. A tracking row is now opened in the run in which a case fails, and whether to fix the implementation or the test is decided against the decision behind the case. *The cause had not been confirmed at the time of recording.*

- **項目23・実例（試験通過後に「完了」とした対策4件が午後の実地で効かなかった例）**：基盤の逼迫への対策4件を、ある朝に実装・試験し、完了と報告した。その日の午後、最初の実地の回は止まらなかった。4件とも新しい仕事を止める対策だったが、負荷は既に走っている仕事と、常駐プロセスのメモリの膨張から来ていた。以後、このような変更は、最初の実地の回で意図どおりに動くまで「未検証」と記録する。
- **項目23・根拠の状態（プロンプトの外での強制、規則ごとの担い手、展開前の再生）**：*引用できる単独の実例は無い。設計上の理由で足した。* 背景として、プロンプトに書いた規則ではエージェントを統制しきれず、強制はエージェントの外の基盤が担うべきであり、規則ごとの責任者、版を管理し検討を経た変更、記録済みの実行跡に対する展開前の試験を置くべきだ、という調査会社の提案を伝える報道記事がある（[「そのルール、AIエージェントは回避できる　プロンプト頼みの統制の限界をIDCが指摘」](https://www.itmedia.co.jp/enterprise/articles/2612/18/news036.html)、ITmedia エンタープライズ、2026年。IDC のブログ〔Matthew Flug、2026年〕を伝えるもの）。*調査会社の原文には当たれておらず、記事が引く事故の割合の数値は使わない。背景に留め、決めの根拠にはしない。*
- **項目23・実例（落ちたケースを追うものが無かった例）**：回帰のケースが数件落ち、そのうち一部は翌日も落ちた。しかし追跡の行が開かれていなかったため、再発を数える場所が無かった。以後、ケースが落ちたその回のうちに追跡の行を開き、実装を直すか試験を直すかを、そのケースの裏の決定と照らして決める。*記録時点では原因は確定していない。*

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Tracking `applied` vs `verified` in the decision ledger: [`reference/decision-ledger.md`](../decision-ledger.md)
- Gate regression requirement (G10): [`reference/gate-minimum.md`](../gate-minimum.md)
