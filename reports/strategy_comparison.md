# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1077 (1077) | 1061 (1060) | 1061 (1060) | 45 |
| Oportunidades | 163743 | 158598 | 156260 | 0 |
| Net-positive | 2 | 0 | 54 | 0 |
| Ejecutables | 2 | 0 | 50 | 0 |
| Descartadas | 163741 | 16535117 | 1454425720 | 2412 |
| Duración media (min) | 0 | n/d | 15.18 | n/d |
| Capital por paquete (media) | 1.014 | 1.897 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05473 | 0.04217 | 0.02096 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 152 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=163671, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9432397, LOW_VOLUME=5387791, PRELIM_GROSS_TOO_LOW=890808, OVER_CANDIDATE_CAP=500004, NO_POSITIVE_MARGINAL_EDGE=158912
- strike_inconsistency: NO_QUOTE=1025022469, LOW_VOLUME=376555525, PRELIM_GROSS_TOO_LOW=34949504, LEG_NOT_TRADABLE=16896489, OVER_CANDIDATE_CAP=467126
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
