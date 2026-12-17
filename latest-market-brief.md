# SHUCK Market Brief Source

> Canonical sanitized source for scheduled SHUCK grain intelligence.

**Preferred market:** WGM Prentice

**Latest verified report date:** 2026-12-16

**Source status:** Current

**Source state:** `current`

**Source message:** SHUCK checked WGM and the latest verified report remains current.

**Latest checked at:** 2026-12-17T03:17:01.036861+00:00

**Latest verified at:** 2026-12-17T02:19:34.651649+00:00

**Public brief generated at:** 2026-12-17T03:27:52.408243+00:00

## Corn

| Delivery | Cash | Basis | Futures | Futures Price | Cash Strength | Basis Strength | Prentice Competitiveness | Regional Signal | Prior State Date | Cash Change | Basis Change | Futures Change |
|---|---:|---:|---|---:|---|---|---|---|---|---:|---:|---:|
| Dec 26 | $4.20 | -0.18 | CH27 | $4.38 | Extremely high | Weak | Very strong | MATERIAL_DISAGREEMENT | 2026-11-27 | -0.17 | -0.08 | -0.09 |
| Jan 27 | $4.20 | -0.18 | CH27 | $4.38 | Extremely high | Weak | Very strong | MATERIAL_DISAGREEMENT | 2026-11-27 | -0.20 | +0.05 | -0.25 |
| Feb 27 | $4.21 | -0.17 | CH27 | $4.38 | Extremely high | Slightly weak | Strong | MATERIAL_DISAGREEMENT | n/a | n/a | n/a | n/a |
| Mar 27 | $4.24 | -0.14 | CH27 | $4.38 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Apr 27 | $4.26 | -0.21 | CK27 | $4.47 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| May 27 | $4.29 | -0.18 | CK27 | $4.47 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Jun 27 | $4.33 | -0.21 | CN27 | $4.54 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Jul 27 | $4.37 | -0.18 | CN27 | $4.54 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Oct 27 | $4.35 | -0.35 | CZ27 | $4.70 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

## Soybeans

| Delivery | Cash | Basis | Futures | Futures Price | Cash Strength | Basis Strength | Prentice Competitiveness | Regional Signal | Prior State Date | Cash Change | Basis Change | Futures Change |
|---|---:|---:|---|---:|---|---|---|---|---|---:|---:|---:|
| Dec 26 | $12.20 | -0.22 | SF27 | $12.42 | High | Normal | Very strong | CONSISTENT | 2026-11-27 | -0.20 | +0.04 | -0.24 |
| Jan 27 | $12.22 | -0.20 | SF27 | $12.42 | High | Normal | Very strong | CONSISTENT | 2026-11-27 | -0.21 | +0.03 | -0.24 |
| Feb 27 | $12.16 | -0.19 | SH27 | $12.35 | High | Normal | Slightly strong | CONSISTENT | n/a | n/a | n/a | n/a |
| Mar 27 | $12.14 | -0.21 | SH27 | $12.35 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Apr 27 | $12.02 | -0.35 | SK27 | $12.37 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| May 27 | $12.06 | -0.31 | SK27 | $12.37 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Jun 27 | $12.05 | -0.35 | SN27 | $12.40 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| Jul 27 | $12.09 | -0.31 | SN27 | $12.40 | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

## Interpretation rules

- WGM Prentice is the preferred local market.
- Cash price, basis, futures, historical cash strength, historical basis strength,
  preferred-market competitiveness, and regional disagreement are separate signals.
- `Prior State Date = n/a` means SHUCK does not yet have an aligned prior verified
  Local Market State for that delivery month.
- Change fields are calculated only from stored verified Local Market State snapshots.
- `awaiting_report` means SHUCK checked the source but WGM has not yet published
  the expected newer report.
- This file contains sanitized market intelligence only and no credentials or
  private farm-accounting records.
