# Strategy Lab — 2026-12-04T15:49:10Z

364609 settled markets (364472 with executable candle quotes), 8058 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 255226 markets; the newest 109383 were held out and never used to pick a rule.

**Rules passing all four gates: 10.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 8058 rules tested together (cutoff p<=0.02697). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

10 rules cleared gates 1, 2 and 4; 10 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 113.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 8 | +40.7 | [+34.9, +46.5] | None | 40.7 | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1SPREAD YES-price 30%-70% buy NO | 5 | +32.0 | [+29.3, +34.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXNHLAST YES-price 70%-90% buy YES | 6 | +25.6 | [+24.0, +27.2] | None | 25.2 | +4.0 (5) | 0 | ·YY· |  |
| series:KXLOWTPHX YES-price 70%-90% buy YES | 5 | +24.6 | [+22.5, +26.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPTOTAL YES-price 70%-90% buy YES | 5 | +24.4 | [+22.2, +26.6] | None | None | — (0) | 0 | ·YY· |  |
| family:KXECULP YES-price 70%-90% buy YES | 5 | +24.4 | [+22.2, +26.6] | None | None | — (0) | 0 | ·YY· |  |
| series:KXEFLL1GAME YES-price 70%-90% buy YES | 5 | +23.4 | [+20.3, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1TOTAL YES-price 70%-90% buy YES | 6 | +22.3 | [+20.2, +24.4] | None | 22.4 | — (0) | 0 | ·YY· |  |
| family:KXSERIEB YES-price 70%-90% buy YES | 13 | +21.5 | [+19.7, +23.2] | 20.0 | 22.38 | +20.6 (8) | 0 | ·YY· |  |
| series:KXSERIEBTOTAL YES-price 70%-90% buy YES | 13 | +21.5 | [+19.7, +23.2] | 20.0 | 22.38 | +20.6 (8) | 0 | ·YY· |  |
| series:KXINDSLTOTAL YES-price 30%-70% buy NO | 5 | +37.2 | [+19.4, +55.0] | None | None | — (0) | 2.9e-05 | ·YY· |  |
| series:KXAUTBUNDESTOTAL YES-price 70%-90% buy YES | 7 | +21.0 | [+19.2, +22.8] | None | 20.33 | — (0) | 0 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.0 | None | — (0) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 6 | +22.8 | [+19.1, +26.6] | None | 24.2 | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 6 | +22.7 | [+19.1, +26.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXEFLCUP1HTOTAL YES-price 70%-90% buy YES | 7 | +21.1 | [+18.9, +23.4] | None | 21.14 | — (0) | 0 | ·YY· |  |
| series:KXLNBELITEGAME YES-price 10%-30% buy NO | 9 | +20.6 | [+16.9, +24.2] | None | 19.4 | — (0) | 0 | ·YY· |  |
| series:KXAFCON1HTOTAL YES-price 70%-90% buy YES | 7 | +21.0 | [+16.8, +25.2] | 21.0 | None | +5.5 (6) | 0 | ·YY· |  |
| series:KXBRASILEIROGAME YES-price 70%-90% buy YES | 5 | +20.0 | [+16.8, +23.2] | None | None | — (0) | 0 | ·YY· |  |
| series:KXBRENTW YES-price 70%-90% buy YES | 8 | +20.1 | [+16.6, +23.5] | 21.3 | None | — (0) | 0 | ·YY· |  |
| series:KXTACAPORTSPREAD YES-price 30%-70% buy NO | 12 | +33.0 | [+16.5, +49.5] | 23.8 | 39.64 | — (0) | 6.3e-05 | ·YY· |  |
| series:KXALLSVENSKANTOTAL YES-price 10%-30% buy NO | 21 | +17.5 | [+15.9, +19.0] | 17.14 | 17.64 | — (0) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 5 | +19.2 | [+15.3, +23.1] | 19.2 | None | — (0) | 0 | ·YY· |  |
| series:KXMIDTERMMOV YES-price 10%-30% buy NO | 15 | +16.6 | [+15.3, +18.0] | None | 16.65 | -82.8 (8) | 0 | ·YY· |  |
| series:KXAAAGASD YES-price 10%-30% buy NO | 20 | +16.6 | [+15.1, +18.0] | 15.85 | 17.44 | +2.7 (7) | 0 | ·YY· |  |
