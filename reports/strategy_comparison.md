# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1024 (1024) | 1008 (1007) | 1008 (1007) | 45 |
| Oportunidades | 158682 | 150690 | 148439 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 158680 | 15633886 | 1315594211 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.912 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05478 | 0.04219 | 0.021 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 155 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=158610, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9069406, LOW_VOLUME=4918415, PRELIM_GROSS_TOO_LOW=849827, OVER_CANDIDATE_CAP=489596, NO_POSITIVE_MARGINAL_EDGE=150984
- strike_inconsistency: NO_QUOTE=956505372, LOW_VOLUME=308329560, PRELIM_GROSS_TOO_LOW=33483204, LEG_NOT_TRADABLE=16332430, OVER_CANDIDATE_CAP=449894
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
