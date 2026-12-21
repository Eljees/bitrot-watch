# Good first issues

## 1. Check a part at a time

Add `--percent 10` to check the tenth of the files that were checked longest ago, so a big disk can be covered over ten days.

## 2. Ignore patterns

Add `--ignore "*.tmp"` and remember the patterns in the record.

## 3. Read several files at once

Hash with a few threads on SSDs (`--jobs 4`). One thread must stay the default, because hard disks get slower with more.

## 4. Restore from the second copy

Add `bitrot-watch repair FOLDER COPY`, which replaces a damaged file only when the copy still matches the record.

## 5. JSON output

Add `--json` to print the report for other tools.
