# Veille : architectures de prévision de séries temporelles

Binôme : Alexandre — Date de la veille : 15/12/2026

## Nos séries en quelques lignes

Tendance, saisonnalités, bruit, ruptures, variables externes disponibles : ce qui compte pour choisir une architecture.

## Architectures recensées

| Architecture | Famille | Source (lien, date) | Principe | Données nécessaires | Variables externes ? | Coût d'entraînement sur processeur | Bibliothèque |
|---|---|---|---|---|---|---|---|
| ARIMA | Statistique | https://tensoria.fr/blog/arima-vs-prophet-vs-deep-learning-prevision | Décompose en tendance + saison hebdo + saison annuelle, prévoit chaque composante | 2+ ans pour la saison annuelle | oui | Très faible | statsforecast |
| Prophet | Stat aditif | https://tensoria.fr/blog/arima-vs-prophet-vs-deep-learning-prevision | Régression additive : tendance par morceaux + saisons de Fourier + effets « jours spéciaux » | 1-2 ans minimum | Oui | Très faible | prophet |
| Light GBM | arbre boosté | https://tensoria.fr/blog/arima-vs-prophet-vs-deep-learning-prevision | Régression tabulaire sur retards (J-7, J-14, J-364…), moyennes glissantes et variables de date | Moyen : quelques centaines de lignes | Oui | Faible | mlforecast + lightgbm |
| n-hits | réseau de neurone | https://tensoria.fr/blog/arima-vs-prophet-vs-deep-learning-prevision | Blocs MLP qui décomposent la série en bases (tendance, saisonnalité), échantillonnage multi-échelle| Moyen à élevé | Oui | Modéré | neuralforecast |
| tft | réseau de neurone mémoire long terme et court terme | https://tensoria.fr/blog/arima-vs-prophet-vs-deep-learning-prevision | LSTM + attention + sélection de variables, sépare les entrées statiques, passées et connues dans le futur | Élevé | Oui | Élevé | neuralforecast, pytorch-forecasting |

## Architectures retenues

| Membre du binôme | Architecture | Pourquoi, au regard de nos séries et de nos contraintes |
|---|---|---|
| Sadi | n-hits | entrainement modéré, gestion des variables externes, quantité de donnée correspond à notre base |
| Alexandre | LightGBM | |


