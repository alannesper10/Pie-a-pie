# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1035 (1035) | 1019 (1018) | 1019 (1018) | 45 |
| Oportunidades | 159751 | 152335 | 150052 | 0 |
| Net-positive | 2 | 0 | 54 | 0 |
| Ejecutables | 2 | 0 | 50 | 0 |
| Descartadas | 159749 | 15818454 | 1359424051 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.909 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05476 | 0.04219 | 0.02099 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 154.3 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=159679, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9142924, LOW_VOLUME=5015069, PRELIM_GROSS_TOO_LOW=857980, OVER_CANDIDATE_CAP=491963, NO_POSITIVE_MARGINAL_EDGE=152634
- strike_inconsistency: NO_QUOTE=974991517, LOW_VOLUME=333192886, PRELIM_GROSS_TOO_LOW=33819236, LEG_NOT_TRADABLE=16464988, OVER_CANDIDATE_CAP=453840
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
