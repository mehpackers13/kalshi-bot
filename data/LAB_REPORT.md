# Strategy Lab — 2026-12-13T22:39:36Z

459453 settled markets (459304 with executable candle quotes), 8762 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 321617 markets; the newest 137836 were held out and never used to pick a rule.

**Rules passing all four gates: 11.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 8762 rules tested together (cutoff p<=0.02845). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

11 rules cleared gates 1, 2 and 4; 11 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 141.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 10 | +40.6 | [+36.0, +45.2] | None | 40.61 | — (0) | 0 | ·YY· |  |
| series:KXKLEAGUESPREAD YES-price 30%-70% buy NO | 6 | +36.2 | [+33.0, +39.3] | 36.17 | None | — (0) | 0 | ·YY· |  |
| series:KXSRBSLSPREAD YES-price 30%-70% buy NO | 5 | +35.4 | [+30.9, +39.9] | None | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1SPREAD YES-price 30%-70% buy NO | 7 | +33.6 | [+29.9, +37.2] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPSPREAD YES-price 30%-70% buy NO | 6 | +31.0 | [+29.1, +32.9] | None | None | — (0) | 0 | ·YY· |  |
| series:KXHIGHTSATX YES-price 70%-90% buy YES | 5 | +25.8 | [+23.9, +27.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 70%-90% buy YES | 5 | +25.4 | [+23.2, +27.6] | 25.4 | None | — (0) | 0 | ·YY· |  |
| series:KXTWEEDEDIVBTTS YES-price 70%-90% buy YES | 5 | +25.2 | [+22.6, +27.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXLOWTPHX YES-price 70%-90% buy YES | 5 | +24.6 | [+22.5, +26.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 10%-30% buy NO | 5 | +24.4 | [+22.2, +26.6] | None | None | — (0) | 0 | ·YY· |  |
| series:KXSERIEAGAME YES-price 70%-90% buy YES | 5 | +23.2 | [+21.3, +25.1] | None | None | -15.8 (5) | 0 | ·YY· |  |
| series:KXEFLL1GAME YES-price 70%-90% buy YES | 5 | +23.4 | [+20.3, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| series:KXINDSLTOTAL YES-price 30%-70% buy NO | 5 | +37.2 | [+19.4, +55.0] | None | None | — (0) | 2.9e-05 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.0 | None | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 6 | +22.7 | [+19.1, +26.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXK2LEAGUEGAME YES-price 70%-90% buy YES | 5 | +23.2 | [+19.0, +27.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXAFCON1HTOTAL YES-price 70%-90% buy YES | 11 | +21.7 | [+18.9, +24.6] | 21.0 | None | — (0) | 0 | ·YY· |  |
| series:KXEFLCUP1HTOTAL YES-price 70%-90% buy YES | 7 | +21.1 | [+18.9, +23.4] | None | 21.14 | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESTOTAL YES-price 70%-90% buy YES | 8 | +20.5 | [+18.7, +22.3] | None | 20.8 | -24.7 (7) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 7 | +21.7 | [+17.8, +25.6] | None | 22.67 | — (0) | 0 | ·YY· |  |
| series:KXBRASILEIROGAME YES-price 70%-90% buy YES | 6 | +20.9 | [+17.7, +24.1] | None | None | — (0) | 0 | ·YY· |  |
| series:KXSUPERLIGGAME YES-price 70%-90% buy YES | 6 | +21.5 | [+17.7, +25.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 8 | +20.2 | [+17.4, +23.1] | 20.25 | None | — (0) | 0 | ·YY· |  |
| series:KXSVNPLSPREAD YES-price 10%-30% buy NO | 5 | +20.4 | [+17.0, +23.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXLNBELITEGAME YES-price 10%-30% buy NO | 9 | +20.6 | [+16.9, +24.2] | 20.0 | None | — (0) | 0 | ·YY· |  |
