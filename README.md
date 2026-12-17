# binaric-time

Pure-math time & calendar library for [Binaric](https://github.com/creative-artistic-technology-camp/binaric).
**Zero effects, zero dependencies** — every function is a pure `(program [] ...)` graph over `i64`/`bool`/`str`,
so it can be called from anywhere (including privilege-restricted device bundles) and adds no capability to its
callers.

It is the drop-in date-header engine for `bhttpd` (and any other HTTP server): pass in a Unix timestamp, get a
correct RFC 7231 `IMF-fixdate` string back.

## Public API

All functions are pure (`[]` effect list). Unix timestamps are `i64` seconds since 1970-01-01.

| Root | Signature | Description |
| :--- | :--- | :--- |
| `div_floor` | `(i64, i64) -> i64` | Mathematical floor division (rounds toward −∞). |
| `mod_floor` | `(i64, i64) -> i64` | Mathematical floor modulus, result in `[0, n)`. |
| `is_leap_year` | `(i64) -> bool` | Proleptic Gregorian leap-year test. |
| `days_in_month` | `(i64, i64) -> i64` | Days in `(year, month 1..12)`. |
| `days_from_civil` | `(i64, i64, i64) -> i64` | `(y, m, d)` → days since 1970-01-01. |
| `civil_from_days` | `(i64) -> (i64, i64, i64)` | Days since epoch → `(y, m, d)`. |
| `weekday_from_days` | `(i64) -> i64` | Day-of-week, `0`=Sunday … `6`=Saturday. |
| `unix_ts_to_days` | `(i64) -> i64` | Timestamp → whole days since epoch (floor). |
| `unix_ts_to_secs` | `(i64) -> i64` | Timestamp → seconds since midnight (`0..86399`). |
| `unix_ts_to_ymd` | `(i64) -> (i64, i64, i64)` | Timestamp → broken-down `(y, m, d)`. |
| `pad2` | `(i64) -> str` | Zero-pad a number `< 100` to two digits. |
| `weekday_name` | `(i64) -> str` | RFC 7231 short weekday name (`Sun`…`Sat`). |
| `month_name` | `(i64) -> str` | RFC 7231 short month name (`Jan`…`Dec`). |
| `http_date` | `(i64) -> str` | Timestamp → RFC 7231 `IMF-fixdate`. |

The calendar core is [Howard Hinnant's `chrono`-compatible algorithm](http://howardhinnant.github.io/date_algorithms.html),
exact for the full proleptic Gregorian calendar (pre-1970 and post-9999 included).

## Example

```
binaric store run http_date 784111777
; results: ["Str(\"Sun, 06 Nov 1994 08:49:37 GMT\")"]
```

In another project, after `binaric pkg get <author_fp>/binaric-time`, call it as:

```sexpr
(program [clock] ((%clk (cap clock))) -> ((cap clock) str)
  ((%clk2 %now) (bedrock clock_now_ms %clk))
  (%ms (const i64 1000))
  ((%ok %secs) (prim div_s %now %ms))
  (%date (call @time/http_date %secs))
  (results %clk2 %date))
```

## Layout

```text
binaric-time/
├── README.md
├── LICENSE
├── binaric.json
├── lib/            # .sexpr sources (one root per file)
├── keys/           # committed public keys only (*.bpub.json)
├── .binaric/       # git-native object store
└── dist/           # built & signed .bnr / .pkg.json (gitignored)
```

## Build, test, and publish

```bash
binaric project import-dir lib
binaric project check --strict
binaric project test
binaric project build --all
binaric bundle sign dist/binaric-time.bnr --key ~/.config/binaric/keys/author.bkey.json
binaric pkg record dist/binaric-time.bnr --key ~/.config/binaric/keys/author.bkey.json --name binaric-time --seq 1 -o dist/binaric-time.pkg.json
```

Live catalog URL: _(to be filled in after the static mirror is published to GitHub Pages)_
