# Strategy Lab — 2026-12-26T02:13:21Z

648163 settled markets (647992 with executable candle quotes), 9714 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 453714 markets; the newest 194449 were held out and never used to pick a rule.

**Rules passing all four gates: 12.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 9714 rules tested together (cutoff p<=0.02950). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

13 rules cleared gates 1, 2 and 4; 12 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 201.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXLALIGA1HSPREAD YES-price 30%-70% buy YES | 5 | +59.6 | [+52.5, +66.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXKLEAGUESPREAD YES-price 30%-70% buy NO | 6 | +36.2 | [+33.0, +39.3] | 36.17 | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1SPREAD YES-price 30%-70% buy NO | 10 | +35.3 | [+31.9, +38.7] | None | 34.33 | -22.4 (7) | 0 | ·YY· |  |
| series:KXAFCON1HSPREAD YES-price 30%-70% buy NO | 5 | +36.2 | [+31.2, +41.2] | None | None | — (0) | 0 | ·YY· |  |
| series:KXCZEFNLSPREAD YES-price 30%-70% buy NO | 7 | +35.0 | [+30.3, +39.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPSPREAD YES-price 30%-70% buy NO | 10 | +32.3 | [+29.8, +34.8] | 31.6 | 33.0 | — (0) | 0 | ·YY· |  |
| series:KXHIGHTSATX YES-price 70%-90% buy YES | 5 | +25.8 | [+23.9, +27.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 70%-90% buy YES | 6 | +25.7 | [+23.8, +27.5] | 25.67 | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 10%-30% buy NO | 6 | +24.8 | [+22.9, +26.8] | 24.83 | None | — (0) | 0 | ·YY· |  |
| series:KXTWEEDEDIVBTTS YES-price 70%-90% buy YES | 5 | +25.2 | [+22.6, +27.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXHIGHTPHX YES-price 70%-90% buy YES | 5 | +25.6 | [+22.2, +29.0] | None | 25.6 | — (0) | 0 | ·YY· |  |
| series:KXLOWTPHX YES-price 70%-90% buy YES | 6 | +24.0 | [+21.9, +26.1] | None | 23.4 | -1.2 (6) | 0 | ·YY· |  |
| series:KXLIGUE1GAME YES-price 70%-90% buy YES | 5 | +25.4 | [+21.2, +29.6] | None | None | -17.8 (5) | 0 | ·YY· |  |
| series:KXCHNSLGAME YES-price 70%-90% buy YES | 5 | +23.8 | [+21.2, +26.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXSERIEAGAME YES-price 70%-90% buy YES | 8 | +23.0 | [+21.1, +24.9] | None | 24.17 | -13.4 (11) | 0 | ·YY· |  |
| series:KXEFLL1GAME YES-price 70%-90% buy YES | 5 | +23.4 | [+20.3, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 12 | +33.5 | [+19.3, +47.8] | None | 33.51 | — (0) | 2.6e-06 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.5 | None | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 6 | +22.7 | [+19.1, +26.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXK2LEAGUEGAME YES-price 70%-90% buy YES | 5 | +23.2 | [+19.0, +27.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESTOTAL YES-price 70%-90% buy YES | 9 | +20.2 | [+18.5, +21.9] | None | 20.33 | -12.2 (10) | 0 | ·YY· |  |
| series:KXSUPERLIGGAME YES-price 70%-90% buy YES | 8 | +21.1 | [+18.3, +23.9] | 20.2 | None | +8.0 (8) | 0 | ·YY· |  |
| family:KXCONMEBOLSUD YES-price 70%-90% buy YES | 6 | +23.2 | [+18.2, +28.3] | 23.25 | None | — (0) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 7 | +21.7 | [+17.8, +25.6] | None | 22.67 | — (0) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 9 | +20.2 | [+17.8, +22.7] | 20.22 | None | — (0) | 0 | ·YY· |  |
