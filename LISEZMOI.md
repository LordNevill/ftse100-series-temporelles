# Projet FTSE 100 — fichier R Markdown

## Contenu

```
projet_R/
├── FTSE100_projet.Rmd    le projet complet
├── LISEZMOI.md
└── base_donnees/
    ├── 01_sources_journalieres_alignees.csv   ← lu par le Rmd
    ├── 02_macro_oecd_trimestrielle.csv
    ├── 03_jeu_de_modelisation_35_predicteurs.csv
    ├── 04_dictionnaire_variables.csv
    ├── FTSE100_base_complete.xlsx
    └── brut_*.csv
```

## Lancer

Ouvrir `FTSE100_projet.Rmd` dans RStudio et cliquer sur **Knit**, ou en ligne de
commande :

```r
rmarkdown::render("FTSE100_projet.Rmd")
```

Le chemin des données est relatif au dossier du `.Rmd`, donc gardez
`base_donnees/` à côté du fichier.

## Paramètres

Modifiables dans l'en-tête YAML, ou à l'appel :

```r
rmarkdown::render("FTSE100_projet.Rmd",
                  params = list(train_end = "2023-12-31",
                                test_start = "2024-01-01",
                                run_deep_learning = TRUE))
```

| Paramètre | Défaut | Rôle |
| --- | --- | --- |
| `data_file` | `base_donnees/01_sources_journalieres_alignees.csv` | Fichier source |
| `train_end` | `2024-12-31` | Dernière date d'entraînement |
| `test_start` | `2025-01-01` | Première date de test |
| `run_deep_learning` | `FALSE` | Exécute le LSTM et le GRU |

## Packages

Le premier bloc installe automatiquement ce qui manque. Les plus lourds sont
`rugarch`, `prophet` et `xgboost`.

Les réseaux récurrents sont désactivés par défaut parce qu'ils exigent `keras3`
et TensorFlow. Pour les activer :

```r
install.packages("keras3")
keras3::install_keras()
```

puis passer `run_deep_learning: TRUE`.

## Temps d'exécution

Comptez quinze à trente minutes pour un knit complet sans deep learning. Les deux
étapes les plus longues sont la grille ARMA (49 ajustements) et la sélection des
variables exogènes de l'ARMAX (91 ajustements). Pour aller plus vite pendant la
mise au point, réduisez `expand_grid(p = 0:6, q = 0:6)` à `0:3` et le `pool` de
l'ARMAX à cinq variables.

## Reproductibilité

La graine est fixée à 42. Les résultats des réseaux récurrents restent sensibles
à l'initialisation : une seule exécution ne suffit pas à les départager.

## Structure du document

1. Données — chargement, couverture, cible, descriptives, tendance, saisonnalité
2. Variables explicatives — indicateurs techniques, décalage d'une séance
3. Stationnarité — ADF, KPSS, Zivot-Andrews, Hurst, autocorrélogrammes
4. Modèles sans covariables — ARMA, FARIMA, 24 spécifications GARCH
5. Modèles avec covariables — Granger, ARDL, ARMAX, Prophet
6. Apprentissage — Ridge (5 configurations), gradient boosting, LSTM, GRU
7. Comparaison — classement, Theil U, précision directionnelle, Diebold-Mariano
8. Volatilité — QLIKE contre EWMA et volatilité constante
9. Sélection de variables — validation interne, comparaison des blocs
10. Conclusion

## Note

Ce fichier n'a pas pu être exécuté avant livraison : R n'était pas installable
dans l'environnement où il a été rédigé. La logique reproduit celle des analyses
Python déjà validées, mais une première exécution peut révéler des ajustements à
faire, en particulier sur les signatures de `TTR`, `rugarch` et `prophet`, qui
varient d'une version à l'autre.
