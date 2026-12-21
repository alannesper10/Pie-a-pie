# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1033 (1033) | 1017 (1016) | 1017 (1016) | 45 |
| Oportunidades | 159611 | 152036 | 149753 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 159609 | 15786584 | 1355734094 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.91 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05477 | 0.0422 | 0.02099 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 154.5 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=159539, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9130641, LOW_VOLUME=4997922, PRELIM_GROSS_TOO_LOW=856602, OVER_CANDIDATE_CAP=491544, NO_POSITIVE_MARGINAL_EDGE=152334
- strike_inconsistency: NO_QUOTE=972304512, LOW_VOLUME=332266810, PRELIM_GROSS_TOO_LOW=33768526, LEG_NOT_TRADABLE=16441019, OVER_CANDIDATE_CAP=453082
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
