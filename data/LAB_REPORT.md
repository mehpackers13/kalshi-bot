# Strategy Lab — 2026-12-05T18:55:24Z

381028 settled markets (380891 with executable candle quotes), 8136 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 266719 markets; the newest 114309 were held out and never used to pick a rule.

**Rules passing all four gates: 10.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 8136 rules tested together (cutoff p<=0.02751). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

10 rules cleared gates 1, 2 and 4; 10 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 116.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 8 | +40.7 | [+34.9, +46.5] | None | 40.7 | — (0) | 0 | ·YY· |  |
| series:KXLIGAPORTUGAL2GAME YES-price 30%-70% buy NO | 5 | +37.2 | [+33.6, +40.8] | None | 37.2 | +15.2 (6) | 0 | ·YY· |  |
| series:KXVLEAGUE1SPREAD YES-price 30%-70% buy NO | 5 | +32.0 | [+29.3, +34.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPTOTAL YES-price 70%-90% buy YES | 9 | +24.3 | [+22.8, +25.8] | None | 24.4 | — (0) | 0 | ·YY· |  |
| family:KXECULP YES-price 70%-90% buy YES | 9 | +24.3 | [+22.8, +25.8] | None | 24.4 | — (0) | 0 | ·YY· |  |
| series:KXLOWTPHX YES-price 70%-90% buy YES | 5 | +24.6 | [+22.5, +26.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXEFLL1GAME YES-price 70%-90% buy YES | 5 | +23.4 | [+20.3, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1TOTAL YES-price 70%-90% buy YES | 6 | +22.3 | [+20.2, +24.4] | None | 22.4 | — (0) | 0 | ·YY· |  |
| family:KXSERIEB YES-price 70%-90% buy YES | 13 | +21.5 | [+19.7, +23.2] | 20.0 | 22.38 | +20.7 (11) | 0 | ·YYY |  |
| series:KXSERIEBTOTAL YES-price 70%-90% buy YES | 13 | +21.5 | [+19.7, +23.2] | 20.0 | 22.38 | +20.4 (11) | 0 | ·YYY |  |
| series:KXINDSLTOTAL YES-price 30%-70% buy NO | 5 | +37.2 | [+19.4, +55.0] | None | None | — (0) | 2.9e-05 | ·YY· |  |
| series:KXAUTBUNDESTOTAL YES-price 70%-90% buy YES | 7 | +21.0 | [+19.2, +22.8] | None | 20.8 | -22.0 (5) | 0 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.0 | None | — (0) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 6 | +22.8 | [+19.1, +26.6] | None | 24.2 | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 6 | +22.7 | [+19.1, +26.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXEFLCUP1HTOTAL YES-price 70%-90% buy YES | 7 | +21.1 | [+18.9, +23.4] | None | 21.14 | — (0) | 0 | ·YY· |  |
| series:KXBRASILEIROGAME YES-price 70%-90% buy YES | 6 | +20.9 | [+17.7, +24.1] | None | None | — (0) | 0 | ·YY· |  |
| family:KXLIGAPORTUGAL2 YES-price 30%-70% buy NO | 5 | +31.1 | [+17.1, +45.1] | None | 31.1 | +8.8 (6) | 8.3e-06 | ·YY· |  |
| series:KXLNBELITEGAME YES-price 10%-30% buy NO | 9 | +20.6 | [+16.9, +24.2] | None | 19.4 | — (0) | 0 | ·YY· |  |
| series:KXAFCON1HTOTAL YES-price 70%-90% buy YES | 7 | +21.0 | [+16.8, +25.2] | 21.0 | None | +5.5 (6) | 0 | ·YY· |  |
| series:KXNBAPTSLEADER YES-price 10%-30% buy YES | 35 | +32.6 | [+16.7, +48.6] | None | 32.63 | -5.0 (11) | 4.3e-05 | ·YY· |  |
| series:KXBRENTW YES-price 70%-90% buy YES | 8 | +20.1 | [+16.6, +23.5] | 21.3 | None | — (0) | 0 | ·YY· |  |
| series:KXALLSVENSKANTOTAL YES-price 10%-30% buy NO | 21 | +17.5 | [+15.9, +19.0] | 17.14 | 17.64 | — (0) | 0 | ·YY· |  |
| series:KXLIGAFTOTAL YES-price 10%-30% buy NO | 7 | +17.9 | [+15.3, +20.4] | None | 16.67 | — (0) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 5 | +19.2 | [+15.3, +23.1] | 19.2 | None | — (0) | 0 | ·YY· |  |
