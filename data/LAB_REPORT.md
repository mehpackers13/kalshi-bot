# Strategy Lab — 2026-12-27T20:46:15Z

680159 settled markets (679976 with executable candle quotes), 9879 rules tested (group x YES-price bucket x side, taker fees included, entry = first traded hourly candle ask/bid).
Discovery used the oldest 476111 markets; the newest 204048 were held out and never used to pick a rule.

**Rules passing all four gates: 14.** A rule must clear:

1. **economic** — >=30 events, >=+1c/contract, 95% CI above 0, positive in both halves;
2. **adverse selection** — still positive after 1c extra slippage;
3. **multiple comparisons** — Benjamini-Hochberg at q=0.10 over all 9879 rules tested together (cutoff p<=0.02967). Without this, ~1 rule in 20 clears a 95% CI by pure chance, so a larger history yields MORE fake edges, not fewer;
4. **out of sample** — >=10 events in the held-out newest slice and >=+1c there too.

14 rules cleared gates 1, 2 and 4; 14 of those survived the FDR correction. The old VWAP method, with no fees, spread, FDR or holdout, would have passed 210.
A pass is a candidate for forward paper testing, not a proven edge, and never a live bet.

| Rule | Events | Net c | 95% range | Older | Newer | Holdout (n) | p | Gates 1/2/3/4 | Pass |
|---|---|---|---|---|---|---|---|---|---|
| series:KXLALIGA1HSPREAD YES-price 30%-70% buy YES | 5 | +59.6 | [+52.5, +66.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXKLEAGUESPREAD YES-price 30%-70% buy NO | 6 | +36.2 | [+33.0, +39.3] | 36.17 | None | — (0) | 0 | ·YY· |  |
| series:KXAFCON1HSPREAD YES-price 30%-70% buy NO | 5 | +36.2 | [+31.2, +41.2] | None | None | — (0) | 0 | ·YY· |  |
| series:KXCZEFNLSPREAD YES-price 30%-70% buy NO | 7 | +35.0 | [+30.3, +39.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXECULPSPREAD YES-price 30%-70% buy NO | 11 | +32.0 | [+29.6, +34.4] | 31.6 | 32.33 | — (0) | 0 | ·YY· |  |
| series:KXHIGHTSATX YES-price 70%-90% buy YES | 5 | +25.8 | [+23.9, +27.7] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 70%-90% buy YES | 6 | +25.7 | [+23.8, +27.5] | 25.67 | None | — (0) | 0 | ·YY· |  |
| series:KXMLBGAME YES-price 10%-30% buy NO | 6 | +24.8 | [+22.9, +26.8] | 24.83 | None | — (0) | 0 | ·YY· |  |
| series:KXTWEEDEDIVBTTS YES-price 70%-90% buy YES | 5 | +25.2 | [+22.6, +27.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXHIGHTPHX YES-price 70%-90% buy YES | 5 | +25.6 | [+22.2, +29.0] | None | 25.6 | — (0) | 0 | ·YY· |  |
| series:KXSERIEAGAME YES-price 70%-90% buy YES | 11 | +23.0 | [+21.4, +24.6] | None | 23.78 | -27.1 (8) | 0 | ·YY· |  |
| series:KXBUNDESLIGAFTTS YES-price 30%-70% buy YES | 6 | +39.2 | [+21.4, +57.1] | 39.25 | None | +21.2 (6) | 1.1e-05 | ·YY· |  |
| series:KXCHNSLGAME YES-price 70%-90% buy YES | 5 | +23.8 | [+21.2, +26.4] | None | None | — (0) | 0 | ·YY· |  |
| series:KXK2LEAGUEGAME YES-price 70%-90% buy YES | 6 | +23.5 | [+20.1, +26.9] | None | None | — (0) | 0 | ·YY· |  |
| series:KXAUTBUNDESGAME YES-price 70%-90% buy YES | 7 | +22.6 | [+19.5, +25.6] | None | None | — (0) | 0 | ·YY· |  |
| series:KXMIDTERMMOV YES-price 30%-70% buy NO | 12 | +33.5 | [+19.3, +47.8] | None | 33.51 | — (0) | 2.6e-06 | ·YY· |  |
| series:KXWNBA2QTOTAL YES-price 70%-90% buy YES | 6 | +22.5 | [+19.2, +25.8] | 22.5 | None | — (0) | 0 | ·YY· |  |
| series:KXSUPERLIGGAME YES-price 70%-90% buy YES | 9 | +20.8 | [+18.2, +23.4] | 20.2 | None | +6.6 (7) | 0 | ·YY· |  |
| series:KXSVNPLTOTAL YES-price 10%-30% buy NO | 7 | +21.7 | [+17.8, +25.6] | None | 22.67 | — (0) | 0 | ·YY· |  |
| series:KXWNBA1HWINNER YES-price 70%-90% buy YES | 9 | +20.2 | [+17.8, +22.7] | 20.22 | None | — (0) | 0 | ·YY· |  |
| series:KXHNLTOTAL YES-price 70%-90% buy YES | 7 | +19.6 | [+17.5, +21.7] | None | None | +21.4 (8) | 0 | ·YY· |  |
| series:KXSAUDIPLGAME YES-price 70%-90% buy YES | 9 | +20.7 | [+17.4, +23.9] | 20.4 | None | +7.7 (9) | 0 | ·YY· |  |
| series:KXLOWTSEA YES-price 70%-90% buy YES | 5 | +21.6 | [+16.4, +26.8] | None | None | — (0) | 0 | ·YY· |  |
| series:KXCOUPEDEFRANCETOTAL YES-price 70%-90% buy YES | 7 | +19.7 | [+16.4, +23.0] | None | 19.71 | +5.7 (20) | 0 | ·YYY |  |
| series:KXNCAAMBRACE YES-price 70%-90% buy YES | 5 | +23.0 | [+16.3, +29.7] | None | 23.0 | +6.0 (6) | 6.3e-12 | ·YY· |  |
