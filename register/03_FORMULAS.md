# Register formulas

The computed columns and counters for `01_REGISTER.csv`, written as Google Sheets formulas.
Column formulas are the ones shown on the Automation layer tab. The counters are the same
rules `renderCounts()` applies in `index.html`.

## Setup

1. Import `01_REGISTER.csv` into a tab named `Register`. It fills columns A to V.
2. Import `02_REVIEW_CYCLES.csv` into a tab named `Cycles`.
3. Put the formulas below in row 2 of columns W to AB and fill down.

`TODAY()` gives live staleness. The page uses a fixed as-at date so its figures stay
reproducible: replace `TODAY()` with `DATE(2026,8,18)` to get the same numbers.

## Computed columns

| Column | Name | Formula |
|---|---|---|
| W | DAYS_SINCE | `=IF($N2="","never",TODAY()-$N2)` |
| X | STALE | `=IF($N2="","NEVER",IF(TODAY()-$N2>VLOOKUP($M2,Cycles!$A:$B,2,FALSE),"STALE",""))` |
| Y | PROVENANCE | `=IF(OR($P2="",$Q2="",$R2=""),"INCOMPLETE","")` |
| Z | PROVABLE | `=IF(AND($S2<>"",$T2<>"",$U2<>""),"yes","NO")` |
| AA | ORPHANED | `=IF($P2="","ORPHANED","")` |
| AB | SHARED_WITH | `=TEXTJOIN(", ",TRUE,UNIQUE(FILTER($B$2:$B,$K$2:$K=$K2,$B$2:$B<>$B2)))` |

SHARED_WITH only matters where `scope` (column H) is `global`. The page leaves it empty for
market-scoped rows. `FILTER` returns an error when no other market shares the control, so
wrap it in `IFERROR(…,"")` if you want a blank cell.

## Counters

| Status bar | Formula | As at 2026-08-18 |
|---|---|---|
| REQUIREMENTS | `=COUNTA(A2:A)` | 20 |
| MARKETS modelled | `=COUNTUNIQUE(B2:B)` | 4 |
| CONTROLS | `=COUNTUNIQUE(K2:K)` | 17 |
| UNPROVABLE (requirements) | `=COUNTIF(Z2:Z,"NO")` | 5 |
| Unprovable controls | `=COUNTUNIQUE(FILTER(K2:K,Z2:Z="NO",K2:K<>""))` | 4 |
| ORPHANED | `=COUNTIF(AA2:AA,"ORPHANED")` | 4 |
| GAPS | `=COUNTIF(O2:O,"Gap")` | 1 |
| PARTIAL | `=COUNTIF(O2:O,"Partial")` | 3 |
| STALE REG | `=COUNTIF(X2:X,"STALE")+COUNTIF(X2:X,"NEVER")` | 6 |
| Incomplete chain | `=COUNTIF(Y2:Y,"INCOMPLETE")` | 8 |

SUPERSEDED, STALE DOC, SILENT and the total of reported markets are not in this list. They
are computed from the source, document, control and market records in `index.html`, which are
not part of the register CSV.
