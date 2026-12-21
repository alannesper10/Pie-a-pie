# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1030 (1030) | 1014 (1013) | 1014 (1013) | 45 |
| Oportunidades | 159360 | 151586 | 149307 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 159358 | 15738510 | 1350721838 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.911 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05477 | 0.04219 | 0.02099 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 154.7 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=159288, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9111994, LOW_VOLUME=4972226, PRELIM_GROSS_TOO_LOW=854436, OVER_CANDIDATE_CAP=491002, NO_POSITIVE_MARGINAL_EDGE=151884
- strike_inconsistency: NO_QUOTE=968766449, LOW_VOLUME=330919690, PRELIM_GROSS_TOO_LOW=33679341, LEG_NOT_TRADABLE=16406129, OVER_CANDIDATE_CAP=452207
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
