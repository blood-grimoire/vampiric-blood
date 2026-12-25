<p align="center"><img src="assets/logo.png" alt="Vampiric Blood" width="280"></p>

# Vampiric Blood

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — it judges the event stream it is fed, nothing more.

A rate limiter with a thirst. Normally the governor serves from a token bucket. When the load spikes, the court activates the **surge**: for a fixed window the governor *feeds* — granting beyond the bucket and recording every borrowed unit as **blood debt**. Debt is repaid first out of future refill, before the bucket sees a drop. And the window ends on schedule whether the load does or not.

```
vamp capacity=5 refill=1 surge_cap=6 surge_window=20
0 surge
0 req 8     -> GRANT source=surge (bucket's 5 + 3 borrowed, debt 3)
3 req 2     -> refill repaid the debt first; borrows 2 more
```

Every verdict is printed with the state that produced it (`tokens=`, `debt=`), and the run closes with `TOTAL granted denied peak_debt` — the whole thirst, accounted.

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **4/4** — bucket service, surge feeding, the window ending mid-load, debt-first repayment
- Cross-check: **30 randomized surge scenarios** (random capacities, refills, caps, windows, event streams) match an independent Python implementation of the same rules exactly, line for line

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
