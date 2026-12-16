# Variables de `ftse100_variables.csv`

Chaque ligne correspond à une séance du FTSE 100. Les variables d'une ligne sont connues à la clôture de cette date : pour prévoir le rendement du FTSE du jour *t*, on utilise la ligne *t-1*.

| Variable | Ce que ça représente | Source |
|------------------|--------------------------------------------|------------------|
| `Date` | Date de la séance du FTSE 100 | Données FTSE 100, Yahoo Finance |
| `r_gbpusd` | Log-rendement du taux de change GBP/USD (dollars pour une livre) d'une séance à l'autre. Positif : la livre monte ; négatif : la livre baisse | FRED, série `DEXUSUK` |
| `z_gpr` | Écart standardisé du logarithme de l'indice AI-GPR (risque géopolitique) : écart à la moyenne des 250 dernières séances, divisé par l'écart-type sur la même fenêtre. Positif : risque plus élevé que d'habitude | AI-GPR, Matteo Iacoviello (<https://www.matteoiacoviello.com/ai_gpr.html>) |
| `d_vix` | Variation logarithmique du VIX (indice de la peur, volatilité anticipée du S&P 500) d'une séance à l'autre. Positif : la peur augmente | Données VIX, Yahoo Finance |
| `var20_us` | Variation sur 20 séances du taux américain à 10 ans, en points de pourcentage. Positif : les taux montent | FRED, série `DGS10` |
| `var20_uk` | Variation sur 20 séances du SONIA (taux britannique au jour le jour), en points de pourcentage. Positif : les taux montent | FRED, série `IUDSOIA` |
| `ecart_z` | Écart standardisé S&P 500 − FTSE 100 : rendement standardisé du S&P 500 moins rendement standardisé du FTSE 100 (fenêtre de 250 séances). Positif : le S&P 500 a fait mieux que le FTSE ce jour-là | Données S&P 500 et FTSE 100, Yahoo Finance |
| `ecart_mm5` | log(cours du FTSE / moyenne mobile simple à 5 séances). Positif : le cours est au-dessus de sa moyenne de la semaine | Calculé à partir du FTSE 100 (Yahoo Finance) |
| `ecart_mm20` | log(cours du FTSE / moyenne mobile simple à 20 séances). Positif : le cours est au-dessus de sa moyenne du mois | Calculé à partir du FTSE 100 (Yahoo Finance) |
| `ecart_mmp5` | Même écart avec la moyenne mobile pondérée à 5 séances (poids 5, 4, 3, 2, 1 : le jour le plus récent compte le plus) | Calculé à partir du FTSE 100 (Yahoo Finance) |
| `ecart_mmp20` | Même écart avec la moyenne mobile pondérée à 20 séances (poids 20, 19, …, 1) | Calculé à partir du FTSE 100 (Yahoo Finance) |
| `rsi_14` | RSI à 14 séances (lissage de Wilder), de 0 à 100. Proche de 100 : le marché a surtout monté (« suracheté ») ; proche de 0 : il a surtout baissé (« survendu ») | Calculé à partir du FTSE 100 (Yahoo Finance) |

Les valeurs manquantes (`NA`) sont celles du début, avant que les fenêtres de calcul soient complètes. La première ligne sans valeur manquante est celle du 2010-12-29.
