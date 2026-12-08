---
name: drdaip-ai-leadership
description: "An operating method for leading several AI agents as a staffed organization rather than as a pile of prompts. Use it when one person or a small team runs ongoing real work through multiple AI agents."
license: MIT
---
# The Dr.daiP Method for AI Leadership

**A Muse skill for running multiple AI agents as an organization, not as a pile of prompts.**

**複数のAIを、指示文の寄せ集めではなく組織として率いるための Muse スキル。**

The English text is authoritative; the Japanese text runs in parallel. ／ 英語を正文とし、日本語は併記とする。

The SKILL.md format is shared with Claude Code and other agent runtimes, so this method can be used there as well. Nothing here depends on a specific model, vendor, or tool.

SKILL.md 形式は Claude Code や他のエージェント基盤とも共通であり、本スキルはそちらでも使える。特定のモデル・提供元・道具には依存しない。

## Purpose ／ 目的

Once several AI agents do real work for you every day, the bottleneck is no longer what each agent can do. It is the organization around them: who drafts and who checks, how decisions are made and actually applied, how delegated work is followed to delivery, how stalls get noticed, how each agent's working knowledge stays accurate as it grows, and how usage is paced against the budget. This skill sets out that organizational layer as principles, each paired with a concrete operating form.

複数のAIが毎日実務を担うようになると、ボトルネックは個々のAIの能力ではなくなる。起案と確認を誰が担うか、決定がどう下され実際に適用されるか、委嘱した仕事が届くまでどう追うか、停滞にどう気付くか、各AIの作業知識が膨らんでも正確さを保てるか、使用量を予算に照らしてどう均すか、という組織の側に移る。本スキルは、この組織の層を原則として示し、各原則に具体的な運用の形を対で付けたものである。

This is not an abstract design. It comes from an environment that runs this way every day, and each rule exists because its absence caused a real failure.

机上の設計ではない。毎日この形で運用している環境から取り出したものであり、どの決めも、それが無かったために実際に起きた失敗を受けて置かれている。

## Position ／ 位置づけ

- The companion skill **congestion-control** is the *mechanism* layer: it measures host congestion, caps concurrent work by level, and stops and resumes safely. This skill is the *organization* layer: who does what, how decisions are made, and how results are confirmed. Gate mechanics (levels, caps, automatic release, drain) belong to congestion-control and are only referenced here.
- Intended readers are individuals and small organizations that lead AI in production: people who keep work running with several agents and a few humans. It is not a guide to writing a single prompt.
- Where this differs from organization theory for humans: independent opinions are counted by model family, not by headcount (item 2). A member knows only what is loaded into its context, so knowledge has to be kept resident or made pullable on purpose (items 17–19). Capacity is a metered budget whose pace has to be managed (item 28). Discussion between AI members does not deepen with time, so postponing it gains nothing (item 5).

- 姉妹スキル **congestion-control** は「機構」の層であり、基盤の混雑を測り、段階に応じて同時実行を絞り、安全に止めて再開する。本スキルは「組織」の層であり、誰が何を担い、どう決め、どう確かめるかを扱う。ゲートの機構（段階・上限・自動解除・ドレイン）は congestion-control の範囲であり、ここでは参照に留める。
- 想定読者は、AIを実務で率いる個人と小規模組織である。複数のAIと少数の人間で仕事を継続的に回す立場の人を想定しており、単発の指示文の書き方の指南ではない。
- 人間の組織論と違う点：独立した意見は人数ではなくモデルの系統の数で数える（2）。職員は文脈に読み込まれたものしか知らないので、知識は意図して常駐させるか、引ける形にしておく（17〜19）。働ける量は計量された予算であり、ペースを管理する（28）。AI同士の議論は、時間を置いても深まらない。延期しても得るものは無い（5）。

## Terms ／ 用語

| Term | Meaning | 用語 | 意味 |
|---|---|---|---|
| Principal | The human who owns the work, requests it, and holds final authority | 責任者 | 仕事の持ち主であり、依頼し、最終判断を持つ人間 |
| Staff | The AI members of the organization, each with a defined role | 職員 | 組織の一員として役割を定めたAI |
| Front desk | The member that talks to the principal, receives work, and verifies | 窓口 | 責任者とのやり取り・受け取り・検証を担う職員 |
| Supervision channel | The dedicated place (thread, room, log) where reports on one member or one line of work are collected | 監督の場 | 1人の職員または1つの業務系統の報告を集める専用の場（スレッド・部屋・記録） |
| Chain | A sequence of stages where one stage's output starts the next | 工程の連なり（チェーン） | 前の工程の成果が次の工程の開始になる一連の工程 |
| Routine check | A short recurring review (for example hourly) of pace, stalls, and allocation | 定例点検 | 使用ペース・停滞・配分を短い周期（例：毎時）で見る点検 |
| Meeting | The decision-making session (daily as a rule, ad hoc when needed) | 会議 | 決定の場（原則は毎日、必要に応じて臨時） |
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

---

## Part I. Roles and supervision ／ 第1部 役割と監督

### 1. Separate the roles ／ 役割の分離

**Principle.** Split drafting, verification, information gathering, supervision, and the principal-facing desk among different members. The ability to write something and the authority to pass it never sit in the same member.

**In practice.**
- Define each role in writing: what it produces, what it checks, which tools and permissions it has, and which operations it must never perform. A role that exists only in conversation drifts.
- Assign roles by strength (long-form drafting, wide search, screen-heavy browser work, cheap bulk first passes) and by budget. Move heavy work off the member whose budget is scarcest.
- Keep the front desk fast. It answers the principal and verifies, and does not take on long drafting. Its speed of response to the principal is a requirement of the role, not a side effect.
- Irreversible or outward-facing acts (sending, filing, publishing, signing, paying) stay with the principal unless delegated explicitly for that one occasion. Staff prepare the work and wait. A permission granted once does not carry over to the next occasion.
- When the lineup changes, update the written roles the same day. That includes channels that will no longer be read, so nobody keeps writing into a dead address.

**原則**：起案・検証・情報収集・監督・責任者への窓口を別々の職員に分ける。書く力と合格にする権限を、同じ職員に同居させない。

**運用**：
- 役割は文書で定める。何を作り、何を確かめ、どの道具と権限を持ち、どの操作を決してしないか。会話の中にしか無い役割はずれていく。
- 役割は得意（長文の起案、広域の調査、画面操作の多い作業、安価な大量の一次作業）と予算で割り当てる。重い作業は、予算の最も乏しい職員から外す。
- 窓口は速さを保つ。責任者への回答と検証に徹し、長文の起案を抱えない。責任者への応答の速さは、役割の要件であって副産物ではない。
- 取り返しのつかない行為と外へ出る行為（送信・提出・公開・署名・支払い）は、その回限りの明示の委任が無い限り責任者に残す。職員は準備して待つ。一度の許可は次回へ持ち越さない。
- 布陣が変わったら、その日のうちに役割の文書を直す。読まれなくなった宛先も明記し、誰も死んだ宛先へ書き続けないようにする。

### 2. The drafter does not pass its own work ／ 起案者は検証しない

**Principle.** Whoever produced a text or a judgment does not mark it as passed. A different member verifies it against the primary material before it goes up. Self-reports are never passed through as-is.

**In practice.**
- Verification means reading the source itself (the thread, the file, the record), not the drafter's summary. Where the summary and the source disagree, the source wins, and the disagreement is reported.
- Decide in advance what happens when the drafter is unavailable. The recommended rule: others do not quietly draft in its place; restoring the drafter comes first. In practice, substitute drafting has cost more in corrections than it saved.
- Run verification as a loop. Apply every checklist item and every entry in the mistake ledger (a running list of errors the principal has pointed out). If anything is corrected, restart the count. Deliver only after two consecutive full passes with zero findings.
- Scale the loop to where the work is going. Anything that leaves the organization (sent, filed, published) gets the full loop. An internal draft that will be checked again downstream may stop after one clean pass.
- Count independent opinions per underlying model family, not per agent. Two agents running on the same engine give one opinion, except on facts specific to their own environment, such as which tools they can see.

**原則**：文章や判断を作った職員は、それを自分で合格にしない。別の職員が一次資料と照合してから上へ出す。自己申告をそのまま通さない。

**運用**：
- 検証とは、起案者の要約ではなく原本（スレッド・ファイル・記録）を読むことである。要約と原本が食い違えば原本に従い、食い違いを報告する。
- 起案者が使えない時の扱いを先に決める。推奨は「他の職員が黙って代わりに起案しない。起案者の復旧を最優先にする」である。代行起案は、実際には省いた手間より多くの直しを生んだ。
- 検証は周回で行う。チェックリストの全項目と、指摘ミス台帳（責任者に指摘された誤りの累積一覧）の全項目を当てる。直しが入れば数え直し、2周続けて指摘ゼロになるまで納品しない。
- 周回は、成果がどこへ出るかで段階を付ける。外へ出る成果物（送信・提出・公開）は全周回で行う。後段で改めて検証される内部の下書きは、指摘ゼロの1周で止めてよい。
- 独立した意見は、職員の数ではなくモデルの系統の数で数える。同じエンジンで動く2つの職員の意見は1つと数える。例外は、見えている道具の一覧のような、それぞれの環境に固有の事実だけである。

### 3. Separate the supervision channels ／ 監督の分離

**Principle.** Each member, or each line of work, has its own supervision channel, and reports about it go there. Only matters that span several lines, or that have no channel of their own, go to the top channel.

**In practice.**
- Pick a report's destination by the line of work it belongs to. It does not matter which conversation the instruction arrived in, or where the promise was made.
- Keep a register of channels and their purposes. Before sending, check the destination against the register by its identifier; never infer it from a field name.
- Protect the top channel. If it fills up with per-line progress, the principal stops reading it, and the cross-cutting matters get lost in the noise.

**原則**：職員ごと、または業務系統ごとに監督の場を分け、報告はその場へ寄せる。上位の場へ出すのは、複数の系統にまたがる事項と、専用の場が無い事項だけにする。

**運用**：
- 報告の出し先は、その件が属する業務系統で決める。指示を受けた会話や、約束した会話では決めない。
- 監督の場の一覧を、目的付きで台帳にしておく。送る前に宛先を識別子で台帳と突き合わせ、欄の名前から推し量らない。
- 上位の場を守る。系統ごとの進捗で埋まると責任者が読まなくなり、横断の事項が埋もれる。

### 4. Define what goes to the principal ／ 責任者へ回す判断の区分

**Principle.** Draw the line in advance between the decisions that go to the human and the decisions the team makes. Do not park team-decidable items as "awaiting the principal."

**In practice.**
- What goes to the principal: actions that structurally only they can perform (their signature, their device, their identity), commitments of money, reputation, or relationships beyond an agreed envelope, and matters they have explicitly kept for themselves.
- Everything else is decided by the team. The team records its reasons and reports the outcome.
- Write the boundary into the meeting procedure so that every agenda item is classified before it is discussed.
- When the team does ask, it asks once, in a single table: background, why now, options, and a recommendation. Anything the record already answers (messages, files, logs, calendar) is never asked. Give context with each question, not bare dates or file names.

**原則**：人間へ回す判断と、チームで決める判断の境界を先に決める。チームで決められる件を「判断待ち」に置かない。

**運用**：
- 責任者へ回すのは、構造上本人にしかできない操作（本人の署名・端末・本人確認）、取り決めた範囲を超えて金銭・評判・関係を約する事項、本人が自分に留保すると明示した事項である。
- それ以外はチームが決め、理由を記録し、結果を報告する。
- 境界は会議の手順に書き込み、各議題を議論の前に仕分ける。
- 聞く時は1回で、背景・今聞く理由・選択肢・推奨を1つの表にまとめる。記録（メール・ファイル・ログ・予定表）で分かることは聞かない。日付やファイル名だけを並べず、文脈を添える。

---

## Part II. Meeting discipline ／ 第2部 会議の作法

### 5. Decide in the meeting ／ 議題はその回で決める

**Principle.** An agenda item is decided in the meeting where it comes up. "Let's discuss it again next time" is not a reason to defer, because AI deliberation postponed to the next meeting will reach the same conclusion.

**In practice.**
- Deferral is allowed only for a positive reason to wait: the item is tied to an external date, it is technically impossible before a certain time, it needs a judgment only the principal can give, or the material physically cannot be had yet. Preparation that is the team's own work is never a reason.
- Every deferral records which reason applies and the meeting (or date) at which the item will be decided.
- A deferral with no reason or no due point counts as newly created backlog.

**原則**：議題は、それが出た回で決める。AI同士の議論は持ち越しても結論が変わらないため、「次回もう一度議論する」は持ち越しの理由にならない。

**運用**：
- 持ち越してよいのは、待つ積極的な理由がある時だけである。外部の日付に紐付く、技術的に特定の時点より前には無理、責任者にしかできない判断が要る、材料が物理的にまだ得られない、のいずれか。チーム自身の工程である準備は理由にならない。
- 持ち越しには、どの理由に当たるかと、決める回（または日付）を記録する。
- 理由か決める回を欠いた持ち越しは、積み残しの新規発生として扱う。

### 6. Carry-overs from routine checks are settled at the nearest meeting ／ 定例点検からの持ち越しは直近の会議で結論をつける

**Principle.** When a routine check produces something it cannot settle, the item is not passed from one check to the next. It is concluded at the nearest meeting: an ad hoc one if one is convened, otherwise the next regular one.

**In practice.**
- Register each carry-over in the ledger at the check where it arises: which check raised it, what is undecided, and why the check could not settle it.
- Registration places the item automatically on the agenda of the next meeting to open, whether ad hoc or regular. Give carry-overs a fixed slot in the meeting procedure, so they arrive as an agenda input and not as something someone has to remember.
- Record, for each carry-over, which meeting closed it and how.
- Cap: a carry-over that reaches no conclusion at two consecutive meetings is treated as a violation and reported as one. The only exception is an item deferred for one of the positive reasons in item 5, with its due point recorded.

**原則**：定例点検で決めきれない件が出たら、点検から点検へ転がさない。直近の会議（臨時が立てば臨時、無ければ定例）で結論をつける。

**運用**：
- 持ち越しは、生じた点検の回に台帳へ登録する。どの点検で生じたか、何が決まっていないか、点検で決めきれなかった理由を書く。
- 登録すれば、次に開く会議（臨時・定例を問わない）の議題表へ自動で載る。会議の手順に「定例点検からの持ち越し」の受け口を固定で置き、記憶頼みではなく議題の入力として届くようにする。
- 持ち越しごとに、どの会議でどう閉じたかを記録する。
- 上限：2回続けて会議で結論が出なかった持ち越しは違反として扱い、違反として報告する。例外は、5 の積極的な理由で持ち越し、決める回を記録したものだけである。

### 7. Closing review ／ 閉会前の検討

**Principle.** Before closing, test the set of decisions against past failure patterns and against what the principal actually needs.

**In practice.**
- Inputs: the retrospective log, the mistake ledger, and recent incident records.
- Have one member produce, as a separate section, the points where the decided actions could repeat a known failure.
- A satisfaction check is mandatory as well: what the principal gains, what becomes easier for them, and what they can stop worrying about. A decision that offers none of these should be questioned.
- Every point raised is dealt with in the same meeting: it becomes an agenda item, the decision is amended, or it is explicitly not adopted with a stated reason. No point is left open.

**原則**：閉会前に、決定の一式を過去の失敗の型と、責任者が実際に必要としていることに照らす。

**運用**：
- 材料は、反省の記録、指摘ミス台帳、直近の事故記録である。
- 決めた対応が既知の失敗を再演しうる点を、1人の職員に独立の節として挙げさせる。
- 満足の観点も必須とする。責任者が何を得て、何が楽になり、何を心配しなくてよくなるか。どれにも当たらない決定は問い直す。
- 挙がった点は同じ回のうちに処分する。議題にする、決定を直す、理由を付けて見送る、のいずれか。処分の無い点を残さない。

### 8. The closing gate ／ 閉会ゲート（完了の定義）

**Principle.** A meeting is complete when its decisions have been applied to the real thing and confirmed there. Deciding them is not completion.

**In practice.**
- For each item, write the decision together with where it is applied (which procedure, job, checker, or document) and how the application is confirmed (what will be observed).
- Write "did" (the operation) and "is" (the observed state, with the time it was observed) separately. "I turned it off" is not "it is off."
- A decision counts as kept only once it is wired into the checker, gate, watcher, or template consulted at the point of action. A rule written in a document but not consulted at that point will be broken again, and the principal will have to correct the same thing twice.
- "Success" printed by a tool does not mean the effect has landed. Measure generation and ingestion separately.
- Never describe partial completion in words that sound like full completion. State what is done and what remains.

**From practice.** A tool reported "success" for loading material into a shared store, and the item was recorded as done. When the store itself was later queried, part of the material was not there: the tool had accepted the input, but the store had not taken it in. Generation and ingestion are now measured separately, and loading is closed only once the store returns the content.

**原則**：会議の完了は、決定が実物へ適用され、実物で確かめられた時点である。決めただけでは完了ではない。

**運用**：
- 議題ごとに、決定と、適用先（どの手順・ジョブ・検査器・文書か）と、確認の方法（何を観測するか）を対で書く。
- 「〜した（操作）」と「〜なっている（状態の実物と観測時刻）」を分けて書く。「切った」は「切れている」ではない。
- 決定は、行動の時点で参照される検査器・ゲート・見張り・雛形へ接続されて初めて守られたと扱う。文書に書いても判定点で参照されない決めはまた破られ、責任者に同じ訂正を二度させる。
- 道具が「成功」と表示しても、効果が着地したとは限らない。生成と取り込みは別々に測る。
- 一部が済んだだけの状態を、全体が終わったように聞こえる言い方で書かない。済んだ範囲と残りを分けて書く。

**実例**：共有の置き場へ資料を入れる道具が「成功」を返し、その件は済みとして記録された。後で置き場そのものを照会すると、資料の一部が無かった。道具は入力を受け付けていたが、置き場には取り込まれていなかった。以後、生成と取り込みを別々に測り、置き場から中身が返ることを確かめて初めて閉じる。

### 9. Catch what was missed ／ 見逃しの拾い

**Principle.** Meeting preparation includes the full diff of conversation history since the last meeting. A designated member lists, in a section of its own, anything that should have been put on the agenda, recorded, or applied but was not.

**In practice.**
- The section is always included. If nothing was found, it says "nothing missed" explicitly.
- Each point is checked against the primary material before it goes on the agenda.
- Look hardest at the principal's corrections and reprimands. They are the strongest evidence of what is actually failing, and a self-review that leaves them out does not measure what matters.

**原則**：会議の準備には、前回以降の会話履歴の差分を全て入れる。指名した職員が、議題化・記録・反映されるべきだったのに漏れていた点を、独立の節として挙げる。

**運用**：
- この節は省かない。該当が無い回も「見逃しなし」と明記する。
- 挙がった点は、一次資料で照合してから議題にする。
- 責任者の訂正と叱責を最も念入りに拾う。何が実際に失敗しているかの最も強い証拠であり、これを材料に入れない自己点検は肝心なものを測らない。

### 10. Do not stack meetings ／ 会議を重ねない

**Principle.** The next meeting does not open until the previous one has passed its closing gate. If it has not, the next meeting is postponed.

**In practice.**
- The reason: stacking new decisions on top of unapplied ones pulls the premises of the decisions away from the real state of things, and opens the door to double decisions and double application.
- Record the postponement. Finish the open items of the previous meeting first, then hold the meeting.
- Postponement does not mean skipping. A meeting held daily still takes place the same day (item 29).

**From practice.** A daily meeting was postponed because the previous one had not yet passed its closing gate, and its scheduled run was switched off. The stop was not put on the shelf, and nothing watched for the condition to resume. The meeting stayed stopped for many hours after the previous one had closed, until the principal noticed and asked for it to start. A postponement is now registered as a stop, with "previous meeting has passed its gate" as a resume condition a machine can judge, and a watcher on it (items 14, 29).

**原則**：前回の会議が閉会ゲートを満たすまで、次の会議を開かない。満たしていなければ次回は延期する。

**運用**：
- 理由：適用されていない決定の上に新しい決定を重ねると、決定の前提と実物がずれ、二重の決定と二重の適用の余地が生まれる。
- 延期は記録する。前回の未完了を先に仕上げてから開く。
- 延期は省略ではない。毎日開く会議は、その日のうちに開く（29）。

**実例**：前回が閉会ゲートを満たしていなかったため、毎日の会議を延期し、その定時の起動を切った。止めたことは棚に登録されず、再開の条件を見る見張りも無かった。前回が閉じた後も会議は何時間も止まったままで、責任者が気付いて起動を求めるまで動かなかった。以後、延期は停止として登録し、「前回が閉会ゲートを満たした」を機械で判定できる再開条件とし、見張りを付ける（14・29）。

---

## Part III. Delegation and stalls ／ 第3部 委嘱と停滞

### 11. Pair every delegation with a pickup ／ 委嘱には完了を拾う仕組みを対に置く

**Principle.** Every delegation is placed together with the mechanism that will catch its completion: a watcher, a deadline, and a landing check. The delegator stays responsible until the result reaches the requester.

**In practice.**
- At dispatch, register: the work key, the owner, the requester, the expected output (where it lands and in what form), a start deadline, and how landing will be checked.
- Judge landing by content, not by existence. Three checks: the completion marker is present, no known error text appears, and the opening is in the expected shape. A file that exists, or has a plausible size, proves nothing. Empty output and error output are not results.
- A remedy accepted in a meeting ("adopted in principle," "handed to another line") counts as delegated only once it is registered with an owner, a start deadline, and a means of checking. If it is not registered, it is new backlog.
- A delegation that has been stopped gets a watcher that checks its resume condition. Automatic resumption, through to delivery of the result, belongs to the same unit of work.

**原則**：全ての委嘱は、完了を拾う仕組み（見張り・期限・着地の確認）と対で置く。委嘱した側の追跡の責任は、結果が依頼者へ届くまで消えない。

**運用**：
- 投入の時に、作業キー・担い手・依頼者・期待する成果（着地先と形）・開始の期限・着地の確かめ方を登録する。
- 着地は存在ではなく中身で判定する。完了の印がある、既知のエラー文が無い、冒頭が期待する形である、の3点で見る。ファイルがある、それらしい大きさがある、は証拠にならない。無出力もエラー出力も成果ではない。
- 会議で受け入れた対処（「方向として採用」「別の系統へ回す」）は、担い手・開始の期限・確かめ方を登録して初めて委嘱したことになる。登録が無ければ積み残しの新規発生である。
- 止めた委嘱には、再開条件を見る見張りを付ける。自動で再開し、結果を届けるまでを一組とする。

### 12. A silent stall between stages is a violation ／ 工程間の無言の停滞は違反

**Principle.** In a chain, letting time pass while nobody picks up the start of the next stage is treated as a serious violation. Every chain has a watcher on the start of its next stage.

**In practice.**
- Each chain lists its stages, the owner of each handoff, and a start deadline for each handoff. Stalls happen at the seams, not inside the stages. A filled-in registration example: `reference/chain-registration.md`.
- The watcher judges by artifacts (whether the next stage's input or output exists, and when it was last modified), not by status text or self-report.
- Before adopting a watcher's rule, test it on its own: it must fire on a deliberately stalled state and stay silent on a state that is progressing.
- On detection, follow up until the next stage's start is confirmed in the artifact. Sending a notification does not resolve the stall.
- Silence known, harmless drift in the watcher itself (for example, a "valid from" field on the evidence it checks). Do not rely on people learning to ignore the noise.

**原則**：チェーンの工程の間で、次の工程の開始が拾われないまま時間が過ぎる状態を、重大な違反として扱う。各チェーンには次工程の開始を見る見張りを対で置く。

**運用**：
- チェーンごとに、工程、各受け渡しの担い手、各受け渡しの開始期限を書く。停滞は工程の中ではなく継ぎ目で起きる。登録の記入例は `reference/chain-registration.md`。
- 見張りは文面や申告ではなく実物（次工程の入力・出力の有無と更新時刻）で判定する。
- 見張りの判定式は、採用の前に単体で試す。わざと止めた状態で発火し、進んでいる状態で無音であること。
- 検出したら、次工程の開始を実物で確かめるまで追う。通知を出しただけでは解消ではない。
- 既知の無害なずれは、見張りの側で機械的に黙らせる（例：判定する証跡に「有効開始」の欄を持たせる）。人が雑音を無視することに頼らない。

### 13. A stall is measured against the requester's intent ／ 停滞の判定基準は依頼者の意図

**Principle.** Whether something has stalled is judged by what the requester intended and wants. If they asked for work around the clock, then any stretch without work is a stall. Internal reasons (no material, no owner assigned, budget exhausted) never make it "not a stall." Missing material is itself a stall in the stage that should produce the material.

**In practice.**
- Record the intent for each chain in the requester's own words, with when they said it, and derive the watcher's criteria from that.
- If the requester specified a frequency (daily, twice a day, continuously), implement it as an unattended job with a watcher on the time of the last success. Do not depend on someone's turn coming around; on a day the turn never comes, the work happens zero times.
- When the requester changes priorities or order, replace the watcher's inputs at once. A watcher running on the old yardstick will drive production against the new decision.

**原則**：停滞かどうかは、依頼者が何を意図し望んでいるかで判定する。24時間やれと言われたなら、24時間やらない状況は停滞である。内部の都合（材料が無い、担当未定、枠切れ）は停滞でない理由にならない。材料が無いことも、材料を作る工程の停滞である。

**運用**：
- チェーンごとの意図を、依頼者の言葉と発言の時刻付きで記録し、見張りの判定基準をそこから導く。
- 依頼者が頻度（毎日、1日2回、常時）を指定したら、無人のジョブにし、最終成功の時刻を見る見張りを付ける。人のターンが来ることに頼らない。ターンが来ない日、仕事は0回になる。
- 依頼者が優先や順序を改めたら、見張りの入力をすぐ差し替える。古い物差しで走る見張りは、新しい決定に反する生産を起こす。

### 14. Watch what was stopped until it restarts ／ 止めたものは再開まで見守る

**Principle.** Anything stopped (a dispatch, a held task, a disabled mechanism) gets a resume condition and a watcher at the moment it is stopped, and is followed until the restart is confirmed in the real thing. Separately, obsolete waits and records are judged and cleared every day.

**In practice.**
- A stop is real only once it is registered on the stop shelf with what was stopped, why, a resume condition a machine can judge, and the watcher that checks it. Watchers cannot see stops that are not on the shelf. This item defines the shelf. How it is kept apart from the waiting queue and shown on status boards is item 16. A filled-in example: `reference/stop-shelf.md`.
- Prefer automatic release once the condition holds. Release that only a human can perform leaves things stopped long after recovery.
- A daily sweep closes waits that are obsolete or expired and records that are no longer needed. Two kinds are never closed by the sweep: items where resuming versus closing changes real-world harm, and items whose basis cannot be verified.

**原則**：止めた投入・保持した作業・無効化した仕組みには、止めた時点で再開条件と見張りを対にし、再開が実物で確かめられるまで追う。あわせて、廃止・失効した待ちと不要になった記録は、毎日、自分で判定して閉じる。

**運用**：
- 止めたことになるのは、停止の棚に「何を・なぜ・機械で判定できる再開条件・見る見張り」を登録した時だけである。見張りは、棚に無い停止を見られない。棚の定義は本項で行う。待ち列との区別と表示は 16 で扱う。記入例は `reference/stop-shelf.md`。
- 条件が満たされたら自動で解除する形を優先する。人手でしか解除できない形は、回復の後も止まったままを生む。
- 毎日の掃除で、廃止・失効した待ちと不要な記録を閉じる。ただし、再開か閉鎖かで実害が変わるものと、根拠を確かめられないものは閉じない。

---

## Part IV. Priority and allocation ／ 第4部 優先順位と配分

This part assumes the mechanisms of **congestion-control** (the gate, work classes, and drain). ／ 本部は **congestion-control** の機構（ゲート・区分・ドレイン）を前提とする。

### 15. Priority tiers ／ 優先順位の区分

**Principle.** Work is sorted into tiers. Tier 1 is work the principal requested on the spot. Tier 2 is deliverables with a deadline. Tier 3 is background production and heavy periodic processing. A lower tier does not start while a higher tier has work waiting. Core work, meaning work whose stopping would stop everything, stays outside the queue.

**In practice.**
- Assign a tier by the nature of the work, not by how recent the request is or how close the deadline is. A misassigned tier repeats the same mistake at every release; background production placed in Tier 1 overtakes the principal's requests every time.
- After release, combine the tiers with a concurrency cap and re-evaluate each time work is let through. The mechanics belong to congestion-control.
- Governance work (meetings, incident response) is not pushed back for congestion except at the most severe level. Which work counts as governance is registered in advance, not claimed at the moment of dispatch.
- Review the log of actual start order to catch places where the tiers and reality disagree.

**原則**：仕事を区分に分ける。第1区分は責任者がその場で依頼した仕事、第2区分は期限のある納品物、第3区分は裏で回る継続生産と重い定期処理である。上位の区分に待ちがある間、下位は始めない。止めると全体が止まる核の仕事は、列の外に置く。

**運用**：
- 区分は依頼の新しさや締めの近さではなく、仕事の性質で割り当てる。割り当てを誤ると、解禁のたびに同じ取り違えを繰り返す。継続生産を第1区分に入れれば、責任者の依頼を追い越し続ける。
- 解禁の後は、同時本数の上限と、流すたびの再評価を組み合わせる。機構は congestion-control の範囲である。
- 統治系の仕事（会議・事故対応）は、最も重い段階を除いて混雑を理由に後ろへ回さない。どの仕事を統治系とするかは事前に登録し、投入の時点の自己申告では決めない。
- 実際の開始順の記録を点検し、区分と実態のずれを拾う。

### 16. Distinguish the waiting queue from the stop shelf ／ 待ち列と停止台帳の区別

**Principle.** Work that will flow once the gate opens (the waiting queue) and work that was deliberately stopped for a reason (the stop shelf) are kept separate, both in the ledgers and on the display. Opening the gate releases the queue, not the shelf. Shelved work resumes only when the condition it was stopped under is met.

**In practice.**
- Keep the two in separate records, or at least separate record types, with separate fields. The queue carries a tier, a deadline, and an expiry. The shelf carries the fields defined in item 14.
- Make the difference visible at a glance on any status board. When the two are mixed, the principal reads stopped work as "just waiting" and cannot tell what will happen on its own.

**原則**：ゲートが開けば流れる待ち（待ち列）と、理由があって意図的に止めた記録（停止台帳）を、台帳でも表示でも区別する。ゲートが開いて流れるのは待ち列であり、停止台帳の分ではない。停止台帳の分は、止めた時の条件が満たされて初めて再開する。

**運用**：
- 両者は別の記録か、少なくとも別の種別にし、欄も分ける。待ち列は区分・締め・失効を持つ。停止台帳の欄は 14 の定義による。
- 稼働の表示では、違いが一目で分かるようにする。混ぜると、責任者は止めたものを「待っているだけ」と読み、何が自然に動くのかを判断できない。

---

## Part V. Maintaining memory ／ 第5部 記憶の維持

### 17. Compress resident knowledge in four stages ／ 常駐知識の圧縮は4段で行う

**Principle.** When a member's resident knowledge grows too large, compress it in four stages, in this order:
1. From the full, pre-move knowledge, build a quiz of questions and answers and freeze it.
2. Build in the pull design (item 18): an index of the moved material and the triggers for consulting it.
3. Run the quiz and confirm a pass: a high rate of correct answers and no guessing mixed in.
4. Move the material out in stages.

**In practice.**
- Always keep a rollback path: a copy taken before the change, verified by hash.
- Write the quiz questions so they need the moved material, not just the part that stays resident. A quiz the resident part can answer on its own proves nothing about the pull design.
- Scheduling: do not put a heavy workload right after a move. Return to normal work only after the quiz has passed against the moved state.
- The move copies verbatim. Nothing is paraphrased on the way out, so nothing is lost.

**原則**：職員の常駐知識が肥大したら、圧縮は次の4段で、この順に行う。
1. 移設前の全量から検証用のクイズ（問いと答え）を作って凍結する。
2. 引く設計（18）を組み込む。移設分の索引と、どの場面で引くかの引き金である。
3. クイズを実測し、合格（高い正解率と推測の混入なし）を確かめる。
4. 段階的に移設する。

**運用**：
- 巻き戻しの経路を必ず残す。適用前の控えと、ハッシュでの照合である。
- クイズの問いは、常駐に残る部分だけでは答えられず移設分を要する形にする。常駐分だけで答えられるクイズは、引く設計の証明にならない。
- 移設の直後に山場の作業を置かない。移設後の状態でクイズに合格してから通常の仕事に戻す。
- 移設は逐語の写しで行う。外へ出す時に言い換えないので、情報は失われない。

### 18. The pull design: how moved knowledge is consulted ／ 引く設計（移設分の参照作法）

**Principle.** Moved knowledge comes with an index, one entry per block, giving the topic, the period covered, the location, and trigger keywords. When a trigger fires, the member does not answer from memory; it pulls the material first and then decides.

**In practice.**
- Triggers: being asked about a past state; being about to conclude that something is absent, not done, or unconfirmed; using a number from the past; handling the context of a person or organization; answering what state a piece of work is in; preparing meeting material.
- Fetch the current index each time, and confirm that any cached copy matches the index's hash before reusing it.
- For large material, search for headings, times, and identifiers first, then read only the relevant range.
- When citing pulled material, give the location (path, section or item, and a short hash) every time.
- Where the moved copy and the resident text disagree, the more recent one is the authority on current state, and the disagreement is reported. Moved copies do not change, so record closures in a separate, updated closure index rather than writing back into the copies.
- A negative conclusion states the range it searched. If the material cannot be pulled, do not fill the gap by guessing. Stop at "not checked against the moved material," and report what was needed, which routes were tried, and what each returned.

**原則**：移設した知識には、話題・期間・所在・引き金の語を持つ索引を、1塊1行で用意する。引き金に触れたら、記憶だけで答えず、実際に引いてから判断する。

**運用**：
- 引き金：過去の状態を問われた時、「無い・未実施・未確認」と結論する前、過去の数値を使う時、人物や組織の文脈を扱う時、用件の状態を答える時、会議の材料を作る時。
- 索引は毎回その時点のものを取り、手元の写しを使い回す時は索引のハッシュと一致することを確かめてからにする。
- 大きな資料は、見出し・時刻・識別子で先に検索し、該当範囲だけを読む。
- 引いた内容を使う時は、毎回所在（パス・節または項目・ハッシュの先頭）を添える。
- 移設した写しと常駐側が食い違えば、日付の新しい方を現在の状態の正とし、食い違いを報告する。写しは更新されないので、閉じた事実は写しへ書き戻さず、別に更新する閉じ印の索引へ記録する。
- 否定の結論には当たった範囲を書く。引けなかった時は推測で埋めず、「移設分は未照合」で止め、要った所在、試した経路と各応答を返す。

### 19. Resident entries hold only the rule and a pointer ／ 常駐へ書く項は「決めと参照だけ」

**Principle.** A new resident entry is written, from the start, as one or two sentences stating the rule plus a pointer to its authoritative source. Background, numbers, and examples belong in the source (daily logs, case folders, procedures), not in the resident text.

**In practice.**
- Periodic knowledge syncs carry decided rules only. Discussions that have not concluded stay out.
- Every line in a sync must cite where it came from (the heading and time of the log entry). A line with no source cannot be verified and is treated that way.
- When a rule is superseded, mark the old entry with what replaced it and when, rather than leaving two live versions side by side.
- When a sync touches an entry that still points to old locations, update that pointer then and there. Do not wait for a separate bulk rewrite.

**原則**：常駐知識へ新しい項を書く時は、書く時点から「決め1〜2文と正本への参照」の形に限る。経緯・数値・実例は正本（日次の記録・案件のフォルダ・手順書）に置き、常駐には置かない。

**運用**：
- 定期の知識同期で運ぶのは、決まった決めだけである。結論の出ていない議論は入れない。
- 同期の各行には出典（記録の見出しと時刻）を必須にする。出典の無い行は照合できない行として扱う。
- 決めが置き換わったら、古い項に「何に、いつ置き換わったか」を記し、生きた版を2つ並べない。
- 同期で触れた項に古い所在への参照が残っていれば、一括の書き換えを待たず、その場で直す。

### 20. A candidate ledger and approval rules for rewrites ／ 書き換え候補の台帳と承認要件

**Principle.** Proposed rewrites of resident knowledge are managed in a ledger that tracks each candidate through proposed, approved, applied, and verified. A detector for unrecorded rewrites is placed alongside it. Approval requirements depend on the kind of rewrite.

**In practice.**
- Ordinary candidates need the proposer's approval and a check against primary material.
- Deletions, moves (anything that removes information from the resident text), and structural reordering also require explicit prior approval from an approver independent of the line that drafted the rewrite.
- Run the unrecorded-rewrite detector on a schedule. A rewrite with no ledger entry is reported and either recorded after the fact or rolled back.

**原則**：常駐の書き換え候補は、候補・承認・適用・検証の状態を持つ台帳で管理し、無記録の書き換えを検出する仕組みを対に置く。承認要件は書き換えの種類で分ける。

**運用**：
- 通常の候補は、起案者の承認と一次資料との照合で足りる。
- 削除・移設（常駐から情報が消えるもの）と構造の並べ替えだけは、当該の起案系統とは独立した承認者による事前の明示の承認を必須とする。
- 無記録の書き換えの検出は定期で回す。台帳に無い書き換えは報告し、事後に記録するか巻き戻す。

---

## Part VI. Verification ／ 第6部 検証の作法

### 21. Check results against primary material before reporting ／ 成果は一次資料と照合してから報告する

**Principle.** Before a result from a subordinate or an automated process is reported, check it against primary material: that it exists, its size, and its contents. Nobody's result goes up on self-report alone.

**In practice.**
- Catch stalls and failures yourself first and fix them. Recover broken connections (for example, expired authentication) before reporting, and report the recovered state.
- Do not hand verification or debugging back to the principal. Deliver only finished work that has been fully checked against the real thing.
- When a check finds a mistake, also ask why the checker missed it. Add the missed type to the mistake ledger or, better, to a machine check.

**原則**：部下や自動処理の成果は、報告の前に一次資料（実在・大きさ・中身）と照合する。誰の成果も、自己申告のまま上へ出さない。

**運用**：
- 停滞と失敗は先に自分で拾って直す。認証切れのような接続の不具合は、復旧まで済ませてから、復旧後の状態を報告する。
- 検証やデバッグを責任者へ戻さない。実物で全件確かめた完成品だけを渡す。
- 照合で誤りが見つかったら、検査がなぜ見落としたかも問う。見落とした型を指摘ミス台帳へ、できれば機械の検査へ足す。

### 22. How to declare completion and how to state a negative ／ 完了の宣言と否定の結論の作法

**Principle.** Declare completion only after checking every item against the real thing. If only part was checked, state the scope. A negative conclusion ("none," "not done," "unconfirmed") states, in the same sentence, the range that was searched. If that range is insufficient, the conclusion is "not found within this range."

**In practice.**
- List the routes tried and the routes not yet tried. If untried routes remain, the conclusion stops at "not within the range checked." Ask the principal only for what structurally only they can do.
- Never close with "unknown" or "can't read it" until every route has been tried, and never fill the gap with a guess.
- Before stating a period or a number of days, compute the date difference and check it.
- Read times from live output together with their time zone, and display the zone. A value converted without reading its source zone or unit is a false report.
- When reporting a count, give the actual count and its source. A count of groups is not a count of events.
- When reporting an automatically fetched value, state where it came from and when it was fetched. If it was not confirmed on screen, say so.

**原則**：完了の宣言は、実物を全件確かめた後にだけ行う。一部しか確かめていなければ範囲を明示する。否定の結論（無い・未実施・未確認）には、当たった範囲を同じ文で書く。範囲が足りなければ「範囲内には無い」に留める。

**運用**：
- 試した経路と未試行の経路を並べる。未試行が残れば、結論は「確かめた範囲には無い」で止める。責任者に求めてよいのは、構造上本人にしかできない操作だけである。
- 経路を試し尽くす前に「不明」「読めない」で閉じない。推測で埋めることもしない。
- 期間・日数を出す前に、日付の差を計算して検算する。
- 時刻は実物の出力からタイムゾーンごと読み、表示にもゾーンを付ける。元のゾーンや単位を読まずに換算した値は誤報と同じである。
- 件数を出す時は、実数と出典を添える。群の数は件数ではない。
- 自動取得の値は、取得元と取得時刻を添えて書く。実画面で確かめていなければ、そう書く。

### 23. Protect changes to the machinery with regression tests ／ 仕組みの変更は回帰で守る

**Principle.** When the operating machinery changes (a gate, a watcher, a checker, any decision script), first confirm with a regression suite, in which every decided behavior is registered as a case, that existing behavior still holds. Only then put the change in.

**In practice.**
- Every decision that changes the machinery adds at least one case, so the suite grows with the decision record.
- When an existing case's expected value changes, record in a comment which decision changed it and when.
- Failures that already existed before the change are isolated by swapping in the pre-change copy and recorded separately, so they are not blamed on the new change.
- After a change lands, it stays "unverified" until its first real-world occurrence has been observed to behave as intended. A passing suite does not prove the change works in the field.

**原則**：運用の仕組み（ゲート・見張り・検査器などの判定台本）を変える時は、決定済みの振る舞いをケースとして登録した回帰の網で、従来の動作が壊れていないことを確かめてから入れる。

**運用**：
- 仕組みを変える決定には、少なくとも1件のケースを足す。網は決定の記録と一緒に育つ。
- 既存のケースの期待値を変える時は、どの決定でいつ変えたかを注記に残す。
- 変更の前から存在した失敗は、変更前の控えとの差し替えで切り分け、別に記録する。新しい変更のせいにしない。
- 入れた後、最初の実地の回で意図どおりに動いたことを観測するまでは「未検証」と書く。網の通過は実地で効くことの証明ではない。

---

## Part VII. Instructions to subordinates ／ 第7部 部下への指示

### 24. Self-contained instructions: an eleven-item template ／ 前提を落とさない完結した指示（雛形11項目）

**Principle.** An instruction to a member without memory must be complete on its own. Use this eleven-item checklist:

1. **Purpose and context.** Why the work exists and where it fits.
2. **The actual material.** Give it at a location the receiver can open, and note anything outdated or incomplete.
3. **Settled decisions and the requester's intent.** Rewrite them on the assumption that the receiver knows nothing.
4. **Scope.** State what is out of scope and which operations are forbidden.
5. **Constraints.** The limits the work must stay within: deadline, budget or usage cap, style and format rules to follow, and anything already settled that must not change.
6. **Output format.** Give names in their final form.
7. **Verification criteria and the completion condition.**
8. **What to do when unsure.** When to stop, what the receiver may decide alone, and what to ask back about.
9. **Re-read before sending.**
10. **Execution environment.** Assume only the tools and routes the receiver can actually use.
11. **Expiry of premises.** How to re-check premises, and what to do on finding one stale: stop and report.

**In practice.**
- Not dropping premises matters more than keeping it short. When in doubt, include it.
- Make the template a gate. If any item is missing, do not dispatch; add the missing item to the instruction first. A template that is merely recommended gets skipped exactly when people are busy.
- Pair every instruction with a check of the result against primary material (item 21). Quality going out and verification coming back always travel together.
- Where the receiver can open the material itself, give its location rather than pasting the contents. The receiver should read what it can reach, and report back on anything it could not reach and by which route it tried.
- A filled-in example of all eleven items: `reference/instruction-example.md`.

**原則**：記憶を持たない職員への指示は、指示文だけで完結させる。雛形は次の11項目のチェックリストとする。

1. **目的と文脈**：なぜその仕事があり、全体のどこに当たるか。
2. **材料の実物**：受け手が開ける所在で渡し、古い点・不完全な点も注記する。
3. **確定済みの決定と依頼者の意図**：受け手が何も知らない前提で書き直す。
4. **作業の範囲**：対象外と、してはいけない操作を明記する。
5. **制約**：仕事が守るべき枠。締め、予算や使用量の上限、従うべき文体・書式の決まり、既に確定していて変えてはならないもの。
6. **出力の形式**：名前は確定形で示す。
7. **検証の基準と完了条件**。
8. **迷った時の扱い**：止まる条件、自分で決めてよい範囲、聞き返してほしい範囲。
9. **送る前の読み直し**。
10. **実行環境の制約**：受け手が実際に使える道具と経路だけを前提にする。
11. **前提の失効への備え**：前提の再確認の手順と、失効に気付いたら止まって報告する扱い。

**運用**：
- 短さより前提を落とさないことを優先する。迷ったら入れる側に倒す。
- 雛形を関門にする。1項目でも欠けたら投入せず、欠けた項目を指示文へ足してから出す。推奨に留めた雛形は、忙しい時ほど飛ばされる。
- 指示には、戻りを一次資料で照合すること（21）を常に組にする。出す時の質と、戻りの検証は対である。
- 受け手が自分で開ける材料は、中身を貼らず所在で渡す。受け手は届く範囲を自分で読み、届かなかったものは所在と試した経路を添えて返す。
- 11項目を全て埋めた記入例は `reference/instruction-example.md`。

---

## Part VIII. Ledgers ／ 第8部 記録の台帳類

### 25. The decision ledger ／ 決定台帳

**Principle.** A meeting decision is not treated as recorded until it is entered in the ledger, one decision per line.

**In practice.**
- Each line holds: the decision, who decided it, when, the owner, the deadline, where it is applied (required), the verification evidence, when it was verified, and the supersession links (supersedes / superseded by). Header row and one example line: `reference/decision-ledger.md`.
- When a decision has been checked, fill in its evidence on the spot. Do not leave it for later.
- The ledger feeds the closing gate (item 8): an item with an empty application target or empty evidence is open.
- Make the yardstick for completion match the definition of closing. An item closed as "registered with an owner and a deadline" is not counted as incomplete before its deadline arrives.

**原則**：会議の決定は、1件1行の台帳へ記入するまで、記録を閉じたものとして扱わない。

**運用**：
- 各行は、決定・決めた者・日時・担い手・期限・適用先（必須）・検証の証跡・検証日時・上書きの関係（何を置き換え、何に置き換えられたか）を持つ。見出し行と記入例1行は `reference/decision-ledger.md`。
- 照合が済んだ決定は、その場で証跡を埋める。後回しにしない。
- 台帳は閉会ゲート（8）の材料になる。適用先か証跡が空の行は未完了である。
- 完了の判定の物差しと、閉じ方の定義を揃える。「担い手と期限つきで登録」として閉じた件を、期限より前に未完了と数えない。

### 26. The cost ledger ／ コストの台帳

**Principle.** Keep a ledger with one entry per delegation, and use it as measured evidence for judging operational changes.

**In practice.**
- Each entry records: the key, the tier, tokens used (or, where tokens are unavailable, a substitute measure, marked as a substitute and with the reason), elapsed time, the congestion level at the time, and how many times and how much knowledge material was consulted.
- Never invent values. Distinguish "empty because the data does not exist" from "empty because it was not collected," and record which.
- Automate collection with an idempotent script, so running it twice does no harm, and build the run into the regular meeting procedure.
- Judge changes (a new template, a compression, a tier change) by comparing before and after in this ledger, not by impression.

**原則**：委嘱1件ごとに記帳する台帳を持ち、運用の変更を実測で評価する材料にする。

**運用**：
- 各行は、キー・区分・トークン（取れない時は代替の物差しと、代替であることと理由の区別）・所要時間・その時の混雑の段階・知識を参照した回数と量を持つ。
- 値を捏造しない。「記録が存在しないので空」と「集めていないので空」を区別して残す。
- 記帳は冪等な（2回走らせても害の無い）収集台本で自動化し、定例の会議の手順へ組み込む。
- 変更（新しい雛形・圧縮・区分の変更）の良し悪しは、印象ではなくこの台帳の前後比較で判定する。

### 27. The asset ledger and drift detection ／ 資産台帳とずれの検出

**Principle.** Register every operational script, job, and ledger in an asset ledger, and run a script on a schedule that detects drift between the ledger and reality.

**In practice.**
- Typical drift: something running that is not registered, a registered item whose caller no longer exists, and a registered item that no longer exists.
- Record where each asset delivers its output only when that is backed by the real thing. Leave it blank rather than guess.
- Fix drift in the same cycle it is found. Left in place, drift becomes the cause of a watcher passing when it should fail, because watchers only check what the ledger tells them exists.
- New jobs are registered when they are created, and retired jobs are removed when they are retired, as part of the same change.

**原則**：運用の台本・ジョブ・台帳を資産台帳に登録し、台帳と実物のずれを検出する台本を定例で回す。

**運用**：
- 典型的なずれは、未登録の実物、呼び出し元の消えた登録、実物の無い登録である。
- 出力の届け先は、実物の裏付けがある時だけ記入する。推測で埋めず空のまま残す。
- ずれは見つかった回に直す。放置すると、見張りが落ちるべき時に通る原因になる。見張りは台帳が在ると言うものしか見ないからである。
- 新設のジョブは新設と同じ変更で登録し、廃止のジョブは廃止と同じ変更で外す。

---

## Part IX. Usage management ／ 第9部 使用量の管理

This part assumes a service whose usage allowance is divided into periods and resets at the end of each period.

本部は、使用枠が周期で区切られ、周期ごとにリセットされるサービス形態を前提とする。

### 28. Pace management ／ 使用量のペース管理

**Principle.** Look at each member's usage as a pace ratio: the share of the budget used, divided by the share of the budget period elapsed. Use it to decide whether a member is over or under.

**In practice.**
- Under pace: give that member the next piece of real work. Paid capacity left unused is waste.
- Over pace: rebalance before the limit hits, by moving work to another member or adjusting intervals.
- Do not hide early-period slack. Withholding judgment until a large share of the period has passed conceals unused capacity in the first half. Set the threshold for flagging a member as under pace low enough to catch it.
- Build the pace review into the routine check. When nothing is over or under, say so explicitly; silence is not a report.
- Find out where the consumption comes from (your own dispatches versus the member's own scheduled activity) before acting on an overage. Until then, treat it as a hypothesis.
- An instruction to "use everything" means maximizing utilization within the caps, not going beyond them (see congestion-control).

**原則**：各職員の使用量を、枠の経過割合に対する使用率の比（ペース比）で見て、過不足を判定する。

**運用**：
- 余っている職員には次の実務を投入する。払った枠を使わないことは無駄である。
- 超過している職員は、上限に達する前に、別の職員への振り分けか間隔の調整で均す。
- 前半の余りを隠さない。期間の大半が過ぎるまで判定を保留すると、前半の余剰が見えなくなる。余剰候補とする閾値は、それを拾える低さに置く。
- ペースの評価は定例点検に組み込む。過不足が無い時もその旨を明記する。無言は報告ではない。
- 超過に手を打つ前に、消費の出所（こちらの投入か、その職員自身の定期の動きか）を切り分ける。それまでは見立てとして扱う。
- 「使い切れ」の指示は、上限の内側で稼働率を最大にする意味である（congestion-control 参照）。

### 29. Resume at the reset ／ リセットを待って再開する段取り

**Principle.** When a member hits its usage limit, find out when the limit resets and, right then, arrange for the stopped work to restart immediately after the reset, for example with a one-time wake-up. Do not leave it until the next routine patrol.

**In practice.**
- Read the reset time from the actual source, with its time zone, and record where it came from (item 22).
- Work that runs daily as a rule, such as meetings, is not pushed to the next day when the budget runs out. Wait for the reset and complete it the same day.
- The one-time wake-up is itself a delegation, so it is paired with a pickup (item 11): confirm that the restarted work actually landed.
- A stopped meeting with no resume watcher is the typical failure here; see the example under item 10.

**原則**：使用量の上限に達したら、リセットの時刻を把握し、その場で、リセット直後に止まった仕事を再開させる段取り（単発の起こし直し等）を組む。次の定点巡回まで放置しない。

**運用**：
- リセットの時刻は実物からタイムゾーンごと読み、出所を記録する（22）。
- 会議のように毎日行うのが原則のものは、枠が尽きても翌日へ回さない。リセットを待って、その日のうちに完了させる。
- 単発の起こし直しも委嘱の一つであり、完了を拾う仕組みと対にする（11）。再開した仕事が実際に着地したことを確かめる。
- 再開の見張りの無いまま止まった会議が、ここでの典型的な失敗である。10 の実例を参照。

---

## Adoption order ／ 導入の順序

1. **Roles and the principal boundary (items 1–4).** Write down roles, supervision channels, and what goes to the principal.
2. **Delegation pickup and the decision ledger (items 11, 25).** From the first day, nothing is dispatched without a pickup and nothing is decided without a ledger line.
3. **The meeting with a closing gate (items 5–10).** Start a daily meeting whose completion condition is applied-and-confirmed.
4. **Stall watchers and the stop shelf (items 12–14, 16).** Add these once chains exist. Test each watcher on a stalled state and a progressing state before trusting it.
5. **The instruction template and verification (items 21–24).** Make the template a gate, not a recommendation.
6. **Ledgers for cost, assets, and pace (items 26–28).** Add them once there is enough activity for measurement to beat impression.
7. **Memory maintenance (items 17–20).** Apply it when resident knowledge starts to crowd out working context, and never compress without the quiz and a rollback path.

1. **役割と責任者への区分（1〜4）**：役割・監督の場・責任者へ回すものを文書にする。
2. **委嘱の拾いと決定台帳（11・25）**：初日から、拾いの無い投入をせず、台帳の行の無い決定をしない。
3. **閉会ゲートつきの会議（5〜10）**：完了条件を「適用して確かめた」とする毎日の会議を始める。
4. **停滞の見張りと停止の棚（12〜14・16）**：チェーンができたら置く。止めた状態と進んでいる状態で試してから信じる。
5. **指示の雛形と検証（21〜24）**：雛形は推奨ではなく関門にする。
6. **コスト・資産・ペースの台帳（26〜28）**：実測が印象に勝つだけの稼働量が出たら置く。
7. **記憶の維持（17〜20）**：常駐知識が作業の文脈を圧迫し始めたら適用する。クイズと巻き戻しの経路なしに圧縮しない。

### Scaling down ／ 小規模での軽量形

With only a few members, the containers can be lighter. The rules stay the same.
- The routine check may be folded into the meeting. Run the pace, stall, and carry-over review as the meeting's first agenda item instead of as a separate cycle.
- The ledgers (decisions, stop shelf, chains, cost, assets) may live in a single file, with a type column on each record.
- Supervision channels may be merged, provided that each report still names the line of work it belongs to.
- Two things are never dropped, at any scale: pairing every delegation with a pickup and a landing check (item 11), and checking results against primary material before reporting (item 21).

職員が少ない組織では、入れ物を軽くしてよい。決めそのものは変えない。
- 定例点検は会議へ統合してよい。ペース・停滞・持ち越しの点検を、別の周期にせず会議の最初の議題として行う。
- 台帳類（決定・停止の棚・チェーン・コスト・資産）は1ファイルに寄せてよい。各記録に種別の欄を持たせる。
- 監督の場はまとめてよい。ただし、各報告にどの業務系統の件かを必ず書く。
- どの規模でも落とせない核は2つある。委嘱には完了の拾いと着地の確認を対に置くこと（11）と、成果を報告の前に一次資料と照合すること（21）である。

## Out of scope ／ 扱わないもの

- Host congestion mechanics (levels, caps, automatic release, drain): see **congestion-control**.
- Credentials, connection details, and how to choose specific tools or vendors.
- Domain-specific practice (legal, medical, sales, and so on). This method organizes the work; it does not supply the expertise.

- 基盤の混雑の機構（段階・上限・自動解除・ドレイン）は **congestion-control** を参照。
- 認証情報、接続の詳細、特定の道具や提供元の選び方。
- 分野固有の実務（法務・医療・営業など）。本手法は仕事を組織するものであり、専門知識そのものは提供しない。

## Reviewing the method itself ／ 手法自体の見直し

Apply the closing review (item 7) to this method as a whole every so often. Ask whether each rule is still wired into a checker or a procedure, whether the principal is still correcting the same things, and whether any watcher or ledger has gone unread. Rules that are no longer consulted should be either re-wired or retired. Retire them with a recorded reason; do not let them linger as text nobody acts on.

時々、本手法の全体に閉会前の検討（7）を当てる。各決めがまだ検査器や手順に接続されているか、責任者が同じ訂正を繰り返していないか、読まれなくなった見張りや台帳が無いかを問う。参照されなくなった決めは、接続し直すか、理由を記録して退役させる。誰も従わない文として残さない。
