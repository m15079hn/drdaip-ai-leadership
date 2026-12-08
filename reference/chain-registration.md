# Chain registration: one example ／ チェーン登録：記入例1件

Stalls happen at the seams (item 12). The watcher's criteria are derived from the requester's intent (item 13). Test the watcher on a stalled copy and on a progressing copy before trusting it.

停滞は継ぎ目で起きる（12）。見張りの判定基準は依頼者の意図から導く（13）。見張りは、止めた写しと進んでいる写しで試してから信じる。

```yaml
chain: monthly-client-newsletter
intent:
  words: "<requester's words, verbatim>"
  said_at: "<YYYY-MM-DD hh:mm TZ>"
  said_in: "<channel>"
supervision_channel: "<channel id>"
stages:
  - name: gather
    owner: "Research member"
    output: "materials/<period>/sources.md"
    landing_check: "completion marker present; at least one source per planned topic"
  - name: draft
    owner: "Drafting member"
    output: "drafts/<period>/newsletter.txt"
    landing_check: "completion marker present; no known error text; opens with the greeting line"
  - name: verify
    owner: "Front desk"
    output: "drafts/<period>/verification.txt"
    landing_check: "two consecutive passes with zero findings recorded"
  - name: hand-over
    owner: "Front desk"
    output: "message to the principal with the draft's location (sending stays with the principal)"
    landing_check: "message present in the principal's channel"
handoffs:
  - {from: gather, to: draft, owner: "Drafting member", start_deadline: "<N> hours after gather lands"}
  - {from: draft, to: verify, owner: "Front desk", start_deadline: "<N> hours after draft lands"}
  - {from: verify, to: hand-over, owner: "Front desk", start_deadline: "<N> hours after verification lands"}
watcher:
  name: "chain-stall watcher"
  interval: "<interval>"
  judges_by: "existence and modification time of each stage's output"
  fires_when: "a handoff's start deadline passes with no output from the next stage"
  silent_when: "the next stage's output exists and is newer than the previous stage's output"
  tested: "fired on a deliberately stalled copy; silent on a progressing copy"
```

```yaml
chain: monthly-client-newsletter   # 月次の顧客向け便り
intent:
  words: "<依頼者の言葉をそのまま>"
  said_at: "<YYYY-MM-DD hh:mm TZ>"
  said_in: "<場>"
supervision_channel: "<監督の場の識別子>"
stages:
  - name: gather                   # 材料集め
    owner: "調査担当の職員"
    output: "materials/<期>/sources.md"
    landing_check: "完了の印がある。予定した話題ごとに出典が1件以上ある"
  - name: draft                    # 起案
    owner: "起案担当の職員"
    output: "drafts/<期>/newsletter.txt"
    landing_check: "完了の印がある。既知のエラー文が無い。冒頭が挨拶の行である"
  - name: verify                   # 検証
    owner: "窓口"
    output: "drafts/<期>/verification.txt"
    landing_check: "2周続けて指摘ゼロの記録がある"
  - name: hand-over                # 引き渡し
    owner: "窓口"
    output: "責任者への連絡（下書きの所在付き。送信は責任者が行う）"
    landing_check: "責任者の場に連絡がある"
handoffs:
  - {from: gather, to: draft, owner: "起案担当の職員", start_deadline: "材料の着地から <N> 時間以内"}
  - {from: draft, to: verify, owner: "窓口", start_deadline: "起案の着地から <N> 時間以内"}
  - {from: verify, to: hand-over, owner: "窓口", start_deadline: "検証の着地から <N> 時間以内"}
watcher:
  name: "チェーン停滞の見張り"
  interval: "<間隔>"
  judges_by: "各工程の出力の有無と更新時刻"
  fires_when: "受け渡しの開始期限を過ぎても次工程の出力が無い"
  silent_when: "次工程の出力があり、前工程の出力より新しい"
  tested: "わざと止めた写しで発火し、進んでいる写しで無音だった"
```
