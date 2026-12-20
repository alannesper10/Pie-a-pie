# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1029 (1029) | 1013 (1012) | 1013 (1012) | 45 |
| Oportunidades | 159284 | 151436 | 149164 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 159282 | 15722304 | 1347314178 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.911 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05477 | 0.04219 | 0.02099 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 154.8 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=159212, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9105685, LOW_VOLUME=4963589, PRELIM_GROSS_TOO_LOW=853711, OVER_CANDIDATE_CAP=490855, NO_POSITIVE_MARGINAL_EDGE=151734
- strike_inconsistency: NO_QUOTE=966624046, LOW_VOLUME=329698994, PRELIM_GROSS_TOO_LOW=33650191, LEG_NOT_TRADABLE=16391864, OVER_CANDIDATE_CAP=451766
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
