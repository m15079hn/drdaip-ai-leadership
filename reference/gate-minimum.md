# Gate: minimum requirements ／ ゲートの最小要件

This skill does not specify how a gate works; that is the mechanism layer (for a full implementation, see congestion-control: https://github.com/m15079hn/congestion-control). Parts III, IV, and IX assume only the minimum below. Any gate that meets it, from a script to a person deciding at dispatch, will do.

本スキルはゲートの作りを定めない。それは機構の層の範囲である（実装の一例は congestion-control：https://github.com/m15079hn/congestion-control）。第3部・第4部・第9部が前提にするのは、下の最小限だけである。これを満たせば、スクリプトでも、投入の時に人が判断する形でもよい。

## Requirements ／ 要件

| # | Requirement | 要件 | Items ／ 項 |
|---|---|---|---|
| G1 | Answers "start now" or "not now" before any non-core work starts; refusal is a stop, not a failure, and is never forced through by retrying. | 非核の仕事が始まる前に「始めてよい」か「今は始めない」かを返す。拒否は失敗ではなく停止であり、再試行で押し切らない。 | 11, 15 |
| G2 | Core work (work whose stopping stops everything) is listed in advance and always passes; a member's own claim to be core does not count. | 核の仕事（止めると全体が止まるもの）は事前に一覧にし、常に通す。職員の自己申告では核にしない。 | 15 |
| G3 | Knows each waiting item's priority tier and releases higher tiers first; a lower tier does not start while a higher tier is waiting. | 待ちの区分を知り、上位から流す。上位に待ちがある間、下位は始めない。 | 15 |
| G4 | Keeps the waiting queue separate from the stop shelf; opening releases the queue only. | 待ち列と停止の棚を分け、開いた時に流すのは待ち列だけにする。 | 14, 16 |
| G5 | Releases a hold automatically when a resume condition a machine can judge is met; a manual hold carries an explicit expiry. | 保持は、機械で判定できる再開条件が満たされたら自動で解く。手で置く保持には期限を書く。 | 14, 29 |
| G6 | After release, starts a bounded number at a time and re-evaluates before each start. | 解禁後は一度に流す数に上限を置き、流すたびに再評価する。 | 15 |
| G7 | Governance work (meetings, incident response) is registered in advance and passes except under the most severe shortage; a marker in the text of a request is not registration. | 統治系の仕事（会議・事故対応）は事前に登録し、最も深刻な逼迫の時を除いて通す。依頼文の中の印は登録ではない。 | 15 |
| G8 | Fails closed: if its own view of load is missing, unreadable, or stale, it refuses non-core work. | 自分が見ている負荷の状態が無い・読めない・古い時は、非核を拒否する（安全側に倒す）。 | 22 |
| G9 | Logs every decision (allow, refuse, release) with the time and its zone, so that start order and refusals can be audited and costs can be derived from the log. | 判定（許可・拒否・解放）を時刻とゾーンつきで全て記録し、開始順と拒否を点検でき、コストの台帳をそこから作れるようにする。 | 15, 26 |
| G10 | Every rule about who passes is a regression case, checked in every state the rule is meant to cover (for example, Tier 1 under a hold and at a high level). | 誰を通すかの決めは、その決めが効くべき全ての状態（例：保持中と高い段階の両方での第1区分）で回帰のケースにする。 | 23 |

## What this does not cover ／ 扱わないもの

How load is measured, which thresholds define each level, and how work already running is slowed down belong to the mechanism layer.

負荷の測り方、段階を分ける閾値、既に走っている仕事の抑え方は、機構の層の範囲である。
