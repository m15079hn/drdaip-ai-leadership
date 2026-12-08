# Decision ledger: header row and one example ／ 決定台帳：見出し行と記入例

One decision per line. `applied_to` is required. A line whose `applied_to` or `evidence` is empty is open (item 8). Supersession is recorded in both directions. Times carry their time zone.

1件1行で記入する。`applied_to` は必須である。`applied_to` か `evidence` が空の行は未完了として扱う（8）。上書きの関係は双方向に記録する。時刻にはタイムゾーンを付ける。

| id | decision | decided_by | decided_at | owner | deadline | applied_to | evidence | verified_at | supersedes | superseded_by | status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D-0001 | Carry-overs from routine checks are placed automatically on the agenda of the next meeting to open | Daily meeting | `<YYYY-MM-DD hh:mm TZ>` | Front desk | `<YYYY-MM-DD hh:mm TZ>` | Meeting procedure, "Inputs" section; agenda-building script | A test carry-over registered at a routine check appeared under "Carry-overs" in the next meeting's agenda (`<agenda file>`, `<line>`) | `<YYYY-MM-DD hh:mm TZ>` | — | — | verified |

| id | 決定 | 決めた者 | 日時 | 担い手 | 期限 | 適用先 | 検証の証跡 | 検証日時 | 置き換えたもの | 置き換えられた先 | 状態 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D-0001 | 定例点検からの持ち越しは、次に開く会議の議題表へ自動で載せる | 毎日の会議 | `<YYYY-MM-DD hh:mm TZ>` | 窓口 | `<YYYY-MM-DD hh:mm TZ>` | 会議の手順「入力」の節、議題表を作る台本 | 定例点検で試しに登録した持ち越しが、次の会議の議題表の「持ち越し」欄に載った（`<議題表のファイル>`、`<行>`） | `<YYYY-MM-DD hh:mm TZ>` | — | — | 検証済み |

Status values ／ 状態の値: `open`（未着手）→ `applied`（適用済み・未検証）→ `verified`（検証済み）; `superseded`（置き換え済み）.
