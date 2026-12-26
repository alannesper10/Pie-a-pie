# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1054 (1054) | 1038 (1037) | 1038 (1037) | 45 |
| Oportunidades | 161373 | 155157 | 152877 | 0 |
| Net-positive | 2 | 0 | 54 | 0 |
| Ejecutables | 2 | 0 | 50 | 0 |
| Descartadas | 161371 | 16134425 | 1403479624 | 2412 |
| Duración media (min) | 0 | n/d | 15.18 | n/d |
| Capital por paquete (media) | 1.014 | 1.904 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05475 | 0.04219 | 0.02098 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 153.1 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=161301, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9269987, LOW_VOLUME=5181397, PRELIM_GROSS_TOO_LOW=871774, OVER_CANDIDATE_CAP=495110, NO_POSITIVE_MARGINAL_EDGE=155464
- strike_inconsistency: NO_QUOTE=996139862, LOW_VOLUME=355383453, PRELIM_GROSS_TOO_LOW=34304873, LEG_NOT_TRADABLE=16676182, OVER_CANDIDATE_CAP=459301
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
