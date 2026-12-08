# Stop shelf: one example entry ／ 停止の棚：記入例1件

A stop is real only once it is on the shelf (item 14). The waiting queue is a different record (item 16). Opening the gate does not release shelf entries.

棚に載せて初めて止めたことになる（14）。待ち列は別の記録である（16）。ゲートが開いても、棚の分は流れない。

```yaml
- id: S-0001
  what: "Scheduled job: weekly digest generation"
  kind: job                  # dispatch | job | mechanism
  stopped_by: "Infrastructure supervisor"
  stopped_at: "<YYYY-MM-DD hh:mm TZ>"
  reason: "Upstream source returns errors; the digest would be empty"
  resume_condition: "Health check of the upstream source succeeds <N> times in a row"
  release: auto              # auto | manual-until:<YYYY-MM-DD hh:mm TZ>
  watcher: "stop-shelf watcher, every <interval>"
  on_resume: "Re-enable the job, run it once, confirm the digest landed (completion marker present, no error text, expected opening)"
  delivers_to: "Principal's morning summary"
  status: stopped            # stopped | resumed-unconfirmed | resumed-confirmed | closed
  closed_note: ""
```

```yaml
- id: S-0001
  what: "定期ジョブ：週次ダイジェストの生成"
  kind: job                  # dispatch（投入） | job（ジョブ） | mechanism（仕組み）
  stopped_by: "基盤の監督"
  stopped_at: "<YYYY-MM-DD hh:mm TZ>"
  reason: "上流の資料元がエラーを返し、ダイジェストが空になる"
  resume_condition: "上流の資料元の死活確認が <N> 回続けて成功する"
  release: auto              # auto（自動） | manual-until:<YYYY-MM-DD hh:mm TZ>（期限付きの手動）
  watcher: "停止の棚の見張り、<間隔> ごと"
  on_resume: "ジョブを有効に戻して1回走らせ、ダイジェストの着地を確かめる（完了の印がある、エラー文が無い、冒頭が期待する形）"
  delivers_to: "責任者への朝のまとめ"
  status: stopped            # stopped（停止中） | resumed-unconfirmed（再開・未確認） | resumed-confirmed（再開・確認済み） | closed（閉鎖）
  closed_note: ""
```
