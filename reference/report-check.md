# Report footer and an example check ／ 完了報告の末尾3行と点検の例

This template supports items 21 and 22 ([`howto/verification-and-reporting.md`](howto/verification-and-reporting.md)). A completion or "none" report ends with three lines: what was checked, when, and over what scope. The example script below only checks that the three lines are present and that the time carries a time zone; it does not show that the inspection actually happened. All values below are placeholders or fictional examples.

この雛形は項目21・22（[`howto/verification-and-reporting.md`](howto/verification-and-reporting.md)）を支える。完了や「無い」の報告は、確かめた物・時刻・範囲の3行で終える。下の点検の例が確かめるのは、3行がそろっていることと、時刻に時間帯が付いていることだけであり、確認が実際に行われたことまでは示さない。以下の値は全て差し込み口か架空の例である。

## Footer ／ 末尾3行

```
Checked: <what was inspected: file, record, message, or URL>
At: <YYYY-MM-DD hh:mm TZ>
Scope: <range covered: folder, period, items>
```

```
確かめた物：<確かめた実物：ファイル・記録・メール・URL>
時刻：<YYYY-MM-DD hh:mm TZ>
範囲：<当たった範囲：フォルダ・期間・件>
```

## Example check (copy and adapt) ／ 点検の例（写して手直しする）

This is an example to copy into your own environment and adapt; this skill does not run it. It needs only Python 3 and its standard library. ／ 自分の環境へ写して手直しするための例であり、本スキルが実行するものではない。Python 3 と標準ライブラリだけで動く。

```python
#!/usr/bin/env python3
# report_check.py: an example to copy and adapt.
# Checks that a completion report names what was checked, when, and over what scope.
# Usage: python3 report_check.py REPORT.txt   (or pipe the report on standard input)
# Exit code: 0 = all three fields found; 1 = one or more missing (listed on standard error).
# Note: this checks the format only; it does not check that the date is a real calendar date.
# 注記：書式のみの確認であり、暦日の妥当性は確認しない。
import re
import sys

FIELDS = {
    "checked": re.compile(r"^(Checked|確かめた物)[ \t　]*[:：][ \t　]*\S", re.M),
    "at": re.compile(
        r"^(At|時刻)[ \t　]*[:：][ \t　]*\d{4}-\d{2}-\d{2}[ T]\d{2}:\d{2}(:\d{2})?"
        r"[ \t　]*(Z|[+-]\d{2}:?\d{2}|[A-Z]{2,5})(?![A-Za-z])",
        re.M,
    ),
    "scope": re.compile(r"^(Scope|範囲)[ \t　]*[:：][ \t　]*\S", re.M),
}


def main() -> int:
    if len(sys.argv) > 1:
        with open(sys.argv[1], encoding="utf-8") as f:
            text = f.read()
    else:
        text = sys.stdin.read()
    missing = [name for name, pattern in FIELDS.items() if not pattern.search(text)]
    for name in missing:
        print(f"missing: {name}", file=sys.stderr)
    return 1 if missing else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Expected results ／ 期待される結果

A report that passes (exit code 0, nothing printed) ／ 通る報告（終了コード 0、表示なし）:

```
Done: the March invoice was sent.
Checked: sent-mail folder, the message to the client
At: 2027-03-31 16:05 JST
Scope: messages sent on 2027-03-31
```

A report that fails (exit code 1; prints `missing: at` and `missing: scope`) ／ 通らない報告（終了コード 1、`missing: at` と `missing: scope` を表示）:

```
Done: the March invoice was sent.
Checked: sent-mail folder
```

A time without a time zone (for example `At: 2027-03-31 16:05`) also fails, as `missing: at`. ／ 時間帯の無い時刻（例：`At: 2027-03-31 16:05`）も `missing: at` で通らない。
