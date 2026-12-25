# "Done" that was never checked ／ 確かめていない「完了」

**Symptom: an agent said "done", but the result is wrong or missing.**

**症状：AI が「終わった」と言ったのに、できていない・中身が違う。**

Minimum steps (any AI, no install):

1. Add one standing rule to your agents' instructions: right before reporting "done" or "none", inspect the primary artifact itself, and state what was checked, when, and over what scope.
2. On the next completed task, check that the report names the source it checked, with the time and the scope.
3. Leave everything else for later; cross-family review and ledgers can wait until this one check is routine.

The unit behind this rule: [`reference/howto/verification-and-reporting.md`](reference/howto/verification-and-reporting.md) (item 22: the method numbers its rules 1–29 across all units, and this rule is the section headed "22." in that unit)

Two ways to start: the steps above add the rule by hand. [Try in 1 minute](#try-in-1-minute-any-ai-chat-no-install--まず-1-分で試すどの-ai-チャットでも導入不要) below instead has an AI chat find the unit that matches a complaint of your own. Either one is enough to begin.

最小手順（どの AI でも・導入不要）：

1. エージェントへの常設の指示に、1規則だけ足す。「済み」「無い」と報告する直前に一次資料の実物を見て、確かめた物・時刻・範囲を添える。
2. 次の完了報告1件で、確かめた出典が時刻と範囲つきで書かれているかを見る。
3. ほかは後回しでよい。別の系統による点検や台帳は、この1点が定着してからにする。

この規則の元になる単位：[`reference/howto/verification-and-reporting.md`](reference/howto/verification-and-reporting.md)（項目22。項目は全単位を通した1〜29の決めの番号で、この規則はその単位の「22.」の見出しの節である）

始め方は2つある。上の手順は、規則を手で1つ足す。下の[まず 1 分で試す](#try-in-1-minute-any-ai-chat-no-install--まず-1-分で試すどの-ai-チャットでも導入不要)は、自分の不満に合う単位を AI チャットに探させる。どちらか1つで始められる。

## Other symptoms: open one file ／ ほかの症状：開くのは1ファイル

- Delegated tasks lose their premises or vanish: [`reference/howto/self-contained-delegation.md`](reference/howto/self-contained-delegation.md) (or copy [`reference/instruction-example.md`](reference/instruction-example.md) into your next delegation)
- You keep repeating the same correction: [`reference/howto/failure-collection-and-review.md`](reference/howto/failure-collection-and-review.md)
- Multi-stage work stalls silently between stages: [`reference/howto/stalls-and-chains.md`](reference/howto/stalls-and-chains.md)
- Small team: use the single-file ledger [`reference/single-file-ledger.md`](reference/single-file-ledger.md) instead of separate ledgers.
- The full list of signals is in [`SKILL.md`](SKILL.md) ("Signal index"; Japanese: [`SKILL.ja.md`](SKILL.ja.md)).

- 委嘱で前提が落ちる・任せた仕事が消える：[`reference/howto/self-contained-delegation.md`](reference/howto/self-contained-delegation.md)（または [`reference/instruction-example.md`](reference/instruction-example.md) を次の委嘱1件に写す）
- 同じ指摘を何度も繰り返している：[`reference/howto/failure-collection-and-review.md`](reference/howto/failure-collection-and-review.md)
- 工程の継ぎ目で仕事が無言で止まる：[`reference/howto/stalls-and-chains.md`](reference/howto/stalls-and-chains.md)
- 小規模チーム：台帳を分けず、1ファイル統合台帳 [`reference/single-file-ledger.md`](reference/single-file-ledger.md) だけを使う。
- 合図の全体は [`SKILL.md`](SKILL.md) の「Signal index」（日本語は [`SKILL.ja.md`](SKILL.ja.md)）にある。

## Before / After (from practice, anonymized) ／ 導入前後（実例から・匿名化）

- **Before:** Asked for a short reminder of the principal's open tasks, the front desk listed items from memory and earlier summaries without checking each source. Several had already been settled elsewhere: a reply had been sent, a matter had been closed by an earlier decision, a meeting date had been fixed. The principal noted that the same warning had already been given in many channels. In a week of recorded failures, the principal, not the team, had been the first to notice most of them.
- **After (1 unit: [`verification-and-reporting.md`](reference/howto/verification-and-reporting.md), item 22):** Every such list is now rebuilt from its sources at the moment it is sent, with the source and time on each line. The yardstick is the one the same unit gives: who notices a failure first, the principal or the team (item 21).
- **Before（導入前）**：責任者の未済のタスクを短く知らせるよう求められた窓口が、各件の正本に当たらず、記憶と過去の要約から並べた。そのうち複数は、別の場で既に片付いていた。返信は送信済み、件は以前の決定で決着済み、打合せの日時は確定済みだった。責任者は、同じ注意を多くの場で繰り返してきたと指摘した。失敗を記録したある1週間では、その大半を、チームではなく責任者が最初に見つけていた。
- **After（1 単位：[`verification-and-reporting.md`](reference/howto/verification-and-reporting.md)、項目22）**：この種の一覧は、出すその時に正本から組み直し、各行に出典と時刻を付ける。物差しは同じ単位にあるとおり、失敗を最初に見つけるのが責任者かチームか、である（項目21）。

## Try in 1 minute (any AI chat, no install) ／ まず 1 分で試す（どの AI チャットでも・導入不要）

To keep a local copy for an agent that can read files, run `git clone https://github.com/m15079hn/drdaip-ai-leadership.git` (optional; the steps below need no download).

ファイルを読めるエージェントに手元の写しを渡す時は `git clone https://github.com/m15079hn/drdaip-ai-leadership.git` で取得する（任意。下の手順には取得は要らない）。

1. Paste this repository URL (`https://github.com/m15079hn/drdaip-ai-leadership`) or [`SKILL.md`](SKILL.md) into any AI chat (Claude, ChatGPT, Codex, Copilot, Cursor, Grok, etc.).
If your chat cannot open links: (1) open https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/SKILL.md in a browser and paste its text (or, if it is too long, only the `Signal index` section); (2) identify the matching unit file name(s) from that index, one at a time if there are several; (3) open `https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/reference/howto/<unit-filename>` in a browser and paste that unit's text as well.
2. Tell your AI one real complaint you have had (for example, *"You said it was done but it wasn't"* or *"I keep repeating the same instruction"*) and ask: **"Look up only the one matching how-to unit in this skill, propose one structural fix for my workflow, and wait for my approval before applying it."**
3. No installation, no Linux, and no framework adoption required.

**What a good reply looks like** (for the complaint *"You said it was done but it wasn't"*): the reply names one unit, `reference/howto/verification-and-reporting.md` (item 22); it restates that unit's three-line Minimum start; it proposes one change to your workflow, for example a standing rule that every "done" report names what was checked, when, and over what scope; and it asks for your approval before anything is applied. If the reply lists several units or applies changes without asking, it did not follow the request.

<!-- -->

1. このリポジトリの URL（`https://github.com/m15079hn/drdaip-ai-leadership`）または [`SKILL.md`](SKILL.md)（日本語全文は [`SKILL.ja.md`](SKILL.ja.md)）を、普段の AI チャット（Claude・ChatGPT・Codex・Copilot・Cursor・Grok 等）へ貼る。
チャットがリンクを開けない時は、(1) [https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/SKILL.md](https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/SKILL.md)（日本語は [https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/SKILL.ja.md](https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/SKILL.ja.md)）をブラウザで開いて本文（長すぎる時は「合図で引く索引」／英語側では `Signal index` の部分）を貼り、(2) その索引から該当する単位ファイル名（複数あれば1つずつ）を特定し、(3) `https://raw.githubusercontent.com/m15079hn/drdaip-ai-leadership/main/reference/howto/<単位ファイル名>` をブラウザで開いて該当単位の本文も貼る。
2. 実際に起きた不満を 1 つ伝え（例：「終わったと言ったのにできていない」「同じ指摘を何度もしている」）、「**このスキルから該当する how_to 単位を 1 つだけ開き、仕組みの直し方を 1 点提案して。適用前に必ず私の承認を取って**」と頼む。
3. インストールも、Linux も、全体導入も不要である。

**良い返答の例**（不満が「終わったと言ったのにできていない」の場合）：返答は単位を1つ、`reference/howto/verification-and-reporting.md`（項目22）と名指しする。その単位の3行の最小形を言い直す。仕事の回し方の直しを1点、例えば「『済み』の報告には、確かめた物・時刻・範囲を必ず添える」という常設の規則を提案する。適用の前に承認を求める。単位を幾つも並べたり、尋ねずに変更を加えたりした返答は、頼んだとおりに動いていない。

## About this pack: The Dr.daiP Method for AI Leadership ／ このパックについて：Dr.daiP 流 AI リーダーシップ

**A how-to reference skill for solving multi-agent organizational failures one problem at a time — without adopting a whole framework.**

**複数のAIを使う現場で直面する組織上の課題を、全体導入を前提とせず1場面ずつ摘んで突破するためのエージェント向け how_to 参照スキル。**

Written in the portable `SKILL.md` format, so any agent runtime that reads that format (such as Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Grok, or custom agent harnesses) can load the index and pull only the single reference unit it needs. Nothing here depends on a specific OS, model, vendor, or tool. Canonical repository: [m15079hn/drdaip-ai-leadership](https://github.com/m15079hn/drdaip-ai-leadership)

持ち運びのできる `SKILL.md` 形式で書いてあり、この形式を読めるエージェント基盤（Claude Code・OpenAI Codex・GitHub Copilot・Cursor・Grok や独自のエージェント基盤など）ならどれでも、索引を読み込んで必要な参照単位だけを引ける。特定の OS・モデル・提供元・道具には依存しない。正本リポジトリ：[m15079hn/drdaip-ai-leadership](https://github.com/m15079hn/drdaip-ai-leadership)

**About the name.** "Dr.daiP" is the author's public name, used on X as [@drdaip](https://x.com/drdaip).

**名前について**：「Dr.daiP」は作者の対外の名であり、X の [@drdaip](https://x.com/drdaip) として発信している。

## Why it is built this way ／ なぜこの形か

- **One unit, not the whole method.** Most teams already have a way of working, and replacing it to adopt a method usually costs more than the problem it solves. These patterns came out of one team's daily work, and each unit states the problem, a three-line minimum start, and the evidence behind it, so you can try one, measure it, and keep the rest of your setup as it is.
- **Four functions, used only to sort.** Before a safeguard (a checker, watcher, gate, ledger, or rule) is added, this method asks which of four functions it serves, borrowed from an immune system: keeping known errors out, turning failures into mechanisms, catching staleness and stalls while they are small, and keeping the safeguards themselves from becoming the noise. Each function has its own yardstick ([evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)). The analogy is a sorting aid, not a claim that the two work alike.
- **Lenses from disciplines that examine people and organizations.** Besides the immune-system sorting above, many rules here were shaped by lenses from medicine, law, and the social sciences: counting failures the way epidemiology counts cases, fixing incidents in the system rather than in a person's carefulness, and weighing claims the way evidence is weighed. The table in [Lenses behind the rules](#lenses-behind-the-rules--規則の背後にある視点) below names each lens and the rule where it shows up, so you can check the connection in the text itself. As with the immune frame, these are lenses, not evidence that the rules work; the evidence is in each unit's "Why it works".
- **Every rule says where it came from.** Where a rule came from a recorded failure, the unit gives the anonymized account ("From practice"); where it rests on design reasoning without a standalone incident, the unit says so ("Evidence status"). Where an outside report could not be traced to a specific publication, the unit marks it "source not identified" and does not treat it as a basis for a rule. How the claims were checked is in [VERIFICATION.md](VERIFICATION.md). The requests we make of agent platforms are recorded in the sister skill's [FIELD_REPORT.md](https://github.com/m15079hn/congestion-control/blob/main/FIELD_REPORT.md).

- **全体ではなく、1単位から。** たいていのチームには既に自分の仕事の回し方があり、手法を入れるために作り替えると、解きたい問題より高くつく。これらの型は1つのチームの日々の実務から生まれた。各単位には課題・3行の最小形・裏付けを書き、1つ試して測り、残りの構成はそのままにできる形にした。
- **4つの働きは、仕分けのためだけに使う。** 本手法では、歯止め（検査器・見張り・ゲート・台帳・決め）を足す前に、免疫に倣った4つの働きのどれを担うかを言う。既知のエラー源を入れない、失敗を仕組みに変える、停滞と陳腐化を小さいうちに拾う、歯止めそのものを雑音にしない、の4つである。働きごとに物差しを置いている（[evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)）。比喩は仕分けの補助であり、両者が同じに働くという主張ではない。
- **人と組織を診る学問の視点を借りている。** 上の免疫による仕分けのほかにも、多くの決めは医学・法学・社会科学の視点で形づくられている。失敗を疫学が症例を数えるように数えること、事故を個人の注意ではなく仕組みの側で直すこと、主張を証拠の評価のように量ることである。下の「[規則の背後にある視点](#lenses-behind-the-rules--規則の背後にある視点)」の表に、視点ごとにそれが現れる決めの所在を挙げた。つながりは本文そのもので確かめられる。免疫の枠組みと同じく、これは視点であって、決めが効くことの証拠ではない。裏付けは各単位の「なぜ効くか」にある。
- **どの決めも、出どころを書いてある。** 記録した失敗から来た決めには、匿名化した実例（「実例」）を添えた。単独の実例が無く設計上の理由に基づく決めには、その旨（「根拠の状態」）を書いた。出典を辿れなかった外部の報告に触れる箇所は「出典を特定できていない」と明記し、決めの根拠にはしない。主張の確かめ方は [VERIFICATION.md](VERIFICATION.md) にある。エージェント基盤への要請は、姉妹スキルの [FIELD_REPORT.md](https://github.com/m15079hn/congestion-control/blob/main/FIELD_REPORT.md) に記録している。

## What this is and how to use it ／ これは何か・どう使うか

**Changes:** revisions are recorded in the [commit history](https://github.com/m15079hn/drdaip-ai-leadership/commits).

**変更の記録**：改訂は[コミット履歴](https://github.com/m15079hn/drdaip-ai-leadership/commits)に記録している。

**Latest version:** the main branch is always the latest. Tagged releases are snapshots and may be older; what changed since a release is visible in the commit history.

**最新版**：常に main ブランチが最新である。タグ付きのリリースはその時点の写しで、main より古いことがある。以後の変更はコミット履歴で確かめられる。

**Language note:** here the English `SKILL.md` is authoritative and `SKILL.ja.md` is the full Japanese edition, split out so that the auto-loaded `SKILL.md` does not carry a full side-by-side translation. The sister skill `congestion-control` runs the other way: a single, mainly Japanese `SKILL.md` with an English summary at the top of each unit.

**言語についての注記**：本スキルは英語の `SKILL.md` を正文とし、日本語の全文を `SKILL.ja.md` に分けている。自動で読み込まれる `SKILL.md` に全文の対訳を抱えさせないためである。姉妹スキル `congestion-control` は向きが逆で、日本語が主体の `SKILL.md` 1つにまとめ、各単位の冒頭に英語の要約を置いている。

Once several AI agents do real work together, the bottleneck moves from individual model capability to the organization around them: who drafts and who verifies, how instructions avoid dropping premises, how stalls get caught, how decisions actually land, how resident memory stays accurate, and how usage is paced.

**You do not need to adopt this whole method.** This pack is structured as a **how-to reference**:

1. **[SKILL.md](SKILL.md)** is the **troubleshooting index** (the English core; full Japanese edition in [SKILL.ja.md](SKILL.ja.md)).
2. Each file in **`reference/howto/`** is a **problem-solving unit you can start from on its own**, written in four parts: **Problem you are facing → Minimum start (do only this today, 3 lines) → Solution → Why it works (evidence from practice)**.
3. Each file directly under **`reference/`** is a **ready-to-use template or ledger**, named for what it holds (for example, `decision-ledger.md`), that you can copy selectively without changing your existing workflow.

*Honest scope note:* This skill teaches that prose-only rules are broken unless wired into a check or gate, yet ships no runnable scripts so it stays OS- and runtime-agnostic (the only code is one short example check, printed in [`reference/report-check.md`](reference/report-check.md) for you to copy and adapt). It provides designs and decision patterns; adopters build mechanical checks starting from each unit's 3-line minimum start (see the "Honest note" section in [`SKILL.md`](SKILL.md)). For a working Linux + Python reference implementation of mechanical enforcement, see the sister skill [`congestion-control`](https://github.com/m15079hn/congestion-control).

複数のAIが実務で連携するようになると、ボトルネックは個々のモデルの能力ではなく、AIを取り巻く組織の側（誰が起案し誰が検証するか、前提を落とさない指示、停滞の検知、決定の着地、常駐知識の鮮度、使用ペースの管理）に移る。**本手法の全体を導入する必要はない。** 本パックは **how_to 参照型** として構成してある。

1. **[SKILL.md](SKILL.md)** は **困りごとの索引（核・英語正文）** である（日本語全文は [SKILL.ja.md](SKILL.ja.md) へ分離）。
2. **`reference/howto/`** の各ファイルは、**「直面する課題 → 最小形（今日これだけやる・3行） → 解決 → なぜ効くか（実地の裏付け）」** の4部で書いた **1つから使い始められる解決単位** である。
3. **`reference/`** 直下の各ファイルは、中身をそのまま名前にした **雛形と台帳**（例：`decision-ledger.md`）であり、既存の構成を壊さず必要なものだけ写して使える。

*コード非同梱についての正直な注記*：本スキルは「文章だけの規則は守られない」と説きつつも、OS・基盤非依存を保つため実行コードは同梱していない（コードは、写して手直しするための短い点検の例を [`reference/report-check.md`](reference/report-check.md) に1つ載せているだけである）。当方は設計と判断の型を提供し、機械の点検は導入側が各単位の3行の最小形から作る形である（詳細は [`SKILL.md`](SKILL.md) の「Honest note」節／日本語は [`SKILL.ja.md`](SKILL.ja.md) の「正直な位置づけ」節）。動く参照実装の実例は姉妹スキル [`congestion-control`](https://github.com/m15079hn/congestion-control) に同梱している。

## Contents ／ 収録物

### Core ／ 核
- [SKILL.md](SKILL.md) — Authoritative English troubleshooting index (core): partial-use guide, trigger/recovery/usage contract, five threads, four AI-specific differences, honest note, terms, signal index, troubleshooting index, link to the sister skill's index, template index, and scope boundaries. ／ 英語正文の困りごとの索引（核）：部分利用の前提、引き金・復帰手順・使い方の型、5つの筋、AI組織固有の4点、正直な位置づけ、用語、合図索引、困りごと索引、姉妹スキルの索引への導線、雛形一覧、位置づけと対象外。
- [SKILL.ja.md](SKILL.ja.md) — Full Japanese companion edition of `SKILL.md` (the English `SKILL.md` is authoritative; YAML frontmatter is omitted so agent runtimes auto-load only `SKILL.md`). ／ `SKILL.md` の日本語全文版（正文は英語の `SKILL.md`。エージェント基盤が `SKILL.md` のみを自動読み込みするよう YAML frontmatter は非同梱）。

### Verification record ／ 検証の記録
- [VERIFICATION.md](VERIFICATION.md) — How the claims in this skill have been checked: the independent review chain, reader-persona measurements, the per-change review procedure, and known limits. ／ 本スキルの主張の確かめ方：独立点検の連鎖、読み手ペルソナによる測定、変更ごとの点検の手順、限界。

### How-to units (`reference/howto/`) ／ how_to 単位（全14件）
Each unit can be opened on its own and follows **Problem → Minimum start (3 lines) → Solution → Why it works (evidence from practice)**, linking to other units where rules depend on them. ／ 各単位は1つから開いて使い始められ、**課題 → 最小形（今日これだけやる・3行） → 解決 → なぜ効くか（実地の裏付け）** の4部で書いてある（決めが他の単位に依る所ではリンクで結ぶ）。

Sizes: the number after each unit is the size of the whole file (1 KB = 1,000 bytes). In every unit, the part from the top down to the end of "Minimum start" is about 3.5–4.8 KB, and that part is enough for a first try. ／ 大きさ：各単位の後ろの数値はファイル全体の大きさである（1KB＝1,000バイト）。どの単位も、先頭から「最小形」の終わりまでは約3.5〜4.8KBで、初めて試すにはそこまでで足りる。

- [role-and-boundary.md](reference/howto/role-and-boundary.md) (52.6 KB) — Role separation, supervision channels, and human-decision boundaries (items 1, 3, 4). ／ 役割の分離・監督の場・責任者へ回す判断の区分（1・3・4）。
- [verification-and-reporting.md](reference/howto/verification-and-reporting.md) (68.7 KB) — Independent verification by model family, primary-material checks, and scoped reporting (items 2, 21, 22). ／ モデル系統別の独立検証・一次資料照合・範囲つき完了/否定報告（2・21・22）。
- [self-contained-delegation.md](reference/howto/self-contained-delegation.md) (70.5 KB) — Eleven-item instruction gate, pickup pairing, and content-based landing checks (items 11, 24). ／ 11項目指示関門・委嘱の拾い・中身による着地判定（11・24）。
- [stalls-and-chains.md](reference/howto/stalls-and-chains.md) (30.7 KB) — Catching silent stalls between stages against the requester's intent (items 12, 13). ／ 工程間の無言の停滞の検知と依頼者の意図基準（12・13）。
- [stop-shelf-and-queue.md](reference/howto/stop-shelf-and-queue.md) (24.3 KB) — Stop shelf with resume conditions, kept separate from the waiting queue (items 14, 16). ／ 再開条件つき停止の棚と待ち列の分離（14・16）。
- [priority-and-gate-contract.md](reference/howto/priority-and-gate-contract.md) (15.9 KB) — Priority tiers and the minimal contract for any concurrency gate (item 15). ／ 優先順位の区分とゲートの最小契約（15）。
- [meetings-and-closing-gate.md](reference/howto/meetings-and-closing-gate.md) (67.8 KB) — Deciding in the meeting, closing gate, decision ledger, and not stacking meetings (items 5, 6, 8, 10, 25). ／ その回での決定・閉会ゲート・決定台帳・会議を重ねない規律（5・6・8・10・25）。
- [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) (36.8 KB) — Missed-items sweep, full failure collection, and pre-closing review (items 7, 9). ／ 見逃しの拾い・失敗の全件収集・閉会前の検討（7・9）。
- [resident-knowledge-maintenance.md](reference/howto/resident-knowledge-maintenance.md) (52.3 KB) — Four-stage compression with frozen quiz, pull index, rule+pointer entries, and rewrite approval (items 17–20). ／ 4段圧縮と凍結クイズ・引く設計・決めと参照だけ・書き換え承認（17〜20）。
- [machinery-regression.md](reference/howto/machinery-regression.md) (16.0 KB) — Regression suites for gates/watchers/checkers and pre-run principle checks for new routes (item 23). ／ 運用の仕組みの回帰網と新経路の事前照合（23）。
- [cost-and-asset-tracking.md](reference/howto/cost-and-asset-tracking.md) (17.7 KB) — Per-delegation cost ledger and asset ledger with drift detection (items 26, 27). ／ 委嘱ごとのコスト台帳と資産台帳・ずれの検出（26・27）。
- [usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) (56.7 KB) — Pace management by billing model, shared-pool norms, and resuming after rate/usage limits (items 28, 29). ／ 課金形態別ペース管理・共有枠の規範・上限からの再開段取り（28・29）。
- [execution-profiles-and-scaling.md](reference/howto/execution-profiles-and-scaling.md) (31.6 KB) — Adapting recurring elements to local/server/cloud profiles, adoption order, and scaling down. ／ 実行の場所（A/B/C）への読み替え・導入の順序・小規模での軽量形。
- [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) (55.8 KB) — Closing the failure-to-skill loop and retiring unconsulted rules. ／ 手法を育てる循環と手法自体の見直し・退役。

### Ready-to-use templates and ledgers (`reference/`) ／ すぐ使える雛形と台帳（全11件）
All timestamps and values are placeholders. ／ 時刻と数値は全て差し込み口である。

- [decision-ledger.md](reference/decision-ledger.md) — Decision ledger header row, example line, and fixed status values (items 8, 25). ／ 決定台帳の見出し行・記入例1行・状態の値（8・25）。
- [stop-shelf.md](reference/stop-shelf.md) — Stop shelf example entry (items 14, 16, 28, 29). ／ 停止の棚の記入例1件（14・16・28・29）。
- [chain-registration.md](reference/chain-registration.md) — Chain registration example (items 12, 13). ／ チェーン登録の記入例1件（12・13）。
- [instruction-example.md](reference/instruction-example.md) — Eleven-item instruction template, filled in (item 24). ／ 11項目の指示の雛形の記入済み例（24）。
- [cost-ledger.md](reference/cost-ledger.md) — Cost ledger header row, worked examples, and empty-field vocabulary (items 26, 28). ／ コストの台帳の見出し行・記入例・空欄理由の語彙（26・28）。
- [asset-ledger.md](reference/asset-ledger.md) — Asset ledger header row, worked examples, and drift-types table (item 27). ／ 資産台帳の見出し行・記入例・ずれの型一覧（27）。
- [mistake-ledger.md](reference/mistake-ledger.md) — Mistake ledger example entry (items 2, 7, 21). ／ 指摘ミス台帳の記入例1件（2・7・21）。
- [single-file-ledger.md](reference/single-file-ledger.md) — All ledgers in one file for small teams (unit section: Scaling down in `execution-profiles-and-scaling.md`). ／ 小規模向けの1ファイル統合台帳（単位内節：小規模での軽量形）。
- [compression-quiz.md](reference/compression-quiz.md) — Compression quiz scoring, pass line, and three sample questions (items 17, 18). ／ 圧縮のクイズの採点・合格ライン・問いの例3問（17・18）。
- [gate-minimum.md](reference/gate-minimum.md) — Minimum requirements assumed of any gate (items 11–16, 22, 23, 26, 28, 29). ／ 本スキルがゲートに求める最小限（11〜16・22・23・26・28・29）。
- [report-check.md](reference/report-check.md) — Three-line footer for completion reports (what was checked, when, scope) and a short example check to copy and adapt (items 21, 22). ／ 完了報告の末尾3行（確かめた物・時刻・範囲）と、写して手直しするための短い点検の例（21・22）。

## Lenses behind the rules ／ 規則の背後にある視点

| Lens | How it shows up in the rules | Where to check |
|---|---|---|
| Epidemiology: counting cases | Failures are counted per occurrence, and a later failure of the same job is recorded as "recurrence +1" rather than dropped as a duplicate. A countermeasure counts as finished only when the measured recurrence count shows the failure has stopped. Whether the team catches its own failures is read as a ratio: how many of the recorded failures the principal noticed first. | [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) "Collect every failure, every time"; [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) "Say what a new safeguard does: four functions" (Learned defense); [verification-and-reporting.md](reference/howto/verification-and-reporting.md) "Why it works", item 21 |
| Screening and follow-up | One finding triggers a search of everything with the same structure: a principle learned in one area is carried to every area with the same shape, and when a decision is replaced, every body that may quote it is searched for stale copies. Usage is judged by a pace ratio (share of budget used ÷ share of period elapsed), an observed-to-expected comparison. | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) "Reviewing the method itself" and "The loop that grows the method"; [usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) item 28 |
| Dose and response | Too little restraint and too much restraint are counted as two separate failures, each with its own indicator, and read together. Pace is corrected in both directions: under pace on a resetting fixed allowance, queued work is given; over pace, load is rebalanced before the limit hits (and when the primary bucket is tight while another has room, a warning is issued together with a disposition record). | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) "Say what a new safeguard does: four functions" (last bullet); [usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) item 28 |
| Patient safety and human factors | A failure is answered with a structural change, not "I will be more careful." A reply to a correction is complete only when the cause is fixed (while still recording the failure on the failure list) or the failure is registered so that it reaches the next meeting. Leaks into published material are prevented by structure (an allow-list and an identifier scan that stop the upload), not by care. | [SKILL.md](SKILL.md) "2. Recovery procedure ...", step 4; [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) "Collect every failure, every time"; [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) "The loop that grows the method" |
| Rules of evidence | Results are checked against primary material, not self-report. A negative conclusion states the range searched in the same sentence. A measurement outranks a display, and identity is decided by content (for example, a hash), not by a matching name. | [verification-and-reporting.md](reference/howto/verification-and-reporting.md) items 21 and 22 |
| Legislative intent | A rule is something to re-examine before something to obey: whoever cites it holds both its current text and the harm it exists to prevent. A new rule names the failure it answers and why existing rules do not cover it, and records the condition for retiring it. A stall is judged against what the requester intended, not against internal excuses or what a stage happens to produce. | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) "Reviewing the method itself"; [stalls-and-chains.md](reference/howto/stalls-and-chains.md) item 13 |
| Organization theory | The ways an AI team differs from a human organization are stated: independent opinions are counted by model family, knowledge exists only in context, capacity is budgeted, and discussion does not deepen with time. A standing research angle compares human meetings sliding into deference with AI members sliding into agreement. The effect of adding members is measured separately from the effect of letting them communicate. | [SKILL.md](SKILL.md) "Five threads and four AI-specific differences"; [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) "Collect every failure, every time" (outside sources); [verification-and-reporting.md](reference/howto/verification-and-reporting.md) item 21 |
| Translation | A person's complaint is first translated into a symptom, and only then matched to a fix. The fix is presented at the level of the person who raised it. | [SKILL.md](SKILL.md) "2. Recovery procedure ...", step 2; "Signal index" (Symptom translation column); "3. Usage model ..." |
| Source criticism | Every rule states where it came from (an anonymized account from practice, or an explicit evidence status). Outside sources are graded by strength. A classic is cited with the location of its original text, not only a retelling. A report that cannot be traced is marked "source not identified" and is not used as a basis for a rule. | Each unit's "Why it works"; [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md) "Collect every failure, every time" (outside sources); [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md) "Why it works" (Evidence status) |

| 視点 | 決めでの現れ | 確かめる所在 |
|---|---|---|
| 疫学：症例を数える | 失敗は発生の回ごとに数え、同じジョブの後続の失敗は重複として落とさず「再発+1」として記帳する。対策は、再発の数を測って止まったと確かめた時点で初めて完了とする。チームが自分の失敗を拾えているかは、記録した失敗のうち責任者が最初に見つけた割合で読む。 | [failure-collection-and-review.md](reference/howto/failure-collection-and-review.md)「失敗の全件を毎回集める」、[evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)「新しい失敗防止の仕組みは働きを先に言う（4つの働き）」（獲得免疫）、[verification-and-reporting.md](reference/howto/verification-and-reporting.md)「なぜ効くか」の項目21 |
| 検診と精検 | 1件の所見から、同じ構造のもの全てを当たる。ある領域で得た原則は構造の合う全ての領域へ広げ、決めを置き換えた時は、それを引いていそうな全ての本文から古い写しを探す。使用量は、使った予算の割合を期間の経過の割合で割ったペース比で見る。観察値を期待値と比べる形である。 | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)「手法自体の見直し」「手法を育てる循環」、[usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) 項目28 |
| 用量と反応 | 抑えの不足と抑えの過剰を、それぞれ専用の指標を持つ別々の故障として数え、並べて読む。ペースは両方向に直す。周期リセットの定額枠で下回れば待ちの仕事を渡し、上回れば上限前に振り分けや範囲の絞り込みで均す（主バケットだけが逼迫し別のバケットに余りがある時は、警告を出して処分の記録と対にする）。 | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)「新しい失敗防止の仕組みは働きを先に言う（4つの働き）」の末尾、[usage-pacing-and-limits.md](reference/howto/usage-pacing-and-limits.md) 項目28 |
| 医療安全とヒューマンファクター | 失敗には「次は気をつける」ではなく仕組みの変更で応える。訂正への応答は、原因を直す（その場合も失敗の一覧には残す）か、失敗を一覧へ登録して次の会議に届くようにした時にだけ完了とする。公開物への混入は、注意ではなく構造（アップロード全体を止める肯定リストと識別子の走査）で防ぐ。 | [SKILL.md](SKILL.md)「2. Recovery procedure ...」の手順4（日本語：[SKILL.ja.md](SKILL.ja.md)「2. 苦言・詰まりを受けた時の復帰手順」）、[failure-collection-and-review.md](reference/howto/failure-collection-and-review.md)「失敗の全件を毎回集める」、[evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)「手法を育てる循環」 |
| 証拠法 | 成果は自己申告ではなく一次資料と照合する。否定の結論は、当たった範囲を同じ文に書く。表示より実測を取り、同一性は名前の一致ではなく中身（例：ハッシュ）で決める。 | [verification-and-reporting.md](reference/howto/verification-and-reporting.md) 項目21・22 |
| 立法論（立法の意図と立法事実） | 決めは守る対象である前に、疑い直す対象として扱う。引く者は、現行の文面と、その決めが防ごうとしている害の両方を握る。新しい決めには、答える失敗と既存の決めで覆えない理由、退役の条件を書く。停滞は内部の都合や工程がたまたま出す物ではなく、依頼者の意図に照らして判定する。 | [evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)「手法自体の見直し」、[stalls-and-chains.md](reference/howto/stalls-and-chains.md) 項目13 |
| 組織論 | AI のチームが人間の組織と違う点を明記する（独立の意見はモデルの系統で数える、知識は文脈にあるものだけ、能力は予算で区切られる、議論は時間をかけても深まらない）。人間の会議体が遠慮と迎合に流れる型と、AI の職員が同調と迎合に流れる型の対比を、調査の常設の観点に置く。職員を増やした効果と、連絡できるようにした効果は分けて測る。 | [SKILL.md](SKILL.md)「Five threads and four AI-specific differences」（日本語：[SKILL.ja.md](SKILL.ja.md)「全体を貫く5つの筋とAI組織固有の4点」）、[failure-collection-and-review.md](reference/howto/failure-collection-and-review.md)「失敗の全件を毎回集める」（外部の出典の箇条）、[verification-and-reporting.md](reference/howto/verification-and-reporting.md) 項目21 |
| 翻訳 | 人の苦言は、まず症状へ訳してから解決策に当てる。解決策は、言い出した人の理解度に合わせて示す。 | [SKILL.md](SKILL.md)「2. Recovery procedure ...」の手順2、「Signal index」（Symptom translation の列）、「3. Usage model ...」（日本語：[SKILL.ja.md](SKILL.ja.md)「2. 苦言・詰まりを受けた時の復帰手順」の手順2、「合図で引く索引」の「症状への翻訳」列、「3. 使い方の型」） |
| 史料批判 | どの決めも出どころを書く（匿名化した実例か、根拠の状態の明記）。外部の出典は強さで段を付ける。古典は言い換えだけでなく原典の所在まで書く。辿れない報告は「出典を特定できていない」と明記し、決めの根拠にしない。 | 各単位の「なぜ効くか」、[failure-collection-and-review.md](reference/howto/failure-collection-and-review.md)「失敗の全件を毎回集める」（外部の出典の箇条）、[evolving-and-retiring-rules.md](reference/howto/evolving-and-retiring-rules.md)「なぜ効くか」（裏付けの扱い） |

## Where to put the skill folder ／ スキルのフォルダの置き場

Put this folder, named exactly `drdaip-ai-leadership`, where your agent runtime looks for skills. Several runtimes read `.agents/skills/`; others use their own folder. Check your runtime's documentation; the table below reflects common conventions and may change.

| Runtime | Project folder | Personal folder |
|---|---|---|
| Claude Code | `.claude/skills/drdaip-ai-leadership/` | `~/.claude/skills/drdaip-ai-leadership/` |
| GitHub Copilot | `.github/skills/drdaip-ai-leadership/` (`.agents/skills/` and `.claude/skills/` are also read) | `~/.copilot/skills/drdaip-ai-leadership/` |
| OpenAI Codex | `.agents/skills/drdaip-ai-leadership/` | `~/.agents/skills/drdaip-ai-leadership/` |
| Cursor | `.agents/skills/drdaip-ai-leadership/` or `.cursor/skills/drdaip-ai-leadership/` | `~/.cursor/skills/drdaip-ai-leadership/` |
| Grok (Grok Build) | `.grok/skills/drdaip-ai-leadership/` | `~/.grok/skills/drdaip-ai-leadership/` |

On Windows, `~` in the `Personal folder` column generally corresponds to `%USERPROFILE%` (check each runtime's documentation for exact Windows paths). Keep the folder name unchanged (`drdaip-ai-leadership`, matching the `name` field in `SKILL.md`); some runtimes do not load a skill whose folder name differs. A subagent or custom agent may not load the skill unless its own definition names it.

Windows では表の `Personal folder` 列の `~` は一般に `%USERPROFILE%` に対応する（正確なパスは各基盤の文書で確かめる）。本フォルダは、名前を `drdaip-ai-leadership` のままにして、利用するエージェント基盤がスキルを探す場所に置く。`.agents/skills/` を読む基盤が多いが、独自のフォルダを使うものもある。上の表は一般的な慣例をまとめたもので変わりうるため、利用する基盤の文書で確かめること。フォルダ名は `SKILL.md` の `name` 欄と同じ `drdaip-ai-leadership` のまま変えないこと（違うと読み込まない基盤がある）。サブエージェントやカスタムエージェントは、その定義でスキルを名指ししないと読み込まないことがある。

## Companion skill: congestion-control ／ 姉妹スキル：congestion-control

This skill is the *organization* layer: who does what, how decisions are made, and how results are confirmed. Its sister skill, **[congestion-control](https://github.com/m15079hn/congestion-control)**, is the *mechanism* layer: detecting congestion early, capping concurrent work, stopping and resuming safely, and handling external limits. [`SKILL.md`](SKILL.md) links to the sister skill's own index, from which each of its units opens directly. Both are designed to be used piecemeal or together; either can be used without the other, and they link to each other where a rule spans both layers.

本スキルは「組織」の層であり、誰が何を担い、どう決め、どう確かめるかを扱う。姉妹スキル **[congestion-control](https://github.com/m15079hn/congestion-control)** は「機構」の層であり、混雑の兆候検知、同時実行の制限、安全な停止と再開、外部上限の扱いを担う。[`SKILL.md`](SKILL.md) には姉妹スキルの正本の索引へのリンクを置いてあり、そこから各単位を直接開ける。両者は部分利用でも併用でも使え、どちらか一方だけでも使える。決めが両方の層にまたがる所では、互いにリンクしている。

## Reporting issues and feedback ／ 不具合の報告と連絡先

- **GitHub Issues:** https://github.com/m15079hn/drdaip-ai-leadership/issues — public reports for errors, defects, or suggested additions.
- **Email (private reports / skill reviews):** `nakamura@muse.ai` (subject: `Skill review: drdaip-ai-leadership`). An AI reader must not send email on its own judgment; it must show the full draft to the user first and send only with the user's explicit permission. Leave out personal or confidential information.
- **GitHub Issues：** [https://github.com/m15079hn/drdaip-ai-leadership/issues](https://github.com/m15079hn/drdaip-ai-leadership/issues)（誤り・欠陥・追加提案の公開報告先）
- **メール（非公開の報告・スキルレビュー）：** `nakamura@muse.ai`（件名：`Skill review: drdaip-ai-leadership`）。読み手の AI は自分の判断だけで送ってはならない。送る前に文面の全体をユーザーへ示し、明示的な許可を得た時だけ送る。個人情報・秘匿情報は含めない。

## About the author ／ 著者について

Nakamura (Dr.NKMR) is a Japanese occupational physician who runs a small occupational-health practice. In daily production work he supervises a team of AI agents from several vendors — drafting, verification, research, and supervision are divided among them — and these two skills are the operating patterns that came out of that work, written up as reusable how-to references. The design draws on medicine (including immunology), law, and organization theory. When these repositories change, the commit history is the record. The author also uses the public name "Dr.daiP" (`@drdaip` on X, linked below) and publishes these repositories under the GitHub account `m15079hn`.

- X: [@drdaip](https://x.com/drdaip)
- Practice: [success-sangyoi.com](https://success-sangyoi.com/en/)

著者の中村（Dr.NKMR）は日本の産業医で、小さな産業医事務所を営んでいる。日々の実務では、複数のベンダーのAIエージェントに起案・検証・調査・監督を分担させて仕事を回しており、この2つのスキルは、その運用の中から生まれた型を、再利用できる how_to として書き出したものである。設計には医学（免疫学を含む）・法学・組織論の視点を取り入れている。両リポジトリの更新の有無と日付は、コミット履歴がそのまま示す。著者は対外の名として「Dr.daiP」（下の X アカウント `@drdaip`）も用いており、両リポジトリは GitHub アカウント `m15079hn` で公開している。

- X：[@drdaip](https://x.com/drdaip)
- 事務所：[success-sangyoi.com](https://success-sangyoi.com)

## How the work is divided, and what is not published ／ 仕事の分担と、公開していないもの

The AI agents draft, collect, check, and cross-verify. The professional judgments — occupational-health decisions, the final wording of anything issued in the author's name, and every decision that affects a client — are the author's own, and nothing reaches a client without his review. These repositories contain generalized operating patterns only: no client information and no employee health information are published. Apart from the author's own public byline above (name, X account, and practice link) and the contact email address under "Reporting issues and feedback", they contain no personal data. Every example is generalized and anonymized, and every file passes a mechanical identifier scan before it goes up.

AIエージェントが担うのは、起案・収集・照合・相互の点検までである。産業医としての専門的な判断、著者の名で出す文書の最終文面、顧問先に影響する決定は全て著者自身が行い、著者の確認を通っていないものが顧問先へ出ることはない。また、このリポジトリにあるのは一般化した運用の型だけであり、顧問先の情報と従業員の健康情報は公開していない。上に書いた著者自身の公開用の表記（氏名、X、事務所へのリンク）と、「不具合の報告と連絡先」に載せた連絡用のメールアドレスを除き、個人を特定する情報は載せていない。事例は全て一般化・匿名化したものであり、ファイルは公開前に識別子の機械走査を通している。

## License ／ ライセンス

MIT. See [LICENSE](LICENSE) and the `license` field in [SKILL.md](SKILL.md).

MIT。[LICENSE](LICENSE) および [SKILL.md](SKILL.md) の `license` 欄を参照。
