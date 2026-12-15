# Separating Roles, Channels, and Human Boundaries ／ 役割の分離・監督の場・責任者へ回す判断の区分

> **Standalone how-to unit (`drdaip-ai-leadership`, items 1, 3, 4)** — Apply this unit on its own without adopting the rest of the method. Applies regardless of OS or agent runtime. (Terms: *principal* = human owner, *member* = AI staff, *front desk* = the member facing the principal, which may also verify; full glossary in [`SKILL.md`](../../SKILL.md).)
> **独立した how_to 単位（`drdaip-ai-leadership`、項目 1・3・4）** — 他の単位や全体の仕組みを導入せず、この単位だけで適用できる。OS・実行環境を問わない（用語：責任者＝人間、職員＝AI、窓口＝責任者に応対する職員（検証を兼ねることがある）。全用語は [`SKILL.md`](../../SKILL.md) を参照）。

---

## Problem you are facing ／ 直面する課題

- **Blurred boundaries & prompt-only guardrails:** The same agent drafts and approves work; the human-facing desk takes on heavy drafting and slows its responses; several agents apply opposite changes to the same shared object; or an unattended job crosses into sensitive operations because the boundary exists only as prose in a prompt.
- **Flooded top channel:** Progress reports for individual workstreams keep flowing into the principal's main channel — often simply because that was where a task was promised — until the human stops reading and cross-cutting issues get buried.
- **Decision bottlenecks:** Team-decidable questions are parked as "awaiting the human's judgment," or agents ask scattered questions whose answers are already sitting in logs or messages.

- **役割の混濁とプロンプト頼みの境界**：同じAIが起案と合格判定を兼ねる、窓口が長文起案を抱えて応答が遅くなる、複数のAIが同じ共有対象へ逆向きの変更を当てる、プロンプトにしか書かれていない禁止境界を無人ジョブが踏み越える。
- **上位の場の氾濫**：個別の業務系統の進捗や完了報告が「約束した会話だから」という理由で責任者の上位の場へ流れ続け、肝心な横断事項が埋もれる。
- **人間待ちの滞留**：チームで決められる件まで「責任者の判断待ち」に溜まり、記録を見れば分かることまで人間へ聞き返す。

---

## Solution ／ 解決（どうするか）

### 1. Separate the roles ／ 役割の分離

**Principle.** Separate production (drafting, information gathering) from verification, keep supervision of each line apart from the member doing that line's work, and keep long or heavy work off the principal-facing desk. The ability to write something and the authority to pass it never sit in the same member. Depending on team size, verification may be a dedicated role or carried by the front desk, provided the front desk did not draft the work it verifies.

**In practice.**
- Define each role in writing: what it produces, what it checks, which tools and permissions it has, and which operations it must never perform. A role that exists only in conversation drifts.
- Write each agent's scope and the actions it is allowed to take before building it. A boundary that exists only inside a prompt is not a boundary; enforce it in tools and permissions. Validate every schema that agents exchange at both ends, on sending and on receiving. Carry one trace ID through every agent that touches a piece of work. In production, avoid designs in which agents negotiate directly with one another.
- Assign roles by strength (long-form drafting, wide search, screen-heavy browser work, cheap bulk first passes) and by budget. Move heavy work off the member whose budget is scarcest. With fewer members, combine roles that do not conflict (such as gathering and drafting), but keep production and verification apart.
- Route each kind of work to the member that does it best, by default and at any hour, within two limits that take precedence: heavy work stays off the front desk and off the member whose budget is scarcest. A member that keeps such work for itself records one line saying why (for example, the work needs material that may not leave the organization).
- Keep the front desk fast. It answers the principal and, where the team has given it verification, verifies work it did not draft. It does not take on long drafting. Its speed of response to the principal is a requirement of the role, not a side effect.
- Irreversible or outward-facing acts (sending, filing, publishing, signing, paying) stay with the principal unless delegated explicitly for that one occasion. Staff prepare the work and wait. A permission granted once does not carry over to the next occasion.
- When the lineup changes, update the written roles the same day. That includes channels that will no longer be read, so nobody keeps writing into a dead address.
- Name one actor for each shared object (a file, a record, a setting, a queue item). Where several members may act on the same object and none is named, they make opposite changes to it, each correct by its own reading.
- Give members working toward a common outcome a designated leader and a written order of priorities. Before a member commits an action that depends on what the others are doing, it stops until it has read their latest messages.
- When one member orchestrates others, it keeps decomposition, specification, dispatch, acceptance checks on each worker's output, and merging for itself, and sends heavy work to workers running in the background. The merged result is work the orchestrator produced, so a member other than the orchestrator verifies it before it passes. Stop work one worker at a time, and read each worker's state from the ledger, not from its own report.

**原則**：作成（起案・情報収集）と検証を分け、各系統の監督をその系統の作業を担う職員から切り離し、長く重い作業を責任者への窓口から外す。書く力と合格にする権限を、同じ職員に同居させない。組織の規模に応じて、検証は専任としても窓口が兼ねてもよい。ただし、窓口は自分が起案したものを検証しない。

**運用**：
- 役割は文書で定める。何を作り、何を確かめ、どの道具と権限を持ち、どの操作を決してしないか。会話の中にしか無い役割はずれていく。
- 各エージェントの範囲と許される動作は、作る前に書く。プロンプトの中にしか無い境界は、境界ではない。道具と権限の側で効かせる。エージェント間で受け渡すスキーマは、送る側と受ける側の両端で検証する。1つの仕事に触れる全てのエージェントに、同じ追跡の識別子を通す。本番では、エージェント同士が直接交渉する形を避ける。
- 役割は得意（長文の起案、広域の調査、画面操作の多い作業、安価な大量の一次作業）と予算で割り当てる。重い作業は、予算の最も乏しい職員から外す。職員が少ない時は、ぶつからない役割（情報収集と起案など）を束ねてよいが、作成と検証は分けたままにする。
- 仕事の種類ごとに、最も得意な職員へ回すことを既定とし、時刻を問わない。ただし、重い作業を窓口と予算の最も乏しい職員から外すことを、この既定より優先する。自分で抱える職員は、その理由（例：外へ出せない材料が要る）を1行残す。
- 窓口は速さを保つ。責任者への回答に徹し、検証を受け持つ構成では自分が起案していないものを検証する。長文の起案は抱えない。責任者への応答の速さは、役割の要件であって副産物ではない。
- 取り返しのつかない行為と外へ出る行為（送信・提出・公開・署名・支払い）は、その回限りの明示の委任が無い限り責任者に残す。職員は準備して待つ。一度の許可は次回へ持ち越さない。
- 布陣が変わったら、その日のうちに役割の文書を直す。読まれなくなった宛先も明記し、誰も死んだ宛先へ書き続けないようにする。
- 共有の対象（ファイル・記録・設定・待ち列の項目）ごとに、手を下す者を1人決める。複数の職員が同じ対象に触れうるのに誰も指名されていないと、それぞれが自分の読みでは正しい逆向きの変更を当てる。
- 共通の成果に向けて働く職員の群れには、指定の取りまとめ役と、明文の優先順位を置く。他の職員の動きに依存する行為を確定する前に、職員は相手の最新のメッセージを読むまで止まる。
- 1人の職員が他の職員を取りまとめる時は、分解・仕様・発送・各作業役の成果の受け入れ確認・統合を自分に残し、重い作業は裏で動く作業役へ出す。統合した成果は取りまとめ役自身が作ったものなので、合格にする前に取りまとめ役以外の職員が検証する。止める時は作業役ごとに止め、各作業役の状態は、本人の申告ではなく台帳で見る。

### 3. Separate the supervision channels ／ 監督の分離

**Principle.** Each member, or each line of work, has its own supervision channel, and reports about it go there. Only matters that span several lines, or that have no channel of their own, go to the top channel.

**In practice.**
- Pick a report's destination by the line of work it belongs to. It does not matter which conversation the instruction arrived in, or where the promise was made.
- Keep a register of channels and their purposes. Before sending, check the exact destination identifier (such as a channel ID, thread URL, or file path) against the register; never infer it from a display name, a variable name, or a configuration field name.
- Protect the top channel. If it fills up with per-line progress, the principal stops reading it, and the cross-cutting matters get lost in the noise.

**原則**：職員ごと、または業務系統ごとに監督の場を分け、報告はその場へ寄せる。上位の場へ出すのは、複数の系統にまたがる事項と、専用の場が無い事項だけにする。

**運用**：
- 報告の出し先は、その件が属する業務系統で決める。指示を受けた会話や、約束した会話では決めない。
- 監督の場の一覧を、目的付きで台帳にしておく。送る前に、宛先の正確な識別子（場のID・スレッドのURL・ファイルのパスなど）を台帳と突き合わせる。表示名・変数名・設定の欄の名前から推し量らない。
- 上位の場を守る。系統ごとの進捗で埋まると責任者が読まなくなり、横断の事項が埋もれる。

### 4. Define what goes to the principal ／ 責任者へ回す判断の区分

**Principle.** Draw the line in advance between the decisions that go to the human and the decisions the team makes. Do not park team-decidable items as "awaiting the principal."

**In practice.**
- What goes to the principal: actions that structurally only they can perform (their signature, their device, their identity), irreversible or outward-facing acts (sending, filing, publishing, signing, paying — which stay with the principal unless explicitly delegated for that single occasion, per item 1), commitments of money, reputation, or relationships beyond an agreed envelope, and matters they have explicitly kept for themselves.
- Everything else — within the envelope the principal has delegated and outside the principal-reserved items above — is decided by the team. The team records its reasons and reports the outcome.
- Write the boundary into the meeting procedure so that every agenda item is classified before it is discussed.
- Humans and agents work at different speeds. Separate the lines that may run fast from the lines that are deliberately slowed until a human has looked. Every line has a way to stop it, a named owner who resolves its exceptions, and enough friction to keep one mistake from spreading before anyone sees it. Where an agent watches other agents, a human checks the watching agent in turn.
- Set the level of authority process by process, on a scale that runs from "inform" to "act autonomously," with steps in between (for example, propose and wait, or act and report). This autonomy scale applies only to reversible internal work within the delegated envelope and does not include irreversible or outward-facing acts (sending, filing, publishing, signing, paying); those acts cannot be raised to standing autonomous execution and remain at "prepare and wait" unless explicitly delegated for that single occasion (with no carryover, per item 1). Raise an eligible process to the next step only on measured rates of errors and exceptions, not on impression or a run of good days. Back the scale with a register of agents and the step each holds, a complete record of what each did, and sampling audits.
- Make every check on the boundary of delegated authority answer in three states: allowed, refused, or cannot tell. Refused stops the action at once. Cannot tell changes nothing: it raises the question to the level above and stops there, rather than guessing in either direction. When parallel branches of delegated work merge, the merged work carries only the authority that every branch had (the intersection, which is the strictest side), never the union. After a tree of delegated runs has completed, audit that the quantities used by the leaves (money, calls, writes) add up to no more than the limit given at the root. These checks govern authority. Whether there is capacity to start now is a separate decision (G1, [`reference/gate-minimum.md`](../gate-minimum.md)).
- Before a question goes to the principal, check that it carries three things: what matter it concerns, what the answer will change, and why this person in particular must decide it. A question missing any of the three is not sent; it is rewritten, or the team settles it. Internal isolation work and technical consistency between the team's own records are never placed among the items awaiting the principal's decision. A question that names only a ledger entry or an internal label does not reach the principal.
- When the team does ask, it asks once, in a single table: background, why now, options, and a recommendation. Anything the record already answers (messages, email, files, logs, calendar) is never asked. Give context with each question, not bare dates or file names.

**原則**：人間へ回す判断と、チームで決める判断の境界を先に決める。チームで決められる件を「判断待ち」に置かない。

**運用**：
- 責任者へ回すのは、構造上本人にしかできない操作（本人の署名・端末・本人確認）、取り返しのつかない行為・外へ出る行為（送信・提出・公開・署名・支払い。項目1のとおり、その回限りの明示の委任が無い限り責任者に残す）、取り決めた範囲を超えて金銭・評判・関係を約する事項、本人が自分に留保すると明示した事項である。
- それ以外の、上記の責任者留保事項を除き責任者が委ねた範囲の内側の事項はチームが決め、理由を記録し、結果を報告する。
- 境界は会議の手順に書き込み、各議題を議論の前に仕分ける。
- 人とエージェントは速度が違う。速く回してよい系統と、人が見るまで意図して遅くする系統を分ける。どの系統にも、止める仕組み、例外を解く担当（名指し）、間違いが誰かの目に触れる前に広がるのを防ぐ摩擦を置く。エージェントが他のエージェントを見張る所では、その見張り役のエージェントを、さらに人が見る段を置く。
- 権限の段は、工程ごとに決める。段は「知らせる」から「自律して行う」まであり、その間にも段を置く（例：提案して待つ、行ってから報告する）。この自律の段が及ぶのは、委ねた範囲の内側にある可逆な内部工程に限られ、取り返しのつかない行為・外へ出る行為（送信・提出・公開・署名・支払い）は含まない。これらの行為は恒常的な自律実行へ段上げせず、項目1のとおり、その回限りの明示の委任が無い限り「準備して待つ」に留める（一度の許可は次回へ持ち越さない）。段上げの対象となる工程で段を上げる条件は、印象や好調の続いた日数ではなく、測った誤りと例外の率とする。段の裏付けには、エージェントとその段の登録簿、各エージェントが行ったことの全記録、抜き取りの監査を置く。
- 委ねた権限の境界の判定は、許可・拒否・判断不能の三状態で答えさせる。拒否は、その場で止める。判断不能は、何も変えずに上位へ問いを上げ、そこで止める。どちらかへ推測で倒さない。並列の枝が合流した仕事が引き継ぐ権限は、全ての枝が持っていた権限（共通部分、つまり最も厳しい側）だけであり、和にはしない。委嘱の実行の木が完了したら、葉が使った量（金額・呼び出し・書き込み）の合計が、根に与えた上限を超えていないかを監査する。これらは権限の判定である。いま始める容量があるかは、別の判定である（G1、[`reference/gate-minimum.md`](../gate-minimum.md)）。
- 責任者へ問いを出す前に、問いが3つを備えているかを確かめる。何の件か、答えで何が変わるか、なぜその人でなければ決められないか、である。1つでも欠けた問いは出さず、書き直すか、チームで決める。内部の切り分けや、チーム自身の記録どうしの技術的な整合を、責任者の判断待ちに載せない。台帳の項目名や内部の符丁だけを名指しした問いは、責任者に届かない。
- 聞く時は1回で、背景・今聞く理由・選択肢・推奨を1つの表にまとめる。記録（メッセージ・メール・ファイル・ログ・予定表）で分かることは聞かない。日付やファイル名だけを並べず、文脈を添える。

---

## Why it works (Evidence from practice) ／ なぜ効くか（実地の裏付け）

- **Item 1 — From practice (prompt-only boundaries fail):** An unattended job that sent approved messages was meant to use one fixed browser connection, but that rule existed only as prose in the job's instructions, and the job handed the step to a general browser agent in natural language. On one run it tried to open the mail service in a browser it was not permitted to use, and a sign-in approval request appeared on the principal's device. The principal declined it, and nothing was sent. The job was then bound to named scripts (the sending script refuses anything that is not a draft), natural-language browser delegation was forbidden for it, and the general rule became: no unattended job may reach a sensitive domain through natural-language browser delegation.
- **Item 1 — External experimental evidence (leader & read-before-commit):** In outside experiments where each user had an agent of their own, the group did worse than a single agent handling everyone's work, and it collapsed without communication. A designated leader and explicit priorities closed the gap, and making an agent stop until it had read the others' messages before committing saved more failures than retrying after they occurred. *Evidence status: reported in outside experiments; no citation given.* **Autonomy scale, fast/slow lines, schema validation, trace IDs — Evidence status:** *No standalone `From practice` incident is cited; adopted from published design patterns for multi-agent operation.*
- **Item 3 — From practice (promise location ≠ report destination):** Progress reports for a line of work that had its own channel kept flowing into the top channel. Later the same night, the final report of a large batch was also relayed to the top channel, because that was where the batch had been promised. The principal asked whether that report belonged there. Destinations are now chosen by the line of work, and a promise made in one conversation is not a reason to report in that conversation.
- **Item 4 — From practice (returning over-escalated items):** A review of the staffing lineup split its open points into those the team could settle and seven marked "needs the principal's judgment." The principal sent all seven back, because they lay inside the envelope already delegated. The team decided them at the next meeting; for example, spare capacity with no verification behind it would be left unused, and a move to metered billing would be judged again only after its unit cost had been measured.
- **Item 4 — Evidence status (three things a question must carry):** *The over-escalation incident supports sending back team-decidable items. It does not record the three-part check, or the ban on raising a bare ledger entry or internal label. That check was added on design grounds.*
- **Three-state boundary — Evidence status:** *No standalone `From practice` incident is cited; adopted from published design patterns for delegated agent authority.*

- **項目1・実例（プロンプトだけの境界は破られる）**：承認済みのメッセージを送る無人のジョブは、決まった1つのブラウザ接続だけを使う決めだった。しかし、その決めはジョブの本文に文章として書かれているだけで、ジョブは手順を汎用のブラウザ操作役へ自然文で委ねていた。ある回、使ってはならない別のブラウザでメールのサービスを開こうとし、責任者の端末にサインインの承認の要求が出た。責任者が拒否し、送信は起きなかった。以後、このジョブは名指しした台本だけを使う（送信の台本は、下書きでないものの送信を拒否する）。このジョブでは自然文によるブラウザの委嘱を禁じた。一般則として、機微な領域へ自然文のブラウザ委嘱で届く無人のジョブを置かない。
- **項目1・外部実験の裏付け（取りまとめ役と確定前の連絡確認）**：利用者ごとにエージェントを置いた外部の実験では、群れの結果は1つのエージェントが全員の分を扱うより悪く、通信が無いと崩壊した。指定の取りまとめ役と明文の優先順位が差を埋めた。確定の前に相手のメッセージを読むまで止める方が、失敗の後にやり直すより多くの失敗を救った。*裏付けの扱い：外部の実験で報告された内容であり、出典は示していない。* **権限の段・速い系統と遅い系統・スキーマ検証・追跡の識別子・裏付けの扱い**：*引用できる単独の実例記録は無い。複数エージェントの運用について公開されている設計の型から採った。*
- **項目3・実例（約束した会話と報告先の混同）**：専用の場がある業務系統の進捗が、上位の場へ流れ続けた。同じ夜には、大きな一括作業の最終報告も、その作業を約束したのが上位の場だったという理由で上位の場へ中継された。責任者は「それは上位の場へ飛ばすべき報告か」と問うた。以後、出し先は業務系統で決める。ある会話で約束したことは、その会話へ報告する理由にならない。
- **項目4・実例（委任済みの判断を人間へ戻しすぎた例）**：布陣の点検で、未決の点をチームで決められるものと、「責任者の判断が要る」とした7件に分けた。責任者は、7件とも既に委ねた範囲の内側にあるとして、全件をチームへ戻した。チームは次の会議で全件を決めた。例えば、検証の手当ての無い余りの枠は使わずに捨てる、従量課金への移行は単価を実測してから改めて判断する、などである。
- **項目4・根拠の状態（問いが備える3つ）**：*判断を戻した実例が支えているのは、チームで決められる件を戻すことである。3つの備えと、台帳の項目名や内部の符丁だけを上げない手続きは、その実例に無い。この確認は設計上の理由で足した。*
- **三状態の境界・裏付けの扱い**：*引用できる単独の実例記録は無い。エージェントへの権限委譲について公開されている設計の型から採った。*

---

## Ready-to-use templates & related pointers (optional) ／ 任意で使える雛形・関連参照

- Channel register example (as part of lightweight single-file ledger): [`reference/single-file-ledger.md`](../single-file-ledger.md) (`type: channel`)
- Independent verification after separating production: [`verification-and-reporting.md`](verification-and-reporting.md)
