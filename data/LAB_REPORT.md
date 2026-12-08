# Strategy Lab — 2026-12-08T19:30:49Z

412690 settled markets (412541 with executable candle quotes), 8353 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 288883 markets; the newest 123807 were held out and never used to pick a rule.

**Rules passing all four gates: 10.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 8353 rules tested together (cutoff p<=0.02796). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

10 rules cleared gates 1, 2 and 4; 10 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 131.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 9 | +40.6 | [+35.4, +45.7] | None | 40.57 | — (0) | 0 | ·YY· |  |
| series:KXLIGAPORTUGAL2GAME YES-price 30%-70% buy NO | 5 | +37.2 | [+33.6, +40.8] | None | 37.2 | +19.7 (7) | 0 | ·YY· |  |
| series:KXKLEAGUESPREAD YES-price 30%-70% buy NO | 5 | +36.8 | [+33.3, +40.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXSRBSLSPREAD YES-price 30%-70% buy NO | 5 | +35.4 | [+30.9, +39.9] | None | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1SPREAD YES-price 30%-70% buy NO | 5 | +32.0 | [+29.3, +34.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPSPREAD YES-price 30%-70% buy NO | 6 | +31.0 | [+29.1, +32.9] | None | None | — (0) | 0 | ·YY· |  |
| series:KXLOWTPHX YES-price 70%-90% buy YES | 5 | +24.6 | [+22.5, +26.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXEFLL1GAME YES-price 70%-90% buy YES | 5 | +23.4 | [+20.3, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1TOTAL YES-price 70%-90% buy YES | 6 | +22.3 | [+20.2, +24.4] | None | 22.4 | — (0) | 0 | ·YY· |  |
| family:KXSERIEB YES-price 70%-90% buy YES | 14 | +21.6 | [+20.0, +23.2] | 20.5 | 22.38 | +20.9 (14) | 0 | ·YYY |  |
| series:KXSERIEBTOTAL YES-price 70%-90% buy YES | 14 | +21.6 | [+20.0, +23.2] | 20.5 | 22.38 | +20.6 (14) | 0 | ·YYY |  |
| series:KXINDSLTOTAL YES-price 30%-70% buy NO | 5 | +37.2 | [+19.4, +55.0] | None | None | — (0) | 2.9e-05 | ·YY· |  |
| series:KXAUTBUNDESTOTAL YES-price 70%-90% buy YES | 7 | +21.0 | [+19.2, +22.8] | None | 20.33 | -22.0 (5) | 0 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.0 | None | — (0) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 6 | +22.8 | [+19.1, +26.6] | None | 24.2 | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 6 | +22.7 | [+19.1, +26.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXEFLCUP1HTOTAL YES-price 70%-90% buy YES | 7 | +21.1 | [+18.9, +23.4] | None | 21.14 | — (0) | 0 | ·YY· |  |
| series:KXBRASILEIROGAME YES-price 70%-90% buy YES | 6 | +20.9 | [+17.7, +24.1] | None | None | — (0) | 0 | ·YY· |  |
| series:KXSUPERLIGGAME YES-price 70%-90% buy YES | 5 | +22.0 | [+17.5, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| family:KXLIGAPORTUGAL2 YES-price 30%-70% buy NO | 5 | +31.1 | [+17.1, +45.1] | None | 31.1 | +18.7 (8) | 8.3e-06 | ·YY· |  |
| series:KXLNBELITEGAME YES-price 10%-30% buy NO | 9 | +20.6 | [+16.9, +24.2] | None | 19.4 | — (0) | 0 | ·YY· |  |
| series:KXAFCON1HTOTAL YES-price 70%-90% buy YES | 7 | +21.0 | [+16.8, +25.2] | 21.0 | None | +5.5 (6) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 7 | +19.6 | [+16.8, +22.4] | 19.57 | None | — (0) | 0 | ·YY· |  |
| series:KXBRENTW YES-price 70%-90% buy YES | 8 | +20.1 | [+16.6, +23.5] | 21.3 | None | — (0) | 0 | ·YY· |  |
| series:KXALLSVENSKANTOTAL YES-price 10%-30% buy NO | 22 | +17.5 | [+16.0, +19.0] | 17.25 | 17.64 | — (0) | 0 | ·YY· |  |
