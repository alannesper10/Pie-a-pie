# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1075 (1075) | 1059 (1058) | 1059 (1058) | 45 |
| Oportunidades | 163506 | 158299 | 155962 | 0 |
| Net-positive | 2 | 0 | 54 | 0 |
| Ejecutables | 2 | 0 | 50 | 0 |
| Descartadas | 163504 | 16498214 | 1451128553 | 2412 |
| Duración media (min) | 0 | n/d | 15.18 | n/d |
| Capital por paquete (media) | 1.014 | 1.898 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05473 | 0.04218 | 0.02096 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 152.1 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=163434, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9417252, LOW_VOLUME=5368924, PRELIM_GROSS_TOO_LOW=889080, OVER_CANDIDATE_CAP=499452, NO_POSITIVE_MARGINAL_EDGE=158612
- strike_inconsistency: NO_QUOTE=1022492269, LOW_VOLUME=375861566, PRELIM_GROSS_TOO_LOW=34886098, LEG_NOT_TRADABLE=16889331, OVER_CANDIDATE_CAP=466512
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
