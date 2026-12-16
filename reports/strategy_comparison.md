# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1007 (1007) | 991 (990) | 991 (990) | 45 |
| Oportunidades | 156560 | 148152 | 145915 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 156558 | 15314831 | 1237596822 | 2412 |
| Duración media (min) | 0 | n/d | 16.13 | n/d |
| Capital por paquete (media) | 1.014 | 1.918 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05482 | 0.04221 | 0.02101 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 155.5 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=156489, SUSPICIOUS_EDGE_CHECK_RULES=69
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=8940264, LOW_VOLUME=4754103, PRELIM_GROSS_TOO_LOW=835127, OVER_CANDIDATE_CAP=484570, NO_POSITIVE_MARGINAL_EDGE=148438
- strike_inconsistency: NO_QUOTE=934279289, LOW_VOLUME=253303244, PRELIM_GROSS_TOO_LOW=32953211, LEG_NOT_TRADABLE=16135862, OVER_CANDIDATE_CAP=443688
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
