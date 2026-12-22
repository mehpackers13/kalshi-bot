# Strategy Lab — 2026-12-22T20:21:27Z

600006 settled markets (599835 with executable candle quotes), 9492 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 420004 markets; the newest 180002 were held out and never used to pick a rule.

**Rules passing all four gates: 15.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 9492 rules tested together (cutoff p<=0.02916). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

15 rules cleared gates 1, 2 and 4; 15 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 192.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXNBATOTALPRECISE YES-price 30%-70% buy YES | 5 | +44.7 | [+40.0, +49.4] | None | 44.7 | -12.9 (15) | 0 | ·YY· |  |
| series:KXKLEAGUESPREAD YES-price 30%-70% buy NO | 6 | +36.2 | [+33.0, +39.3] | 36.17 | None | — (0) | 0 | ·YY· |  |
| series:KXVLEAGUE1SPREAD YES-price 30%-70% buy NO | 9 | +34.4 | [+31.2, +37.7] | None | 34.33 | -16.0 (6) | 0 | ·YY· |  |
| series:KXAFCON1HSPREAD YES-price 30%-70% buy NO | 5 | +36.2 | [+31.2, +41.2] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPSPREAD YES-price 30%-70% buy NO | 7 | +32.3 | [+29.3, +35.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXCZEFNLSPREAD YES-price 30%-70% buy NO | 6 | +34.2 | [+28.9, +39.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXHIGHTSATX YES-price 70%-90% buy YES | 5 | +25.8 | [+23.9, +27.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 70%-90% buy YES | 5 | +25.4 | [+23.2, +27.6] | 25.4 | None | — (0) | 0 | ·YY· |  |
| series:KXNFLFIRSTTDTEAM YES-price 70%-90% buy YES | 5 | +26.2 | [+23.1, +29.3] | None | None | +2.8 (9) | 0 | ·YY· |  |
| series:KXTWEEDEDIVBTTS YES-price 70%-90% buy YES | 5 | +25.2 | [+22.6, +27.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 10%-30% buy NO | 5 | +24.4 | [+22.2, +26.6] | 24.4 | None | — (0) | 0 | ·YY· |  |
| series:KXHIGHTPHX YES-price 70%-90% buy YES | 5 | +25.6 | [+22.2, +29.0] | None | 25.6 | — (0) | 0 | ·YY· |  |
| series:KXLOWTPHX YES-price 70%-90% buy YES | 6 | +24.0 | [+21.9, +26.1] | None | 23.4 | — (0) | 0 | ·YY· |  |
| series:KXCHNSLGAME YES-price 70%-90% buy YES | 5 | +23.8 | [+21.2, +26.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXSERIEAGAME YES-price 70%-90% buy YES | 8 | +23.0 | [+21.1, +24.9] | None | 24.17 | -14.2 (8) | 0 | ·YY· |  |
| series:KXEFLL1GAME YES-price 70%-90% buy YES | 5 | +23.4 | [+20.3, +26.5] | None | None | — (0) | 0 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.5 | None | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 6 | +22.7 | [+19.1, +26.3] | None | None | — (0) | 0 | ·YY· |  |
| series:KXK2LEAGUEGAME YES-price 70%-90% buy YES | 5 | +23.2 | [+19.0, +27.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESTOTAL YES-price 70%-90% buy YES | 9 | +20.2 | [+18.5, +21.9] | None | 20.33 | -16.1 (9) | 0 | ·YY· |  |
| series:KXSUPERLIGGAME YES-price 70%-90% buy YES | 7 | +21.3 | [+18.1, +24.5] | None | None | +6.6 (7) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 7 | +21.7 | [+17.8, +25.6] | None | 22.67 | — (0) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 9 | +20.2 | [+17.8, +22.7] | 20.22 | None | — (0) | 0 | ·YY· |  |
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 11 | +33.1 | [+17.5, +48.7] | None | 33.1 | — (0) | 2.2e-05 | ·YY· |  |
| series:KXHNLTOTAL YES-price 70%-90% buy YES | 7 | +19.6 | [+17.5, +21.7] | None | None | +21.3 (6) | 0 | ·YY· |  |
