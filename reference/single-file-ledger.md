# Single-file ledger for small teams ／ 小規模向けの1ファイル統合台帳

With only a few members, all ledgers and registers may live in one file, with a `type` column on every record (Scaling down: [`howto/execution-profiles-and-scaling.md`](howto/execution-profiles-and-scaling.md)). The rules stay the same; only the container is lighter.

職員が少ない組織では、台帳と記録の類を1ファイルに寄せてよい。各記録に `type` の欄を持たせる（小規模での軽量形：[`howto/execution-profiles-and-scaling.md`](howto/execution-profiles-and-scaling.md)）。決めは変わらず、入れ物だけが軽くなる。

| id | type | summary | owner | due_or_condition | evidence | status | updated_at |
|---|---|---|---|---|---|---|---|
| D-0001 | decision | Carry-overs go onto the next meeting's agenda automatically | Front desk | `<deadline>` | Test carry-over appeared on the agenda (`<file>`, `<line>`) | verified | `<YYYY-MM-DD hh:mm TZ>` |
| C-0001 | carryover | Is the stale-snapshot drift a real fault? (raised by routine check `<time>`) | Front desk | Next meeting | — | open | `<…>` |
| S-0001 | stop | Weekly digest job stopped: upstream errors | Front desk | Upstream health check passes `<N>` times in a row; watcher every `<interval>` | — | stopped | `<…>` |
| Q-0001 | queue | Monthly summary draft (Tier 2) | Drafting member | Deadline `<…>`; expires `<…>` | — | waiting | `<…>` |
| H-0001 | chain | Newsletter: gather → draft → verify → hand-over | Front desk | Start deadline per handoff: `<N>` h | Watcher tested on stalled and progressing copies | active | `<…>` |
| M-0001 | mistake | Slot offered without travel and lunch time | Front desk | — | Slot checker default on; regression case | wired | `<…>` |
| K-0001 | cost | `dispatch:<task>:<run-id>` 312 s, tokens not_recorded | Drafting member | — | Gate log pair | recorded | `<…>` |
| A-0001 | asset | weekly-digest job | Front desk | — | Present in scheduler; caller exists | active | `<…>` |
| R-0001 | rewrite | Move closed items 1–40 out of resident knowledge | Drafting member | Independent approval before applying | Quiz passed `<score>` | approved | `<…>` |
| X-0001 | closure | Moved item 12 closed by D-0001 | Front desk | — | `<moved file>` item 12 | closed | `<…>` |
| L-0001 | channel | Mail line → its supervision channel `<id>` | Front desk | — | Destination identifier checked against the register | active | `<…>` |

Status values by type ／ 種別ごとの状態の値（英語の固定語彙）:

| type | status values |
|---|---|
| decision | `open`, `delegated`, `applied`, `verified`, `superseded` (item 25) |
| carryover | `open`, `closed` (item 6) |
| stop | `stopped`, `resumed-unconfirmed`, `resumed-confirmed`, `closed` (item 14) |
| queue | `waiting`, `started`, `expired` (item 16) |
| chain | `active`, `closed` (item 12) |
| mistake | `open`, `wired`, `verified`, `retired` (items 2, 21) |
| cost | `recorded` (item 26) |
| asset | `active`, `disabled`, `retired` (item 27) |
| rewrite | `proposed`, `approved`, `applied`, `verified` (item 20) |
| closure | `closed` (item 18) |
| channel | `active`, `retired` (item 3) |

Keep `stop` and `queue` as different types even in one file (item 16). ／ 1ファイルでも、`stop` と `queue` は別の種別のままにする（16）。
