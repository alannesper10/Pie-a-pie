# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1066 (1066) | 1050 (1049) | 1050 (1049) | 45 |
| Oportunidades | 162664 | 156952 | 154641 | 0 |
| Net-positive | 2 | 0 | 54 | 0 |
| Ejecutables | 2 | 0 | 50 | 0 |
| Descartadas | 162662 | 16339229 | 1438783776 | 2412 |
| Duración media (min) | 0 | n/d | 15.18 | n/d |
| Capital por paquete (media) | 1.014 | 1.901 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05474 | 0.04217 | 0.02097 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 152.6 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=162592, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9352702, LOW_VOLUME=5286521, PRELIM_GROSS_TOO_LOW=881965, OVER_CANDIDATE_CAP=497467, NO_POSITIVE_MARGINAL_EDGE=157262
- strike_inconsistency: NO_QUOTE=1012848682, LOW_VOLUME=373493519, PRELIM_GROSS_TOO_LOW=34644261, LEG_NOT_TRADABLE=16808186, OVER_CANDIDATE_CAP=463599
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
