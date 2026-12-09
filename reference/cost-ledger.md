# Cost ledger: one example line ／ コストの台帳：記入例

One line per delegation (item 26). Never invent a value. An empty field says why it is empty: `not_recorded` (the data does not exist anywhere) or `not_collected` (it exists but was not gathered). A substitute measure is marked as a substitute. Collect with an idempotent script, so running it twice does no harm.

委嘱1件ごとに1行（26）。値を捏造しない。空の欄には空の理由を書く。`not_recorded`（記録がどこにも無い）か `not_collected`（あるが集めていない）である。代替の物差しには代替である印を付ける。収集は冪等なスクリプトで行い、2回走らせても害が無いようにする。
