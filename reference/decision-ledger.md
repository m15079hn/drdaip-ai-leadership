# Decision ledger: header row and one example ／ 決定台帳：見出し行と記入例

One decision per line (items 8, 25: [`howto/meetings-and-closing-gate.md`](howto/meetings-and-closing-gate.md)). `applied_to` is required. A line whose `applied_to` or `evidence` is empty is not yet closed (item 8); its status stays `open`, `delegated`, or `applied`. Supersession is recorded in both directions. Times carry their time zone.

1件1行で記入する（8・25：[`howto/meetings-and-closing-gate.md`](howto/meetings-and-closing-gate.md)）。`applied_to` は必須である。`applied_to` か `evidence` が空の行は未完了として扱い（8）、状態は `open`・`delegated`・`applied` のいずれかに留める。上書きの関係は双方向に記録する。時刻にはタイムゾーンを付ける。

| id | decision | decided_by | decided_at | owner | deadline | applied_to | evidence | verified_at | supersedes | superseded_by | status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D-0001 | Carry-overs from routine checks are placed automatically on the agenda of the next meeting to open | Regular meeting | `<YYYY-MM-DD hh:mm TZ>` | Front desk | `<YYYY-MM-DD hh:mm TZ>` | Meeting procedure, "Inputs" section; agenda-building script | A test carry-over registered at a routine check appeared under "Carry-overs" in the next meeting's agenda (`<agenda file>`, `<line>`) | `<YYYY-MM-DD hh:mm TZ>` | — | — | verified |

| id | 決定 | 決めた者 | 日時 | 担い手 | 期限 | 適用先 | 検証の証跡 | 検証日時 | 置き換えたもの | 置き換えられた先 | 状態 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D-0001 | 定例点検からの持ち越しは、次に開く会議の議題表へ自動で載せる | 定例の会議 | `<YYYY-MM-DD hh:mm TZ>` | 窓口 | `<YYYY-MM-DD hh:mm TZ>` | 会議の手順「入力」の節、議題表を作るスクリプト | 定例点検で試しに登録した持ち越しが、次の会議の議題表の「持ち越し」欄に載った（`<議題表のファイル>`、`<行>`） | `<YYYY-MM-DD hh:mm TZ>` | — | — | verified |

Status values ／ 状態の値: `open`（未着手）→ `delegated`（担い手・期限・見張りを登録済み、期限前）または `applied`（適用済み・実地未検証）→ `verified`（検証済み）; `superseded`（置き換え済み）.

The status column always holds one of these five values, in English, in every language version of the ledger, so that scripts can count it. The Japanese in parentheses is a gloss only. ／ 状態の欄は、どの言語の台帳でも、上の5つの英語の値のいずれかで書く。機械で数えられるようにするためである。括弧内の日本語は対訳であり、欄には書かない。

Closing gate ／ 閉会ゲート: `verified` and `superseded` are closed. A `delegated` line before its deadline, and an `applied` line awaiting its first real occurrence, pass the meeting's closing gate but stay on the ledger (items 8, 23, 25). ／ `verified` と `superseded` は閉じた行である。期限前の `delegated` と、初回の実地の回を待つ `applied` は、会議の閉会ゲートを通るが台帳には残る（8・23・25）。
