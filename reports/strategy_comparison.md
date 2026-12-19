# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1023 (1023) | 1007 (1006) | 1007 (1006) | 45 |
| Oportunidades | 158568 | 150541 | 148291 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 158566 | 15615760 | 1309754999 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.913 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05478 | 0.0422 | 0.021 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 155 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=158496, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9061906, LOW_VOLUME=4909176, PRELIM_GROSS_TOO_LOW=849011, OVER_CANDIDATE_CAP=489380, NO_POSITIVE_MARGINAL_EDGE=150834
- strike_inconsistency: NO_QUOTE=955355556, LOW_VOLUME=303685799, PRELIM_GROSS_TOO_LOW=33450130, LEG_NOT_TRADABLE=16320885, OVER_CANDIDATE_CAP=449586
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
