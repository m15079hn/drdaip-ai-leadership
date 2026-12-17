# Single-file ledger for small teams ／ 小規模向けの1ファイル統合台帳

With only a few members, all ledgers and registers may live in one file, with a `type` column on every record (Scaling down: [`howto/execution-profiles-and-scaling.md`](howto/execution-profiles-and-scaling.md)). The rules stay the same; only the container is lighter. The fields stay too: every record keeps the required fields of its own ledger in the `fields` column, so schema checks and machine counts work as they do on the separate ledgers (see "Required fields by type" below).

職員が少ない組織では、台帳と記録の類を1ファイルに寄せてよい。各記録に `type` の欄を持たせる（小規模での軽量形：[`howto/execution-profiles-and-scaling.md`](howto/execution-profiles-and-scaling.md)）。決めは変わらず、入れ物だけが軽くなる。欄も落とさない。各記録は、元の台帳の必須の欄を `fields` の欄に持つ。これにより、スキーマの検査と機械の集計が、個別の台帳と同じように働く（下の「種別ごとの必須の欄」）。

| id | type | summary | owner | due_or_condition | evidence | status | updated_at | fields |
|---|---|---|---|---|---|---|---|---|
| D-0001 | decision | Carry-overs go onto the next meeting's agenda automatically | Front desk | `<deadline>` | Test carry-over appeared on the agenda (`<file>`, `<line>`) | verified | `<YYYY-MM-DD hh:mm TZ>` | `agenda_id=AG-0001; decided_by=Regular meeting; decided_at=<YYYY-MM-DD hh:mm TZ>; applied_to=Meeting procedure "Inputs" section and agenda-building script; verified_at=<YYYY-MM-DD hh:mm TZ>; supersedes=—; superseded_by=—` |
| D-0002 | decision | Drafts use plain words instead of internal jargon | Front desk | — | Disposed of as text-only: no point exists where a checker could enforce it; revisited at each method review | text-only | `<…>` | `agenda_id=—; decided_by=Principal; decided_at=<…>; applied_to=—; verified_at=—; supersedes=—; superseded_by=—` |
| C-0001 | carryover | Is the stale-snapshot drift a real fault? | Front desk | Next meeting | — | open | `<…>` | `raised_by=Routine check <time>; why_unsettled=<reason the check could not settle it>; closed_by=—` |
| S-0001 | stop | Weekly digest job stopped: upstream errors | Front desk | Upstream health check passes `<N>` times in a row | — | stopped | `<…>` | `kind=job; stopped_by=Front desk; stopped_at=<YYYY-MM-DD hh:mm TZ>; reason=Upstream source returns errors and the digest would be empty; watcher=stop-shelf watcher every <interval>; bucket=—; release=auto` |
| Q-0001 | queue | Monthly summary draft | Drafting member | `<YYYY-MM-DD hh:mm TZ>` | — | waiting | `<…>` | `tier=2; expires_at=<YYYY-MM-DD hh:mm TZ>` |
| H-0001 | chain | Newsletter: gather → draft → verify → hand-over | Front desk | Start deadline per handoff: `<N>` h | Watcher tested on stalled and progressing copies | active | `<…>` | `registration=<chain registration file>; success_state=<requester's final state, in the requester's words>; supervision_channel=<channel id>; profile=<A/B/C>` |
| M-0001 | mistake | Slot offered without travel and lunch time | Front desk | — | Slot checker default on; regression case | wired | `<…>` | `pointed_out_by=Principal; pointed_out_at=<…>; mistake_type=scheduling; rule_now=Offer a slot only if it fits after travel and a lunch window; caught_by=Principal at sending; why_missed=The slot checker only tested for overlap; wired_into=Slot checker (default on) and regression case M-0001` |
| K-0001 | cost | `dispatch:<task>:<run-id>` 312 s, tokens not_recorded | Drafting member | — | Gate log pair | recorded | `<…>` | `work_key=dispatch:<task>:<run-id>; member_model=Drafting member (<model-family-A>); bucket=<provider-A>/<bucket-A>; usage_tokens=not_recorded; usage_money=not_recorded; measure_type=substitute:elapsed_sec (no token or money log); elapsed_sec=312; collected_at=<…>` |
| A-0001 | asset | weekly-digest job | Front desk | — | Present in scheduler; caller exists | active | `<…>` | `kind=job; location=<scheduler-config>/<weekly-digest>; caller_or_schedule=Scheduler weekly <day hh:mm TZ>; delivers_to=Principal's morning summary (confirmed in <output-log>); registered_at=<…>; last_verified_at=<…>` |
| R-0001 | rewrite | Move closed items 1–40 out of resident knowledge | Drafting member | Independent approval before applying | Quiz passed `<score>` | approved | `<…>` | `change_kind=move; drafted_by=Drafting member; approved_by=<approver independent of the drafting line>` |
| X-0001 | closure | Moved item 12 closed by D-0001 | Front desk | — | `<moved file>` item 12 | closed | `<…>` | `closes=<moved file> item 12; closed_by_record=D-0001` |
| L-0001 | channel | Mail line → its supervision channel `<id>` | Front desk | — | Destination identifier checked against the register | active | `<…>` | `destination_id=<id>; purpose=Reports of the mail line` |

### Required fields by type ／ 種別ごとの必須の欄

`fields` holds `key=value` pairs separated by `; `. The keys match the English column names of the type's own ledger (except that mistake's type column is named mistake_type here to avoid colliding with the common type column; types without a separate ledger file use the keys defined below), so the same schema check works here and on the separate ledgers. A row whose `fields` lacks any required key for its type fails the schema check, and the check runs before anything is counted. A key with nothing to record stays present: write `—` (none or not applicable), or, for cost, `not_recorded` / `not_collected` (see [`cost-ledger.md`](cost-ledger.md)). An asset's `delivers_to` stays present but empty until primary material confirms it; never guess it. A value must not contain `;` or `|`; if it would, store a pointer to where the full text lives. Nested records (a chain's stages and handoffs) stay in their own file, and the row points to it.

`fields` の欄は、`key=value` の組を `; ` で区切って持つ。鍵は、その種別の元の台帳の英語の欄名に揃える（ただし `mistake` の `type` 欄は共通列 `type` との衝突を避けるためここでは `mistake_type` とし、個別の雛形を持たない種別は下の表の鍵を使う）。これにより、個別の台帳と同じスキーマ検査をここでも当てられる。種別の必須の鍵が1つでも欠けた行はスキーマ検査で落とし、検査は集計の前に走らせる。記録する値が無い鍵も省かず、`—`（無し・非該当）を書く。コストは `not_recorded`／`not_collected`（[`cost-ledger.md`](cost-ledger.md)）を書く。資産の `delivers_to` は、一次資料で確かめるまで鍵だけを残して値を空にし、推測で埋めない。値に `;` や `|` を入れない。入りそうな時は、全文の所在を指す。入れ子の記録（チェーンの工程と受け渡し）は専用のファイルに置き、行はその所在を指す。

| type | `summary` holds ／ `summary` の中身 | `due_or_condition` holds ／ `due_or_condition` の中身 | Required keys in `fields` ／ 必須の鍵 | Source ／ 元の定義 |
|---|---|---|---|---|
| decision | the decision | deadline | `agenda_id`, `decided_by`, `decided_at`, `applied_to`, `verified_at`, `supersedes`, `superseded_by` | [`decision-ledger.md`](decision-ledger.md) |
| carryover | what is undecided | the meeting that must settle it | `raised_by`, `why_unsettled`, `closed_by` | item 6 |
| stop | what was stopped | `resume_condition` (or `—` when retired with `closed_note`) | `kind`, `stopped_by`, `stopped_at`, `reason`, `watcher`, `bucket` (bucket name for usage/rate-limit stops; `—` otherwise; `closed_note` required when retired without resuming; recommended: `release`, `on_resume`, `delivers_to`, `presented_at` — required when the regular stopped-items report is used) | [`stop-shelf.md`](stop-shelf.md), items 14, 28, 29 |
| queue | what is waiting | deadline | `tier`, `expires_at` | item 16 |
| chain | the chain and its stages | start deadline per handoff | `registration`, `success_state`, `supervision_channel`, `profile` | [`chain-registration.md`](chain-registration.md) |
| mistake | `what_was_wrong` | — | `pointed_out_by`, `pointed_out_at`, `mistake_type`, `rule_now`, `caught_by`, `why_missed`, `wired_into` | [`mistake-ledger.md`](mistake-ledger.md) |
| cost | the work key, briefly | — | `work_key`, `member_model`, `bucket`, `usage_tokens`, `usage_money`, `measure_type`, `elapsed_sec`, `collected_at` (optional: `tier`, `load_level`, `knowledge_pulls`) | [`cost-ledger.md`](cost-ledger.md) |
| asset | `asset_name` | — | `kind`, `location`, `caller_or_schedule`, `delivers_to`, `registered_at`, `last_verified_at` | [`asset-ledger.md`](asset-ledger.md) |
| rewrite | the proposed rewrite | the approval required before applying | `change_kind`, `drafted_by`, `approved_by` | item 20 |
| closure | what was closed | — | `closes`, `closed_by_record` | item 18 |
| channel | line of work → destination | — | `destination_id`, `purpose` | item 3 |

- The `evidence` column holds each ledger's evidence field (for cost, `source_evidence`). ／ `evidence` の欄には、各台帳の証跡の欄（コストでは `source_evidence`）を入れる。
- A decision row with `applied_to=—` or an empty `evidence` does not close on the ledger (it is not marked `verified`); the only way to close a row with `applied_to=—` is as `text-only`, with its reason recorded in `evidence` (item 25). Record the source agenda item in `agenda_id` (`—` only when the decision did not come from an agenda item; item 8), and record supersession in both rows. ／ `applied_to=—` か `evidence` が空の決定の行は台帳上で閉じない（`verified` にしない）。`applied_to=—` のまま閉じられる例外は `text-only` だけであり、その場合も理由を `evidence` に書いて閉じる（25）。`agenda_id` には元の議題IDを書き、`—` は議題から出たものでない時だけ使う（8）。上書きの関係は両方の行に書く。
- On a `stop` row, the `bucket` key is always present: for a stop caused by a usage or rate limit, it must name the bucket that hit its limit (items 28, 29; never `—`); for all other stops, write `bucket=—` (matching [`stop-shelf.md`](stop-shelf.md)). ／ `stop` の行では `bucket` の鍵を常に置き、使用枠・レート制限による停止では上限に達したバケット名を必須とする（28・29、`—` は不可）。それ以外の停止では `bucket=—` と書く（[`stop-shelf.md`](stop-shelf.md) と揃える）。
- A cost row is deduplicated by `work_key`. An `approved_by` on a rewrite row must not be the member in `drafted_by`; deletions, moves, and reordering need an approver independent of the drafting line (item 20). ／ コストの行は `work_key` で重複を除く。書き換えの行の `approved_by` は `drafted_by` と別の者とし、削除・移設・構造の並べ替えは、起案の系統から独立した承認者を要する（20）。
- When a type's rows grow large or are counted often, move that type into its own ledger with the same keys; the ids stay. ／ ある種別の行が増えた時や、頻繁に集計する時は、同じ鍵のまま、その種別だけを専用の台帳へ移してよい。id は変えない。

Status values by type ／ 種別ごとの状態の値（英語の固定語彙）:

| type | status values |
|---|---|
| decision | `open`, `delegated`, `applied`, `verified`, `superseded`, `text-only` (item 25) |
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

Per-owner lists (for example, the principal's remaining actions) are filtered views of this one file by `owner`, not separate files. ／ 所有者別の一覧（例：責任者の残り作業）は、この1ファイルを `owner` で絞った見方であり、別のファイルにはしない。

### Write path ／ 書き込みの経路

When several members or jobs add records to the same ledger file, allow writing only through one function that takes an exclusive lock, appends one complete record, and releases the lock. Do not let any member or job append to the file directly. Direct appends from more than one writer eventually join two records on one line or cut a record short, and the damage recurs until the direct path is closed. Search for every place that writes to the file and route each through the function; one leftover direct writer keeps the fault alive.

Readers must survive a damaged record. A collector or counter that meets a record it cannot parse does not stop: it skips that record, keeps going, and reports how many records were damaged and where (line numbers). A damaged record is not silently dropped; it counts as a failure of the write path and goes on the failure list. The schema check described above still runs before anything is counted, and a record that fails it is counted as damaged, not as absent.

同じ台帳ファイルへ複数の職員やジョブが記録を足す時は、書き込みを1つの関数だけに限る。その関数は、排他ロックを取り、欠けの無い記録を1件追記し、ロックを外す。職員やジョブがファイルへ直接追記することは許さない。複数の書き手が直接追記すると、いずれ2件の記録が1行につながるか、記録が途中で切れる。直接の経路を閉じるまで、この壊れは繰り返す。ファイルへ書く箇所を全て探し、それぞれをこの関数へ通す。直接の書き手が1つ残れば、欠陥は残る。

読む側は、壊れた記録で止まらない。集める・数える処理は、読めない記録に当たっても止まらず、その記録を飛ばして続け、壊れた記録の件数と位置（行番号）を報告する。壊れた記録を黙って落とさない。書き込み経路の失敗として数え、失敗の一覧に載せる。上の「種別ごとの必須の欄」の検査は、引き続き集計の前に走らせる。検査に落ちた記録は、無いものではなく、壊れたものとして数える。
