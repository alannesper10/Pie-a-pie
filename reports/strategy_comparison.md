# Comparación de estrategias (paper only)

| Métrica | kalshi_current | buy_all_no | strike_inconsistency | funding_basis |
|---|---|---|---|---|
| Ciclos (ok) | 1049 (1049) | 1033 (1032) | 1033 (1032) | 45 |
| Oportunidades | 160868 | 154409 | 152129 | 0 |
| Net-positive | 2 | 0 | 54 | 0 |
| Ejecutables | 2 | 0 | 50 | 0 |
| Descartadas | 160866 | 16048316 | 1376480708 | 2412 |
| Duración media (min) | 0 | n/d | 15.18 | n/d |
| Capital por paquete (media) | 1.014 | 1.906 | 1.031 | 59.49 |
| Fees por oportunidad (media) | 0.05475 | 0.0422 | 0.02098 | 0.004261 |
| Tamaño disponible (máx) | 58 | 0.1 | 819.5 | n/d |
| Oport. por ciclo | 153.4 | 149.6 | 147.4 | n/d |
| Caja paper US$ | 81.24 | 100 | 80.46 | 100 |
| Capital bloqueado US$ | 18.76 | 0 | 19.54 | 0 |
| Fees paper US$ | 1.18 | 0 | 0.36 | 0 |
| Slippage paper US$ | 0.304 | 0 | 0.04 | n/d |
| P&L realizado US$ | 0 | 0 | 0 | 0 |

Motivos de descarte (top 5 por estrategia):
- kalshi_current: NO_POSITIVE_MARGINAL_EDGE=160796, SUSPICIOUS_EDGE_CHECK_RULES=70
- buy_all_no: NOT_MUTUALLY_EXCLUSIVE=9234835, LOW_VOLUME=5136805, PRELIM_GROSS_TOO_LOW=867933, OVER_CANDIDATE_CAP=494250, NO_POSITIVE_MARGINAL_EDGE=154714
- strike_inconsistency: NO_QUOTE=988699362, LOW_VOLUME=335997436, PRELIM_GROSS_TOO_LOW=34192732, LEG_NOT_TRADABLE=16621247, OVER_CANDIDATE_CAP=457916
- funding_basis: COSTO_IDA_Y_VUELTA_SUPERA_FUNDING_ESPERADO=2412, INFEASIBLE_MIN_SIZE_100USD_PAIRS=2
- nota kalshi_current: los descartes del prefiltro de kalshi_current no se registran (no se modificó su código); solo se cuentan los evaluados
