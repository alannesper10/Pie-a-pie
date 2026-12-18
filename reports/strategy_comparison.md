# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1019 (1019) | 1003 (1002) | 1003 (1002) | 45 |
| Oportunidades | 157986 | 149944 | 147707 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 157984 | 15539541 | 1286389494 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.914 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05479 | 0.0422 | 0.021 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 155 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=157914, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9030171, LOW_VOLUME=4870887, PRELIM_GROSS_TOO_LOW=845535, OVER_CANDIDATE_CAP=488017, NO_POSITIVE_MARGINAL_EDGE=150236
- strike_inconsistency: NO_QUOTE=950928141, LOW_VOLUME=284927642, PRELIM_GROSS_TOO_LOW=33321125, LEG_NOT_TRADABLE=16274288, OVER_CANDIDATE_CAP=448161
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
