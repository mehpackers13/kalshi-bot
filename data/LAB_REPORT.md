# Strategy Lab — 2026-12-31T00:17:37Z

712193 settled markets (712010 with executable candle quotes), 10100 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 498535 markets; the newest 213658 were held out and never used to pick a rule.

**Rules passing all four gates: 15.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 10100 rules tested together (cutoff p<=0.02983). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

15 rules cleared gates 1, 2 and 4; 15 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 217.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXKLEAGUESPREAD YES-price 30%-70% buy NO | 6 | +36.2 | [+33.0, +39.3] | 36.17 | None | — (0) | 0 | ·YY· |  |
| series:KXAFCON1HSPREAD YES-price 30%-70% buy NO | 5 | +36.2 | [+31.2, +41.2] | None | None | — (0) | 0 | ·YY· |  |
| series:KXCZEFNLSPREAD YES-price 30%-70% buy NO | 7 | +35.0 | [+30.3, +39.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPSPREAD YES-price 30%-70% buy NO | 11 | +32.0 | [+29.6, +34.4] | 31.6 | 32.33 | — (0) | 0 | ·YY· |  |
| series:KXHIGHTSATX YES-price 70%-90% buy YES | 5 | +25.8 | [+23.9, +27.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 70%-90% buy YES | 6 | +25.7 | [+23.8, +27.5] | 25.67 | None | — (0) | 0 | ·YY· |  |
| series:KXBUNDESLIGAFTTS YES-price 30%-70% buy YES | 7 | +38.4 | [+23.2, +53.5] | 39.25 | None | +18.8 (5) | 4.3e-07 | ·YY· |  |
| series:KXMLBGAME YES-price 10%-30% buy NO | 6 | +24.8 | [+22.9, +26.8] | 24.83 | None | — (0) | 0 | ·YY· |  |
| series:KXTWEEDEDIVBTTS YES-price 70%-90% buy YES | 5 | +25.2 | [+22.6, +27.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXHIGHTPHX YES-price 70%-90% buy YES | 5 | +25.6 | [+22.2, +29.0] | None | 25.6 | — (0) | 0 | ·YY· |  |
| series:KXSERIEAGAME YES-price 70%-90% buy YES | 12 | +23.2 | [+21.8, +24.8] | None | 24.0 | -34.7 (7) | 0 | ·YY· |  |
| series:KXCHNSLGAME YES-price 70%-90% buy YES | 5 | +23.8 | [+21.2, +26.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXK2LEAGUEGAME YES-price 70%-90% buy YES | 7 | +23.4 | [+20.5, +26.4] | None | 24.0 | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 7 | +22.6 | [+19.5, +25.6] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 12 | +33.5 | [+19.3, +47.8] | None | 33.51 | — (0) | 2.6e-06 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.5 | None | — (0) | 0 | ·YY· |  |
| series:KXHNLTOTAL YES-price 70%-90% buy YES | 8 | +20.5 | [+17.9, +23.1] | None | None | +20.6 (7) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 9 | +20.2 | [+17.8, +22.7] | 20.22 | None | — (0) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 8 | +21.1 | [+17.6, +24.7] | None | 21.86 | — (0) | 0 | ·YY· |  |
| series:KXSAUDIPLGAME YES-price 70%-90% buy YES | 9 | +20.7 | [+17.4, +23.9] | 20.33 | None | +7.7 (9) | 0 | ·YY· |  |
| series:KXATPSSPREAD YES-price 10%-30% buy NO | 6 | +20.7 | [+17.2, +24.1] | 20.67 | None | — (0) | 0 | ·YY· |  |
| series:KXSUPERLIGGAME YES-price 70%-90% buy YES | 10 | +19.9 | [+17.0, +22.8] | 20.2 | 19.6 | +8.1 (7) | 0 | ·YY· |  |
| series:KXLOWTSEA YES-price 70%-90% buy YES | 5 | +21.6 | [+16.4, +26.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXCOUPEDEFRANCETOTAL YES-price 70%-90% buy YES | 7 | +19.7 | [+16.4, +23.0] | None | 19.71 | +5.7 (20) | 0 | ·YYY |  |
| series:KXNCAAMBRACE YES-price 70%-90% buy YES | 5 | +23.0 | [+16.3, +29.7] | None | 23.0 | +6.0 (6) | 6.3e-12 | ·YY· |  |
