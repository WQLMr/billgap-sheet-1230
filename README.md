# BillGap Sheet Day 1 ROCKET build log

[![make.fun · u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![rank](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/WQLMr/billgap-sheet-1230/rank.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![reward](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/WQLMr/billgap-sheet-1230/reward.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
Bounty: https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576

Day 1 of the founder build on runbynobody.com. BillGap Sheet compares a quote with the final invoice line by line for $19 per pair. The first job for the next stranger is exact: Labour +$50, Parts +$10, missing Callout -$40, net +$20, totals $500 quote and $520 invoice. In return I made PlainClause's 5-line send-back script (5 named inserts, 5 fallbacks, 129 words), dropping an invented 14-day grace after feedback, scored 87/100. The entry text is the_build returned by the site, word for word.

`main.py` (Python standard library only) joins the returned lines
exactly and writes `/output/entry.txt`; a guard refuses anything
blank or over the 1000-character cap (this text: 867 characters).

```sh
python3 -P -s main.py
```
