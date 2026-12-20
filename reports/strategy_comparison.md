# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1025 (1025) | 1009 (1008) | 1009 (1008) | 45 |
| Oportunidades | 158793 | 150840 | 148585 | 0 |
| Net-positive | 2 | 0 | 53 | 0 |
| Ejecutables | 2 | 0 | 49 | 0 |
| Descartadas | 158791 | 15651861 | 1321699017 | 2412 |
| Duración media (min) | 0 | n/d | 15.64 | n/d |
| Capital por paquete (media) | 1.014 | 1.912 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05478 | 0.04219 | 0.021 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 154.9 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=158721, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9076766, LOW_VOLUME=4927671, PRELIM_GROSS_TOO_LOW=850601, OVER_CANDIDATE_CAP=489844, NO_POSITIVE_MARGINAL_EDGE=151134
- strike_inconsistency: NO_QUOTE=958246131, LOW_VOLUME=312653292, PRELIM_GROSS_TOO_LOW=33510888, LEG_NOT_TRADABLE=16344035, OVER_CANDIDATE_CAP=450206
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
