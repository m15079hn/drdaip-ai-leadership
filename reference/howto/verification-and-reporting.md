# An agent said "done", but the result is wrong or missing ／ 独立検証・一次資料照合・範囲つき報告

> **Standalone how-to unit (`drdaip-ai-leadership`, items 2, 21, 22)** — Apply this unit on its own without adopting the rest of the method. Applies regardless of OS or agent runtime. (Terms: *principal* = human owner, *member* = AI staff, *front desk* = human-facing verifier; full glossary in [`SKILL.md`](../../SKILL.md).)
> **独立した how_to 単位（`drdaip-ai-leadership`、項目 2・21・22）** — 他の単位や全体の仕組みを導入せず、この単位だけで適用できる。OS・実行環境を問わない（用語：責任者＝人間、職員＝AI、窓口＝責任者応対・検証役。全用語は [`SKILL.md`](../../SKILL.md) を参照）。

> **Reading guide:** To try this unit today, reading down to the end of "Minimum start (do only this today)" is enough. "Solution" and "Why it works (Evidence from practice)" are for when you apply a specific item.
> **読み方**：今日試すだけなら、読むのは「最小形（今日これだけやる）」の終わりまでで足りる。「解決（どうするか）」と「なぜ効くか（実地の裏付け）」は、個々の項目を実際に適用する時に開く。

---

## Problem you are facing ／ 直面する課題

- **Self-passed errors & shared blind spots:** The agent that wrote a draft also declares it correct, or a second session of the same model family misses the same error; unplanned substitute drafting creates cascading rework.
- **Unverified "done":** A report passes upward on self-report, file existence, or tool "success" without anyone inspecting the actual artifact — leaving the human principal to discover failures first.
- **False negatives, timezone errors, and stale evidence:** Agents declare "done," "none," or "not found" from stale memory, misread UTC output as local time, conflate group counts with individual counts, or claim absence without stating what range they actually checked.
- **Unreadable, buried reports:** Reports dump raw tool traces or repeat intermediate retries without leading with the matter, what changed, and who acts next — wasting the principal's attention so key outcomes go unread.

- **自己合格と同系統モデルの盲点**：文章や判断を作ったAIが自分で合格にする、同じモデル系統の2体目が同じ箇所を見落とす、予定に無い代行起案がさらなる手直しを生む。
- **実物を見ない「完了」**：自己申告・ファイル存在・道具の「成功」表示だけで上へ通し、結局は人間の責任者が最初に失敗を見つけることになる。
- **範囲の無い否定結論・時刻誤報・古い証拠**：過去の成功や記憶で「済み」「無い」と断定し、UTC出力を現地時刻と誤読したり、群の数と個別の件数を混同したり、当たった範囲を書かずに「無い」と言い切る。
- **要点が埋もれて読まれない報告**：生ログや途中の再試行を並べたまま、何の件か・何が変わったか・次に誰が動くかを先頭に置かず、責任者の注意を奪って結論が読まれない。

---

## Minimum start (do only this today) ／ 最小形（今日これだけやる）

1. **One move today:** Add one standing rule before any "done" or "none" report: inspect the primary artifact itself right before declaring, cite the fresh output and checked scope, and open with three lines (matter, what changed, who acts next).
2. **How to check it worked:** On the next completed task, verify that the report states which primary source was checked (with time and scope) and that no incomplete output passes on memory or exit code alone.
3. **Skip for now:** Cross-family two-pass loops, blind-check harnesses, and mistake-ledger tracking can be added once this single check is routine.

1. **今日入れる1手**：「済み」「無い」と書く直前に一次資料の実物を確認し、新しい証拠と確かめた範囲を添え、冒頭3点（何の件・何が変わったか・次に誰が動くか）から報告する1規則だけを入れる。
2. **確かめる印**：次の完了報告1件で、記憶や終了コードだけによる完了宣言が無くなり、実物の出典と確認範囲が明記されていることを確かめる。
3. **今日まだ要らないもの**：別モデル系統による2周ゼロ検証、盲検の運用、指摘ミス台帳の整備は、この1規則が定着してからでよい。

---

## Solution ／ 解決（どうするか）

### 2. The drafter does not pass its own work ／ 起案者は検証しない

**Principle.** Whoever produced a text or a judgment does not mark it as passed. A different member verifies it against the primary material before it goes up. Self-reports are never passed through as-is.

**In practice.**
- Verification means reading the source itself (the thread, the file, the record), not the drafter's summary. Where the summary and the source disagree, the source wins, and the disagreement is reported.
- Assume that members do not check one another's factual claims unless something makes them. Make verification a required step of the procedure, not an act of goodwill: where nothing forces a check, a group inherits the reliability of its weakest member. Do not judge a multi-member run by its completion count alone; a count of finished tasks hides failures of coordination, of verification, and of action. Report outcomes by failure type (the grouping in [`failure-collection-and-review.md`](failure-collection-and-review.md)) alongside the completion count.
- Decide in advance what happens when the drafter is unavailable. Nobody substitutes silently, and nobody substitutes without a plan: in practice, unplanned substitute drafting has cost more in corrections than it saved. Name the fallback drafter in advance, and verify its output more strictly than the usual drafter's.
- **When the drafter cannot return before a deadline, the named fallback drafts.** For work with a deadline, delivering the output takes precedence over waiting for the usual drafter. Restoring the drafter is still tried first. When it cannot return before the deadline (its allowance is exhausted, it returns nothing, or the connection to it fails), the fallback named in advance drafts in the form and manner of the usual drafter's past outputs on the same kind of work, and the result goes through the usual verification under the stricter standard above. When the usual drafter returns, it checks the fallback's draft against its own reading and reports the differences; a difference that matters is corrected and recorded on the failure list (item 9, [`failure-collection-and-review.md`](failure-collection-and-review.md)). Two kinds of work are not drafted by a fallback and wait for the usual drafter: work with no deadline, and work that depends on the usual drafter's own memory or context (for example, absorbing knowledge into its resident text).
- Run verification as a loop. Apply every checklist item and every entry in the mistake ledger (a running list of errors the principal has pointed out). If anything is corrected, restart the count. Deliver only after two consecutive full passes with zero findings. An example entry: [`reference/mistake-ledger.md`](../mistake-ledger.md).
- Scale the loop to where the work is going. Anything that leaves the organization (sent, filed, published) gets the full loop. An internal draft that will be checked again downstream may stop after one clean pass.
- Set how thick a check is by how much is at stake at that stage, not by how sure the producer says it is. A stage whose error would be hard to undo, would leave the organization, or would feed many later stages gets the full loop and an independent reviewer, even when the producer reports high confidence. A stage whose error is cheap to find and undo may take the lighter check. A producer's stated confidence is not evidence, and it never lightens a check.
- Give the loop a stop, set before the first pass.
  - **What counts as a finding.** A finding is a breach of a checklist item or a mistake-ledger entry, or an error against the primary material; any other remark is recorded as a candidate for the ledger and does not restart the count.
  - **Pass cap.** Fix a cap on the total number of passes in advance (a policy value recorded with the loop, large enough for the required clean passes plus room for corrections — for example six — not chosen mid-run); the cap also applies to the one-clean-pass stop for internal drafts above.
  - **Not converging.** Stop early as not converging when nonzero findings fail to fall for two consecutive passes in a row (two passes in a row each produce at least as many nonzero findings as the pass before), or when a correction undoes an earlier one (the same place corrected back and forth).
  - **After stopping.** When the cap is reached or the loop stops as not converging, the work is not delivered and the bar is not lowered. Hand the work, with the record of every pass, to a different verifier (another model family where available, otherwise a fresh session); where the findings keep landing on the draft itself, change the drafter as well. The new pair starts a fresh count under the same cap.
  - **If the new pair also fails.** If that round also fails to converge, raise it to the owner of the work's chain (item 12, [`stalls-and-chains.md`](stalls-and-chains.md); or, where chains are not used, the owner of the task) with the open findings; within the delegated envelope, the owner decides whether to narrow the scope, split the work, or wait for missing material. Raise to the principal only a decision reserved to the principal (item 4, [`role-and-boundary.md`](role-and-boundary.md)), never the verification itself (item 21).
  - **Record.** Each loop that fails to converge goes on the failure list (item 9, [`failure-collection-and-review.md`](failure-collection-and-review.md)), and the finding types that kept recurring are added to the mistake ledger with why the drafting missed them.
- **Judging convergence in a multi-reviewer loop.** For work judged in rounds by several independent reviewers (external-facing papers, public documents), the loop above still runs on checklist and mistake-ledger findings. This bullet adds how the reviewers' verdicts are judged. Fix the pass line before the first round and state it in severity terms, for example: at least two independent reviewers, in two consecutive rounds, each report no major finding and judge the work ready. Give every finding a stable identifier carried across rounds, and classify each finding in a new round as one of three kinds: (1) new, not raised before; (2) raised again, raised before and already addressed, with the record of how; (3) reviewer error, contradicted by the primary source. The drafter does not classify its own findings away. A member other than the drafter makes the classification against the primary source and records it, and convergence is confirmed by the next round's independent reviewers, not declared by the drafter. Only new findings, and findings raised again where the earlier answer was in fact inadequate, drive edits. Convergence is judged by the count of valid major findings, not by the raw count. Answer a finding raised again by putting the earlier disposition and its evidence into the next round's brief, and a reviewer error by attaching the primary source without editing the work. Each round's brief also names the patterns seen so far (settled points raised again, sources misread), so that the next round does not repeat them. Neither kind counts toward "not converging" under the bullet above. In such a loop, the pass cap in the bullet above is not an end condition for the work. Where the principal has asked for the loop to continue until the line is met, the cap is a self-set valve (item 28, [`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)): reaching it triggers the hand-over to a different verifier described above, and the loop does not pause at round boundaries to ask for approval. Do not add an end condition the principal did not set. When work halts at such a valve, report it as "stopped at a self-set valve", not as closed.
- Count independent opinions per underlying model family, not per agent. Two agents running on the same engine give one opinion, except on facts specific to their own environment, such as which tools they can see. Where only one model family is available, keep the drafter and the verifier in separate sessions and have the verifier work from primary material; that still catches procedural errors and omissions, though not blind spots the model itself shares. A second instance of the same model, used as a checker, tends to fail on the same cases as the first and buys little independent evidence; where another model family is available, give it the verification. Reliability figures multiplied together ("each check catches most errors, so two in a row catch nearly all") assume that the checks fail independently. Two copies of the same model do not: they tend to fail together on the same items. So do not staff a check, or a pair of watchers, only with copies of the model that did the work.
- When two members check or select from the same material, have each finish its own pass before reading the other's, then compare. Disagreements and items only one side caught are material for the comparison, not noise to discard. Frequent mutual reading tends to align blind spots, because reading another member's work before finishing your own anchors on its framing and compounds the correlated-failure risk in the bullet above: the more often same-model agents read each other's work, the more they can come to agree on wrong answers as well as on right ones. (An outside report described this; its source has not been identified. See the evidence status below.)
- Keep blind checks blind. When a check depends on the checker not knowing the expected answer (a quiz, an equivalence test, a held-out evaluation), never put the answer key anywhere the checker can read: not in the design document, not in the previous round's answers, not in returned output. Run the check as a fresh, independent run whose material is limited to the questions, the primary sources, and the standing rules. Have the checker begin its output by listing every file it read. If that list shows the key or earlier answers, or the key is found to have been readable, void the round and run it again; do not keep the result with a discount.
- Keep the role that checks apart from any role that gains when the check passes. Where the checker loses something by failing work (its own next task, a relationship, a schedule), failures become rarer, and the drop looks like better quality. Before reading a falling failure rate as improvement, look at what the checker stands to gain or lose. (This pattern has been reported from outside studies of inspection outcomes; the source has not been identified. See the evidence status below.)
- Have review done by a model family other than the author's. Where only one family is available, review in a fresh session separate from the author's. Some changes are always reviewed, however small the diff: persistence, ownership and concurrency, security, finalization (anything hard to undo once committed), and writes to live systems.

- **Outward work that rests on reading outside rules gets an independent check by default.** When work leaves the organization and its correctness depends on rules the organization does not write (laws, regulations, a public body's published guidance, a counterpart's published terms), the check by a different model family is a fixed step of the procedure. It is not something run only when the principal asks for it.
  - Fix the viewpoints in advance and give them to the checker every time, for example: which rule the work relies on and whether its current text was read; whether the reading matches the text rather than a summary of it; whether the work claims more than the rule supports; whether anything the rule requires is missing.
  - Give the checker only what it needs to judge the reading: the rule, the question in generalized form, and the draft with personal details and the specifics of individual cases removed. Those stay inside, on the same line as for outside researchers ([`failure-collection-and-review.md`](failure-collection-and-review.md)).
  - The check covers how the rules were read. It does not replace the judgment of whoever is responsible for the content in that field.

- **Record a check that did not run as "not run", never as a fail or a pass.** Every check in a verification record carries one of three results: passed, failed, or not run, with the reason it did not run (a stop flag, a missing prerequisite, a stale input, a skipped step). A check that did not run does not count toward completion: a claim of completion that rests on it is not made. It is not counted as a failure of the work under check either, and failure statistics do not tally it as one; a check that keeps coming back "not run" is reported separately, as an issue on the checker or prerequisite side. Mixing the two misdirects the fix, toward the work when the problem was the checker, or the other way round. A check left "not run" carries an owner and the condition for running it.

**原則**：文章や判断を作った職員は、それを自分で合格にしない。別の職員が一次資料と照合してから上へ出す。自己申告をそのまま通さない。

**運用**：
- 検証とは、起案者の要約ではなく原本（スレッド・ファイル・記録）を読むことである。要約と原本が食い違えば原本に従い、食い違いを報告する。
- 職員は、強いられない限り、互いの事実の主張を自分からは検証しない、という前提に立つ。検証は善意ではなく、手順の必須の段にする。検証を強いるものが無い所では、群れは最も弱い職員の信頼性を受け継ぐ。複数の職員による実行を、完了の件数だけで判定しない。済んだ仕事の件数は、調整・検証・行動の失敗を隠す。成果は、完了の件数とあわせて、失敗の種類ごと（[`failure-collection-and-review.md`](failure-collection-and-review.md) の分類）に報告する。
- 起案者が使えない時の扱いを先に決める。誰も黙って代わりに起案せず、段取りの無いまま代わりもしない。予定に無い代行起案は、実際には省いた手間より多くの直しを生んだ。代わりの起案者は前もって名指しし、その成果は通常の起案者のものより厳しく検証する。
- **起案者が締めまでに戻れない時は、名指しした代わりが起案する**：締めのある仕事では、成果を出すことを、通常の起案者を待つことより優先する。起案者の復旧は、それでも先に試す。締めまでに戻れない時（使用枠が尽きた、何も返さない、接続が切れた）は、前もって名指しした代わりの起案者が、同じ種類の仕事についての通常の起案者の過去の成果物の形式と作法に倣って起案し、その成果を上の厳しい基準で通常どおり検証する。通常の起案者が戻ったら、代わりの起案を自分の読みと照らし、差分を報告する。意味のある差分は直し、失敗の一覧に記録する（9、[`failure-collection-and-review.md`](failure-collection-and-review.md)）。次の2種類の仕事は代わりが起案せず、通常の起案者を待つ。締めの無い仕事と、通常の起案者自身の記憶や文脈に依る仕事（例：常駐の知識への取り込み）である。
- 検証は周回で行う。チェックリストの全項目と、指摘ミス台帳（責任者に指摘された誤りの累積一覧）の全項目を当てる。直しが入れば数え直し、2周続けて指摘ゼロになるまで納品しない。記入例は [`reference/mistake-ledger.md`](../mistake-ledger.md)。
- 周回は、成果がどこへ出るかで段階を付ける。外へ出る成果物（送信・提出・公開）は全周回で行う。後段で改めて検証される内部の下書きは、指摘ゼロの1周で止めてよい。
- 検査の厚みは、作った側が述べる確信の強さではなく、その段で懸かっているものの大きさで決める。誤りが戻しにくい段、組織の外へ出る段、後の多くの段の材料になる段は、作った側が高い確信を述べていても、全周回と独立した検討役に掛ける。誤りを見つけて戻すのが安い段は、軽い検査でよい。作った側の述べる確信は証拠ではなく、検査を軽くする理由にならない。
- 周回には、1周目の前に止めを置く。
  - **指摘の範囲**：指摘とは、チェックリストの項目か指摘ミス台帳の項目への違反、または一次資料に照らした誤りである。それ以外の意見は台帳の候補として記録し、数え直しの理由にしない。
  - **周回の上限**：周回の総数の上限を前もって決める（必要な指摘ゼロ周回と直しの余地を含め、周回とともに記録する方針の値。例えば6周とし、走りながら決めない）。上の「内部の下書きは指摘ゼロの1周で止めてよい」にも同じ上限を当てる。
  - **収束しない時**：0でない指摘の件数が、直前の周より減らない周が2周続けて出た時、または直しが前の直しを打ち消す時（同じ箇所の行き来）は、収束しないものとして早めに止める。
  - **止めた後**：上限に達した時、または収束しないとして止めた時は、納品せず、合格の線も下げない。全周回の記録を付けて別の検証者へ渡す（使えるなら別のモデル系統、無ければ新しいセッション）。指摘が起案そのものに集まり続ける時は、起案者も替える。新しい組は、同じ上限の下で数え直しから始める。
  - **それでも収束しない時**：その回も収束しなければ、仕事のチェーンの持ち主（12、[`stalls-and-chains.md`](stalls-and-chains.md)。チェーンを使わない場合はその仕事の持ち主）へ、残った指摘を付けて上げる。持ち主は委ねた範囲の内側で、範囲を絞るか、仕事を分けるか、欠けた材料を待つかを決める。責任者へ上げるのは、責任者に留保された判断だけであり（4、[`role-and-boundary.md`](role-and-boundary.md)）、検証そのものは上げない（21）。
  - **記録**：収束しなかった周回は失敗の一覧（9、[`failure-collection-and-review.md`](failure-collection-and-review.md)）に載せる。繰り返し出た指摘の型は、起案がなぜ見落としたかを添えて指摘ミス台帳へ足す。
- **査読者を複数並べた反復の収束判定**：独立の査読者を複数並べて周回で判定させる仕事（外へ出す論文、公開の文書）でも、チェックリストと指摘ミス台帳の指摘には、上の周回をそのまま当てる。この箇条は、査読者の判定をどう読むかを足す。1周目の前に、合格の線を重さの言葉で決める。例えば、独立の査読者2つ以上が2周続けて、それぞれ重大な指摘ゼロで出せると判定すること、などである。指摘には、周回をまたいで変わらない識別子を一つずつ付け、新しい周の指摘を次の3つのどれかに分ける。(1) 新規：前に出ていない。(2) 蒸し返し：前に出て既に対処し、対処の記録がある。(3) 査読者の誤り：一次資料に反する。起案者は、自分への指摘を仕分けで外さない。仕分けは起案者以外の職員が一次資料に当てて行い、記録する。収束は、次の周の独立の査読者が確かめるものであり、起案者が宣言するものではない。直しを動かすのは、新規と、前の対処が実際に足りなかった蒸し返しだけである。収束は、指摘の素の件数ではなく、有効な重大指摘の件数で判定する。蒸し返しには、前の処分とその根拠を次の周の依頼文に入れて答える。査読者の誤りには、仕事を直さず、一次資料を添えて答える。各周の依頼文には、それまでに見えた傾向（決着済みの点の蒸し返し、資料の読み違い）も書き、次の周で繰り返させない。どちらも、上の箇条の「収束しない」には数えない。この反復では、上の箇条の周回の上限は、仕事の終了条件ではない。責任者が線に届くまで続けるよう求めている時、その上限は自ら置いた弁である（28、[`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)）。上限に当たれば、上に述べた別の検証者への交代が起こる。周の区切りで承認を求めて止まることはしない。責任者の置いていない終了条件を足さない。仕事がこうした弁で止まった時は、閉じたとは報告せず、「自ら置いた弁で止まった」と報告する。
- 独立した意見は、職員の数ではなくモデルの系統の数で数える。同じエンジンで動く2つの職員の意見は1つと数える。例外は、見えている道具の一覧のような、それぞれの環境に固有の事実だけである。1つの系統しか使えない環境でも、起案者と検証者を別のセッションに分け、検証者が一次資料から照合すれば、手順上の誤りと見落としは拾える。ただし、モデル自体が共有する盲点は拾えない。同じモデルの2体目を検査役に使っても、1体目と同じ所で失敗しやすく、独立した証拠をほとんど足さない。別の系統を使えるなら、検証はそちらに担わせる。部品の信頼度を掛け合わせる見積もり（「どの検査も誤りの大半を拾うから、2つ続ければほぼ全部拾う」）は、検査どうしの失敗が独立であることを前提にしている。同じモデルの2体はそうではなく、同じ件で一緒に失敗しやすい。したがって、検査の役や見張りの対を、作業をしたモデルの複製だけで組まない。
- 2つの職員が同じ材料を点検・選別する時は、それぞれが自分の周回を終えてから相手の結果を読み、突き合わせる。食い違いと、片方だけが拾った件は、捨てる雑音ではなく突き合わせの材料である。頻繁な相互参照は、自分の周回を終える前に相手の作業を読むことで相手の見立てに引きずられ、上の箇条の「同じモデルは同じ件で一緒に失敗しやすい」傾向に重なるため、盲点を揃えやすい。同じモデルの職員どうしが互いの作業を読む頻度を上げるほど、正答での一致と同時に誤答での一致も増えうる（外部の報告にこの記述があるが、出典は特定できていない。下の根拠の状態を参照）。
- 盲検の点検は盲検のまま保つ。点検する側が期待する答えを知らないことが前提の点検（クイズ、働きの等価性の試験、取り分けた評価）では、答えの鍵を点検する側が読める場所に置かない。設計の文書にも、前回の回答にも、戻りの出力にも置かない。点検は、材料を問いと一次資料と常設の決めだけに限った、新しい独立の実行で行う。点検する側には、出力の冒頭で、読んだファイルの一覧を自己申告させる。一覧に鍵や以前の回答が入っていた時、または鍵が読める状態だったと分かった時は、その回を無効にして回し直す。割り引いて結果を残すことはしない。
- 検査する役は、検査の合格で得をする役から分ける。不合格を出すと検査役が何かを失う構造（自分の次の仕事、相手との関係、予定）では、不合格が出にくくなり、その減少が品質の改善に見える。不合格率の低下を改善と読む前に、検査役が何を得て何を失うかを見る（検査の結果について外部でこの型が報告されているが、出典は特定できていない。下の根拠の状態を参照）。
- 検討は、作者と別の系統のモデルが行う。同じ系統しか無い時は、作者とは別の、新しいセッションで検討する。永続化、所有と同時実行、セキュリティ、確定（確定すると戻しにくいもの）、稼働中の系への書き込みは、差分の大きさにかかわらず必ず検討する。

- **外の規則の読みに依る対外の成果物は、独立の検証を既定にする**：組織の外へ出る仕事で、その正しさが組織の書いていない規則（法令、規制、公的機関が公表した指針、相手方が公表した規約）の読みに依る時は、別の系統のモデルによる検証を、手順の固定の工程にする。責任者に言われた時だけ回すものにしない。
  - 観点は前もって固定し、毎回検証者に渡す。例：どの規則に依っているか、その現行の本文を読んだか。読みが要約ではなく本文に合っているか。規則が支える以上のことを言っていないか。規則が求めるものが欠けていないか。
  - 検証者に渡すのは、読みを判定するのに要る分だけとする。規則、一般化した問いの形、個人の詳細と個別の事情を除いた案である。除いたものは内に留める。外部の調査役に渡す時と同じ線である（[`failure-collection-and-review.md`](failure-collection-and-review.md)）。
  - この検証が見るのは、規則の読み方である。その分野で中身に責任を持つ者の判断の代わりにはならない。

- **走らなかった検査は「未実行」と記録し、不合格にも合格にも数えない**：検証の記録の検査は、合格・不合格・未実行のどれかで結果を持たせ、未実行には走らなかった理由（停止フラグ、前提の欠け、入力の鮮度切れ、段の飛ばし）を添える。未実行の検査は完了の根拠にしない。それに依る完了の主張はしない。対象の仕事の不合格（失敗）としては数えず、失敗の統計にもそのようには計上しない。未実行が繰り返し返る検査は、検査側・前提側の課題として別に報告する。混ぜると、検査器の側の問題を仕事の側の問題として直したり、その逆をしたりと、直す先を誤らせるからである。未実行のまま残す検査には、担い手と走らせる条件を付ける。

### 21. Check results against primary material before reporting ／ 成果は一次資料と照合してから報告する

**Principle.** Before a result from another member or an automated process is reported, check its actual contents against primary material, not merely that it exists or has a plausible size (item 11, [`self-contained-delegation.md`](self-contained-delegation.md)). Nobody's result goes up on self-report alone.

**In practice.**
- Catch stalls and failures yourself first and fix them where you have the authority and the means (for example, refreshing a renewable token or retrying a transient failure), then report the recovered state. Where recovery needs the principal (such as interactive re-authentication, item 4, [`role-and-boundary.md`](role-and-boundary.md)), raise it at once with what you have already isolated.
- Do not hand verification or debugging back to the principal. Deliver only finished work that has been fully checked against the real thing.
- When a check finds a mistake, also ask why the checker missed it. Add the missed type to the mistake ledger or, better, to a machine check.
- Confirm identity from the thing itself. Which device, account, or session you are acting on, and whether an output has landed, are confirmed from a live response or from the output itself, not from an application's label, a remembered screen, or a status document. When a display and a measurement disagree, the measurement wins, and the display is recorded as a source of error.
- When work was split among members, verify the combined result as a step of its own, against the constraints of the whole request. Each part passing its own check does not show that the combination keeps a constraint that spans the parts, such as one that allows only one of two changes. Put one role at the merge point whose only job is to reread the cross-cutting rules against the combined result. Do not assume that splitting pays: an improvement to the handoff interface found on one set of tasks may not carry over to another, and a single member reading all of the original material can do as well as a split team on both quality and cost (outside reports, source not identified; see the evidence status below). Compare against that single-reader baseline before committing to a split.
- When judging whether a change improved coordination, separate the effect of having more members from the effect of letting them communicate, and measure cost per finished outcome, not per member or per message. Adding a channel is not the same as improving coordination: an asynchronous shared board that every member reads and writes can do as well as having everyone message everyone. Before adding a channel or a meeting, compare against the shared-board form.
- Do not pass a check because names or appearances match. Whether a file, attachment, or record is the intended one is decided by its content, for example by comparing a content hash with that of the source of record. A matching file name is not evidence of identity, and a check that accepts a name match fails the item.
- When a measurement and the read-back of the same object disagree, do not go on to "fix" the object. Stop and report the disagreement. A wrong measurement turns a fix into damage. Let a correction through only when measurements taken by more than one route agree.

**原則**：他の職員や自動処理の成果は、報告の前に一次資料と中身まで照合する。実在や大きさだけで済ませない（11、[`self-contained-delegation.md`](self-contained-delegation.md)）。誰の成果も、自己申告のまま上へ出さない。

**運用**：
- 停滞と失敗は先に自分で拾い、権限と手段のある範囲で直してから、復旧後の状態を報告する（自動で更新できる認証の取り直し、一時的な失敗の再試行など）。対話での再認証のように責任者にしかできない復旧（4、[`role-and-boundary.md`](role-and-boundary.md)）は、切り分けた結果を添えて直ちに上げる。
- 検証やデバッグを責任者へ戻さない。実物で全件確かめた完成品だけを渡す。
- 照合で誤りが見つかったら、検査がなぜ見落としたかも問う。見落とした型を指摘ミス台帳へ、できれば機械の検査へ足す。
- 同一性は実物で確かめる。どの端末・アカウント・セッションに対して操作しているか、成果が着地したかは、実際の応答か成果そのもので確かめる。アプリの表示名、記憶にある画面、状態の文書では確かめない。表示と実測が食い違えば実測に従い、その表示を誤りの源として記録する。
- 仕事を複数の職員に分けた時は、結合した結果を、依頼全体の制約に照らして独立の工程として検証する。部分がそれぞれの検査に通っても、部分をまたぐ制約（例：2つの変更のうち一方だけを許すもの）を結合結果が守っている証拠にはならない。合流点に、横断する決めを結合結果に照らして読み直すことだけを担う役を1つ置く。分割が得になると決めてかからない。ある課題の集合で見つかった引き渡しの界面の工夫が、別の集合では効かないことがあり、原文を全部読む1者が、品質と費用の両方で分割した組に劣らないことがある（外部の報告にこの趣旨があるが、出典は特定できていない。下の根拠の状態を参照）。分割を決める前に、その1者の形と比べる。
- 変更で協調が良くなったかを判定する時は、職員の数が増えた効果と、職員どうしが連絡できるようにした効果を分けて測る。費用は、職員あたりや連絡あたりではなく、仕上がった成果あたりで見る。連絡の経路を足すことは、協調を良くすることと同じではない。全員が読み書きする非同期の共有の掲示板が、全員が全員に連絡する形と同じ働きをすることがある。経路や会議を足す前に、共有の掲示板の形と比べる。
- 名前や見かけの一致で合格にしない。ファイル・添付・記録が意図した物かどうかは、中身で判定する（例：正本との内容ハッシュの照合）。ファイル名の一致は同一性の証拠にならない。名前の一致だけで通す検査は、その項を不合格とする。
- 同じ対象について、計測と読み戻しが食い違ったら、対象の「修正」へ進まない。止めて、食い違いを報告する。計測が狂っていれば、修正が破壊になる。修正を通すのは、複数の経路の計測が一致した時だけとする。

### 22. How to declare completion and how to state a negative ／ 完了の宣言と否定の結論の作法

**Principle.** Declare completion only after checking every item against the real thing. If only part was checked, state the scope. A negative conclusion ("none," "not done," "unconfirmed") states, in the same sentence, the range that was searched. If that range is insufficient, the conclusion is "not found within this range."

**In practice.**
- Take fresh evidence immediately before declaring. Right before writing "done," "fixed," or "passed," run the check that proves it, read its output, and then declare, citing that output. Write down in advance the excuses that tend to replace this step, each with its answer: "it passed earlier" (the state may have changed since); "the tool reported success" (generation is not landing, item 8, [`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)); "the change was too small to break anything" (then the check costs little).

- **Completion evidence has four fields.** A report that something is complete, applied, or "has run" is accepted only if it carries four fields:
  - where: the file, record, or job;
  - a fingerprint: a content hash of the result, or the run's identifier;
  - when it was observed, with time zone;
  - a read-back: the result read again from that place after writing.

  A report missing any field is returned and not counted. This is the three-column application table of item 8 ([`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)) plus the observation time; use the same columns. Build the check into the tools rather than the reviewer's attention: closing a ledger or backlog item, and filling in a decision's verified time, both require the four fields. A check that only confirms that an output exists or ends with its completion marker is a landing check (item 11, [`self-contained-delegation.md`](self-contained-delegation.md)), not verification of the content, and is recorded as a landing check.

- **Three questions before any send, apply, or completion claim.** The four fields show that something landed; they do not show that the right thing landed everywhere with nothing left behind. Before a message is sent, a change is applied, or work is declared complete, answer three questions in the same record as the four fields:
  - Provenance: where did each value and passage come from? Name the primary source of each. A value carried over from memory, an earlier draft, or a template is marked as such and checked before use.
  - Every layer: does the change reach the whole of its target? List every copy, language version, display surface, and downstream record that carries the same content, and check each one. A fix that reaches one layer while another still shows the old content is not complete.
  - Cleanup: were the temporary pieces removed? Placeholders, provisional notes, stand-in values, and displays or records still showing the old state. Name what was removed and from where.

  Use the three questions as one shared gate across every line of work, not as a separate checklist per task, and keep them as columns of the claim's evidence record, beside the four fields. A claim with any question unanswered is returned under the same rule as a missing field. Where the answer is "not applicable", state why.

- List the routes tried and the routes not yet tried. If untried routes remain, the conclusion stops at "not within the range checked." Ask the principal only for what structurally only they can do.

- **Asking the principal requires the evidence.** Before a member asks the principal for something it could not obtain (a code, a file, a fact), it runs through the possible routes in a fixed order. The order is written as a script, not left to judgment. For each route, the script outputs what was tried and how it ended: the exit status or the exact error text. Step zero of the order is the principal's own earlier statements, read in their original form, to check whether the answer was already given. The request to the principal cannot be sent without that output attached; build this into the path the request goes through. To size the problem, search past records for earlier requests of the same kind and check, case by case, whether another route existed. The count of avoidable requests is the measure of improvement. This requirement covers requests for something the member could not obtain; it does not block requests for a decision or urgent re-authentication.

- Never close with "unknown" or "can't read it" until every route has been tried, and never fill the gap with a guess.

- Before stating a period or a number of days, compute the date difference and check it.

- Read times from live output together with their time zone, and display the zone. A value converted without reading its source zone or unit is a false report.

- When reporting a count, give the actual count and its source. A count of groups (threads, batches, categories) is not a count of the individual events in them.

- When reporting an automatically fetched value, state where it came from and when it was fetched. If it was not confirmed directly in the primary screen or source record, say so.

- Rebuild any list of open items or states from primary material at the moment you send it. For each entry, check its current source, cite the source and the time checked, and drop entries that turn out to be resolved. A list assembled from memory or from earlier summaries causes staleness, and it counts as a failure even when most entries are right. Where work runs in several channels, an item closed in one channel is exactly the kind that a summary held elsewhere will still show as open.

- **Rebuild a release's list of changes right before the version is fixed.** The same applies to any list of what a published version contains (release notes, a change log). Immediately before fixing the version marker (a tag, a version number), list the changes the version actually covers again from the version history itself, and set the list's range to match. A list drafted earlier can miss a change that another round of work published after the list was written. Every change inside the version's range appears in the list, and a change the list names but the range does not contain is removed.

- Judge a change to how members reply or relay by its result, not by its declaration or a ledger entry. Give one actual reply to a reader with no memory of the context. The change is complete only when that reader, from the reply alone, can say what it is about, what changed for the requester, and who does what next.

- When reporting a failure in delegated work, state, from the ledger, the handoff where it went wrong, who asked, which individual member ran it, and the decisive step (item 11, [`self-contained-delegation.md`](self-contained-delegation.md)). If any of these cannot be read from the record, say which is missing rather than inferring it; the missing field is itself a finding.

**原則**：完了の宣言は、実物を全件確かめた後にだけ行う。一部しか確かめていなければ範囲を明示する。否定の結論（無い・未実施・未確認）には、当たった範囲を同じ文で書く。範囲が足りなければ「範囲内には無い」に留める。

**運用**：
- 宣言の直前に新しい証拠を取る。「済み」「直した」「合格」と書く直前に、それを証明する確認をその場で実行し、出力を読んでから、その出力を添えて宣言する。この手順の代わりに使われがちな言い訳を、反論つきで先に書いておく。「さっきは通った」（その後に状態が変わりうる）。「道具が成功と返した」（生成は着地ではない、8、[`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)）。「小さな変更なので壊れるはずがない」（それなら確認の費用も小さい）。

- **完了の証拠は4欄**：「済み」「適用した」「走らせた」の報告は、次の4欄が揃った時だけ受け付ける。
  - 所在：ファイル・記録・ジョブ
  - 指紋：成果の内容のハッシュ、または実行の識別子
  - 観測時刻：タイムゾーンを付ける
  - 読み戻し：書いた後に、その場所から改めて読んだ成果

  1欄でも欠けた報告は差し戻し、数に入れない。これは項目8（[`meetings-and-closing-gate.md`](meetings-and-closing-gate.md)）の適用判定の3列表に観測時刻を足したものであり、同じ欄を使う。点検は確かめる者の注意に頼らず、道具に組み込む。台帳や積み残しの項を閉じる遷移と、決定の検証日時の記入には、4欄を必須にする。出力があること、または完了の印で終わっていることだけを確かめた点検は、中身の検証ではない。それは着地の確認（11、[`self-contained-delegation.md`](self-contained-delegation.md)）であり、着地の確認として記録する。

- **送る・適用する・完了と言う前の3問**：4欄は、着地したことを示す。正しい物が、全ての所に、何も残さずに入ったことまでは示さない。メッセージを送る前、変更を適用する前、仕事を完了と言う前に、4欄と同じ記録の中で次の3問に答える。
  - 出所：その中の値と文面は、それぞれどこから来たか。各々の一次資料を名指す。記憶・前の稿・雛形から持ち越した値は、その旨を印し、使う前に確かめる。
  - 全層：変更は対象の全範囲に届いているか。同じ中身を持つ写し・言語版・表示の面・下流の記録を全て挙げ、1つずつ確かめる。ある層だけに届き、別の層が古い中身を見せたままなら、完了ではない。
  - 後片付け：仮置きの物を消したか。プレースホルダ、暫定の注記、仮の値、古い状態を見せたままの表示や記録である。何をどこから消したかを書く。

  3問は、業務の系統ごとに別のチェックリストを作らず、全ての系統で共通の1枚のゲートとして使い、主張の証拠の記録に4欄と並ぶ列として持たせる。1問でも答えの無い主張は、欄の欠けと同じく差し戻す。「該当なし」と答える時は、理由を書く。

- 試した経路と未試行の経路を並べる。未試行が残れば、結論は「確かめた範囲には無い」で止める。責任者に求めてよいのは、構造上本人にしかできない操作だけである。

- **責任者へ頼むには証拠を添える**：職員が自分で取れなかったもの（コード・ファイル・事実）を責任者へ求める前に、取りうる経路を決まった順で当たる。順は判断に任せず、スクリプトにする。スクリプトは、経路ごとに、試したことと終わり方（終了状態か、エラー文そのもの）を出力する。順の第0段は、責任者自身の過去の発言である。答えが既に出ていないかを、原典の形で確かめる。責任者への依頼は、その出力を添えなければ送れない形にし、依頼が通る経路そのものに組み込む。問題の大きさを測るため、過去の記録から同種の依頼を全て探し、件ごとに、ほかの経路があったかを当てる。避けられた依頼の件数が、改善の物差しになる。これは取れなかったものを求める依頼に限る。判断を求める依頼や、緊急の再認証は塞がない。

- 経路を試し尽くす前に「不明」「読めない」で閉じない。推測で埋めることもしない。

- 期間・日数を出す前に、日付の差を計算して検算する。

- 時刻は実物の出力からタイムゾーンごと読み、表示にもゾーンを付ける。元のゾーンや単位を読まずに換算した値は誤報と同じである。

- 件数を出す時は、実数と出典を添える。群の数（スレッド・束・分類の数）は、その中の個々の件数ではない。

- 自動取得の値は、取得元と取得時刻を添えて書く。一次の画面や原本の記録で直接確かめていなければ、そう書く。

- 未済の一覧や状態の列挙は、出すその時に一次資料から組み直す。各件の現在の正本に当たり、出典と確認の時刻を付け、解消済みと分かった件は出さない。記憶や過去の要約から組んだ列挙は陳腐化の原因であり、大半が正しくても失敗に数える。複数の場で仕事が回る環境では、ある場で閉じた件こそ、別の場が抱えた要約では未済のまま残る。

- **版を確定する直前に、その版の変更の一覧を組み直す**：公開する版が含むものの一覧（リリースノート、変更履歴）にも同じことを当てる。版の印（タグ、版番号）を確定する直前に、その版が実際に含む変更を版の履歴そのものから引き直し、一覧の範囲をそれに合わせる。前に起案した一覧は、書いた後に別の作業が公開した変更を取りこぼしうる。版の範囲に入る変更は全て一覧に載せ、一覧にあって範囲に無い変更は外す。

- 職員の応答や中継の仕方を変えた時は、宣言や台帳への記帳ではなく結果で判定する。実際の応答1件を、文脈の記憶を持たない読み手に渡す。その応答だけから「何の話か・依頼者にとって何が変わったか・次に誰が何をするか」を言えた時に限り、完了とする。

- 委嘱した仕事の失敗を報告する時は、台帳から、どの引き渡しで外れたか、誰が頼んだか、どの個体が走らせたか、決定的な一歩は何かを書く（11、[`self-contained-delegation.md`](self-contained-delegation.md)）。記録から読めないものがあれば、推測で埋めず、どれが欠けているかを書く。欠けた欄そのものが所見である。

### Protect the reader's attention: report shape ／ 読み手の注意を守る報告の形

**Principle.** A report that is not read does not inform. Channel separation (item 3, [`role-and-boundary.md`](role-and-boundary.md)) protects *where* reports go; report shape protects the principal's attention *inside* each message. Every report leads with what it is about, what changed for the principal, and who acts next, and moves raw detail below the summary or behind a pointer. The aim is not to shorten: nothing is dropped, only moved beneath the gist.

**In practice.**
- **Three-line top:** Open every report with (1) what matter it concerns, (2) what changed for the principal (outcome or blocker), and (3) who acts next (if no action is needed from the principal, state "FYI — no action required").
- **Separate summary from evidence:** Keep logs, command outputs, diffs, and full item lists in a referenced file or a clearly separated detail block below the summary. Do not force the principal to read tool-by-tool traces to find the outcome.
- **Report state transitions, not retries:** Summarize intermediate retries and internal handoffs only when they affect the deadline, cost, or risk; otherwise report the settled state or the exception that needs a decision.
- **Bundle routine updates:** Combine parallel or recurring status items into a single short table (one line per item: matter, state, next action) instead of sending separate messages. Pair this with item 3 (route per-line progress to its own supervision channel) and item 4 (ask questions in a single table).
- **Minimum form of an acknowledgement:** A reply that receives something (a request, a correction, a delegation, a handover) states three things: what was received, what changed and where (the location of the record, file, or ledger row that now holds it), and who does what next. A reply carrying only the first ("received," "noted") is a template acknowledgement. Where replies can be scanned by machine, collect template acknowledgements automatically and add them to the failure tally ([`failure-collection-and-review.md`](failure-collection-and-review.md)), rather than relying on someone to notice. A receipt is not evidence that work started: confirm the start from the output or the running process, not from the reply.

**原則**：読まれない報告は、知らせたことにならない。監督の場の分離（項目3、[`role-and-boundary.md`](role-and-boundary.md)）が「どこへ出すか」を守るのに対し、報告の形は1通の中で責任者の注意を守る。どの報告も、何の件か・責任者にとって何が変わったか・次に誰が動くかを先頭に置き、細部や一次ログは要旨の下か参照先へ移す。目的は短くすることではない。中身は落とさず、要旨の下へ移すだけである。

**運用**：
- **冒頭3点を先頭に置く**：どの報告も最初に (1) 何の件か、(2) 責任者にとって何が変わったか（結果または詰まり）、(3) 次に誰が動くか（責任者の操作が不要なら「共有のみ・操作不要」と明記）を書く。
- **要点と根拠を分ける**：生ログ・コマンド出力・差分・全件一覧は参照ファイルか要点の下の根拠欄へ分け、道具の呼び出し履歴を追わないと結論が分からない形にしない。
- **途中経過ではなく状態の変化を報せる**：途中の再試行や内部の受け渡しは、期限・費用・危険に影響しない限り並べず、確定した状態か判断の要る例外だけを出す。
- **定常の報告は1つの表に束ねる**：並行する進捗や定例報告は細切れに送らず、1件1行（件名・状態・次の手）の短い表にまとめる。項目3（系統別の監督の場への振り分け）および項目4（質問は1つの表にまとめる）と組み合わせて使う。
- **受領の応答の最低形**：何かを受け取る応答（依頼・訂正・委嘱・引き継ぎ）は、3つを書く。何を受けたか、何が変わったかとその所在（それを今持っている記録・ファイル・台帳の行の所在）、次に誰が何をするか、である。1つ目だけの応答（「受けた」「承知した」）は定型の受領とする。応答を機械で読める環境では、定型の受領を機械で拾い、失敗の集計（[`failure-collection-and-review.md`](failure-collection-and-review.md)）へ自動で載せる。誰かが気付くことに頼らない。受け取ったことは、仕事が始まった証拠ではない。開始は、返事ではなく成果か動いているプロセスで確かめる。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Item 2 — From practice (unplanned substitute drafting backfired):** While the drafting member was unavailable, the front desk drafted a cover letter itself. The drafter's later check required several corrections, corrections the front desk had made alone to the body had to be corrected again, and a date had been misread from a photo. The principal abolished unplanned substitute drafting. When the drafter is down, restoring it comes first, and the work waited for its result. Later, when a drafting member's allowance was about to run out before outputs with deadlines were due, the principal ruled that an output with a deadline must not be dropped: a fallback named in advance drafts after the usual drafter's past outputs, and the usual drafter reconciles on its return; work without a deadline, and work that depends on the drafter's own memory, still waits. *The planned fallback was adopted as a rule; a full run of it, through the usual drafter's reconciliation, has not yet been recorded in this edition.*
- **Item 21 — From practice (who catches failures first is the real metric):** Over one week, the principal was the first to notice most of the recorded failures. That ratio, not the staff's own reports, is the measure of whether the organization catches its own stalls.
- **Item 22 — From practice (timezone offset misread from background output):** A usage reset time was held at a value off by the full time-zone offset, and pacing decisions were made on it. The status command printed UTC when run from a background hook (an interactive shell printed local time), and the parser read the digits as local time without reading the zone label. The principal called it a false statement about time. The parser now reads the zone, and reset times are re-read from the live source before use.
- **Item 22 — From practice (a reminder list built from memory):** Asked for a short reminder of the principal's open tasks, the front desk listed items from memory and earlier summaries without checking each source. Several had already been settled in other channels: a reply had been sent, a matter had been closed by an earlier decision, a meeting date had been fixed. The principal noted that the same warning had already been given in many channels. Every list is now rebuilt from sources at the moment it is sent, with the source and time on each line.
- **Item 2 — Evidence status (verification unless forced):** *No standalone incident is cited for assuming that members do not check one another's factual claims unless made to, or for reporting by failure type beside the completion count. The substitute-drafting incident does not record it. Added on design grounds.*
- **Item 2 — Evidence status (outside reports on mutual reading and on inspection outcomes):** *Two bullets in the solution section mention outside work: same-model agents reading each other's work, and inspection outcomes. Neither could be traced to a specific publication (title, authors, year, URL), so both are unverified background, not a basis for the rules. The rules stand on design grounds: the correlated-failure point in the same section, and keeping the checker apart from any role that gains when the check passes.*
- **Item 2 — Evidence status (a stop for the verification loop):** *No standalone incident is cited. Added on design grounds after an evaluation of this skill noted that the two-clean-passes rule had no stop: a loop that never reached two clean passes would neither end nor escalate.*
- **Item 2 — Evidence status (thickness by stakes, not confidence):** *No standalone incident is cited. Added on design grounds.* As background, a review and position paper on failures of production agents argues that an output should pass a check independent of its producer before it becomes the next stage's input, and that the depth of that check should follow the stage's severity rather than the agent's confidence; it groups failures into six families — reasoning, tools, coordination, state and memory, propagation, and recovery (["Why Agents Fail: A Failure-Mode Taxonomy and Containment Framework for Production Multi-Agent Systems"](https://www.preprints.org/manuscript/202612.0317), Preprints.org, 2026). *It is a review and position paper, not a measurement, so it is background only and not a basis for the rule. This skill keeps the three-group field in [`failure-collection-and-review.md`](failure-collection-and-review.md) as the one that is counted; the six families are not added as a second field.*
- **Item 2 — Evidence status (recording a check that did not run):** *No standalone incident is cited for recording check results in three states. Added on design grounds: counting a check that never ran as a failure of the work under check mixes the checker's own state into the work's failure record, and counting it as a pass would let a completion claim rest on a check that never happened.*
- **Item 2 — Evidence status (multi-reviewer convergence):** *Generalized from a running loop of independent reviews of external-facing documents. In that loop, reviewers repeatedly raised points that had already been settled, and some findings were contradicted by the primary source. Counting raw findings made the loop look as if it were not converging. A team-set round cap also stopped the continuation the principal had asked for; that incident is recorded under item 28 ([`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)). Added on these grounds; the rule that a member other than the drafter classifies findings follows the principle of this item, and no before/after measurement is cited yet.*
- **Item 21 — Evidence status (separating headcount from communication; splitting vs. single reader):** *No standalone incident is cited. The week in which the principal was the first to notice most of the recorded failures does not record a shared board compared with everyone messaging everyone. Added on design grounds. The bullet on not assuming that splitting pays mentions outside reports that could not be traced to a specific publication (title, authors, year, URL), so they are unverified background, not a basis for the rule. That rule rests on the single-reader comparison it asks you to run.*
- **Blind checks — Evidence status:** *No standalone `From practice` incident is cited for the blind-check hygiene rule; it states the precondition that makes any blind check (including the blind scoring used to evaluate this skill) mean what it claims to mean.*
- **Report shape — From practice (a board too wordy to read):** A status board for meetings was refreshed only in part, and the principal, besides ruling that every panel must be current, judged the board too wordy to read. The one-line gist at the top with detail folded beneath it came from that judgment ([`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md), item 19).
- **Report shape — From practice (ticket-shaped relays):** Relays between channels had settled into a ticket form listing only target, status, and owner, and one receiving channel kept answering with fragments even after being asked to tie them together. The same unit now requires every reply and report to lead with the gist, and judges a fix by whether a reader without context can follow a real reply ([`self-contained-delegation.md`](self-contained-delegation.md), item 24).
- **Report shape — Evidence status:** *The two incidents above support putting the gist first and moving detail beneath it. The fixed three-line top, reporting state transitions instead of retries, and bundling routine updates into one table have no standalone incident of their own; they were added on design grounds, paired with item 3 (channel separation) and item 22 (scoped reporting).*
- **Report shape — From practice (a receipt read as a start):** A supervising channel replied that a delegation had been received. No work had actually been dispatched, and the stage waiting on it sat idle for most of a day before anyone checked the output side. Acknowledgements now state where the change sits, and a start is confirmed from the output or process.

- **項目2・実例（予定外の代行起案が手戻りを増やした例）**：起案担当が使えない間に、窓口が送付書を自分で起案した。後で起案担当が照合すると直しが複数入り、窓口が単独で直した本文もさらに直すことになり、写真から日付を読み違えてもいた。責任者は予定に無い代行起案を廃止し、起案担当が落ちている時は復旧を最優先にして仕事はその結果を待つとした。後に、締めのある成果物の前に、起案担当の使用枠が尽きかけた時、責任者は、締めのある成果物を落としてはならないと決めた。前もって名指しした代わりが、通常の起案者の過去の成果物に倣って起案し、通常の起案者が戻ったら照合する。締めの無い仕事と、起案者自身の記憶に依る仕事は、引き続き待つ。*段取りのある代替は決めとして採った。通常の起案者の照合までを通した全体の実行は、本版ではまだ記録していない。*
- **項目21・実例（失敗を誰が最初に見つけたかが本当の物差し）**：ある1週間に記録した失敗のうち、大半は責任者が最初に見つけた。組織が自分の停滞を拾えているかの物差しは、職員の自己申告ではなく、この比率である。
- **項目22・実例（裏フックのUTC出力を現地時刻と誤読した例）**：使用枠のリセット時刻を、タイムゾーンのずれの分だけ誤った値で抱え、それを前提にペースを判断していた。状態を出すコマンドは、裏で動くフックから実行するとUTCで表示した（対話のシェルからは現地時刻）。読み取り側は、ゾーンの表記を読まずに数字を現地時刻とみなしていた。責任者はこれを時間についての虚偽とした。以後、読み取り側はゾーンを読み、リセット時刻は使う前に実物から読み直す。
- **項目22・実例（記憶から組んだリマインドの一覧）**：責任者の未済のタスクを短く知らせるよう求められた窓口が、各件の正本に当たらず、記憶と過去の要約から並べた。そのうち複数は、別の場で既に片付いていた。返信は送信済み、件は以前の決定で決着済み、打合せの日時は確定済みだった。責任者は、同じ注意を多くの場で繰り返してきたと指摘した。以後、一覧は出すその時に正本から組み直し、各行に出典と時刻を付ける。
- **項目2・根拠の状態（強いられない検証）**：*職員が強いられなければ互いの事実の主張を検証しない、という前提と、完了件数と別に失敗の種類で報告することに、引用できる単独の実例は無い。代行起案の実例は、これを記録していない。設計上の理由で足した。*
- **項目2・根拠の状態（相互参照と検査の結果についての外部の報告）**：*解決の節の2つの箇条が外部の知見に触れている。同じモデルの職員どうしの相互参照と、検査の結果である。どちらも特定の文献（題名・著者・年・URL）まで辿れていないため、未検証の背景として扱い、決めの根拠にはしない。決めは設計上の理由で立っている。同じ節の「同じモデルは同じ件で一緒に失敗しやすい」点と、検査の役を合格で得をする役から分けることである。*
- **項目2・根拠の状態（検証の周回の止め）**：*引用できる単独の実例は無い。本スキルの評価で「2周連続ゼロの決めに止めが無く、2周連続ゼロに届かない周回は終わらず、上げる先も無い」と指摘されたことを受け、設計上の理由で足した。*
- **項目2・根拠の状態（確信ではなく重大さで厚みを決める）**：*引用できる単独の実例は無い。設計上の理由で足した。* 背景として、本番のエージェントの失敗を扱い、前段の出力は次の段の入力になる前に生成元から独立した検査を通すべきであり、その検査の深さはエージェントの確信度ではなく段の重大さで決めるべきだと論じ、失敗を推論・道具・協調・状態と記憶・伝播・回復の6つの家族に整理した総説・立場論文がある（[「Why Agents Fail: A Failure-Mode Taxonomy and Containment Framework for Production Multi-Agent Systems」](https://www.preprints.org/manuscript/202612.0317)、Preprints.org、2026年）。*総説・立場論文であり測定ではないため、背景に留め、決めの根拠にはしない。本スキルで数えるのは、[`failure-collection-and-review.md`](failure-collection-and-review.md) の3群の欄のままとし、6つの家族を2つ目の欄としては足さない。*
- **項目2・根拠の状態（走らなかった検査の記録）**：*検査の結果を3状態で記録することに、引用できる単独の実例は無い。走らなかった検査を対象の仕事の不合格に数えると、検査側の事情が仕事の失敗の記録へ混ざる。合格に数えれば、行われていない検査に依る完了の主張を許してしまう。設計上の理由で足した。*
- **項目2・根拠の状態（複数査読者の収束判定）**：*外へ出す文書の独立査読の反復を運用する中で得たことを一般化した。その反復では、査読者が決着済みの点を繰り返し持ち出し、一次資料に反する指摘も混じった。素の件数で数えると、反復が収束していないように見えた。チームが置いた周回の上限が、責任者が求めた継続を止めた例もあり、その実例は項目28（[`usage-pacing-and-limits.md`](usage-pacing-and-limits.md)）に記録してある。これらを根拠に足した。仕分けを起案者以外が行う決めは、本項目の原則によるものである。導入前後の測定は、まだ引用していない。*
- **項目21・根拠の状態（人数の効果と連絡の効果を分ける・分割と1者読みの比較）**：*引用できる単独の実例は無い。記録した失敗の大半を責任者が最初に見つけた週は、共有の掲示板と、全員が全員に連絡する形との比較を記録していない。設計上の理由で足した。分割が得になると決めてかからない箇条が触れる外部の報告は、特定の文献（題名・著者・年・URL）まで辿れていないため、未検証の背景として扱い、決めの根拠にはしない。この決めは、箇条自身が求める1者の形との比較で立っている。*
- **盲検の衛生・裏付けの扱い**：*盲検の衛生の決めには、引用できる単独の実例記録は無い。この決めは、盲検の点検（本スキルの評価に使われた盲検の採点を含む）が、その名のとおりの意味を持つための前提を述べたものである。*
- **報告の形・実例（文字が多すぎて読む気が失せる掲示）**：会議用の状態の掲示が一部だけ付け直された。責任者は、全ての面が最新でなければ認めないと決め、別に、文字が多すぎて読む気が失せるとも評した。先頭の要旨1行と、その下へ畳む細部は、この評から来ている（[`resident-knowledge-maintenance.md`](resident-knowledge-maintenance.md)、項目19）。
- **報告の形・実例（処理票の形の中継）**：場をまたぐ中継が、対象・状態・担当だけの処理票の形に固まっていた。受け手の場の1つは、断片を束ね直すよう求められた後も、受領の断片を返し続けた。同じ単位は、応答と報告の先頭に要旨を置くことを求め、直ったかどうかを、文脈を持たない読み手が実際の応答を追えるかで判定する（[`self-contained-delegation.md`](self-contained-delegation.md)、項目24）。
- **報告の形・根拠の状態**：*上の2件の実例が支えているのは、要旨を先に置き、細部をその下へ移すことである。冒頭3点の固定、再試行でなく状態の変化を報せること、定常の報告を1つの表に束ねることには、引用できる単独の実例は無い。項目3（監督の場の分離）と項目22（範囲つき報告）を補う設計上の理由で足した。*
- **報告の形・実例（受領の返事を開始と読んだ例）**：監督の場が、委嘱を「受けた」と返した。実際には投入されておらず、その結果を待つ工程は、誰かが成果の側を確かめるまで、ほぼ1日止まっていた。以後、受領の応答には変わったものの所在を書き、開始は成果かプロセスで確かめる。

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Mistake ledger template: [`reference/mistake-ledger.md`](../mistake-ledger.md)
- Checking landing content on delegated outputs: [`self-contained-delegation.md`](self-contained-delegation.md)
- Report footer and an example check: [`reference/report-check.md`](../report-check.md)
