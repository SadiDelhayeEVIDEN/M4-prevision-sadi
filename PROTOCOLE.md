# Protocole d'évaluation

Binôme : Alexandre — Fixé le : 15/12/2026
## Découpage dans le temps

- Entraînement et réglage :  01/07/2022 - 30/06/2024, soit 731 jours. On ne garde pas l'année 01/07/2021 - 30/06/2022 : c'est la reprise après le covid, 49 arrivées par jour au centre contre 70 à 73 ensuite.
- Validation croisée dans le temps (plis, dates) : sur l'année 01/07/2024 - 30/06/2025, découpée en 4 plis de 3 mois. Chaque pli s'entraîne sur tous les jours qui le précèdent depuis le 01/07/2022, jamais sur ceux qui le suivent.
- Évaluation finale : juillet 2025 - juin 2026, utilisée une seule fois.

| Pli | Entraînement | Validation | Salon ou congrès dans le pli |
|---|---|---|---|
| 1 | 01/07/2022 - 30/06/2024 | 01/07/2024 - 30/09/2024 | aucun |
| 2 | 01/07/2022 - 30/09/2024 | 01/10/2024 - 31/12/2024 | salon du 20 au 23/10/2024 |
| 3 | 01/07/2022 - 31/12/2024 | 01/01/2025 - 31/03/2025 | congrès du 09 au 12/03/2025 |
| 4 | 01/07/2022 - 31/03/2025 | 01/04/2025 - 30/06/2025 | aucun |

Les 4 plis couvrent une année complète de juillet à juin, comme l'année d'évaluation finale. Une prévision à 14 jours reste entièrement dans son pli : le dernier point de départ d'un pli est 14 jours avant sa fin.

## Prévision demandée

- Horizon : 14 jours (de J+1 à J+14).
- Points de départ des prévisions : un par jour.
  - Validation : un point de départ par jour dans chaque pli, de la veille du début du pli à 14 jours avant sa fin, soit 313 prévisions de 14 jours (79 + 79 + 77 + 78).
  - Évaluation finale : du 30/06/2025 au 16/06/2026.
  On ne réentraîne pas le modèle entre deux prévisions : on lui donne seulement les nouvelles arrivées connues.
- Informations disponibles à chaque point de départ :
  - les arrivées des deux hôtels jusqu'au jour du point de départ inclus ;
  - le calendrier (fériés, vacances, salons, congrès) jusqu'à J+14, car il est connu à l'avance ;
  - rien d'autre : aucune arrivée postérieure au point de départ.

## Références naïves

Calculées sur les 4 plis de validation (07/2024 → 06/2025), 313 points de départ, horizons 1 à 14.

| Référence | Définition | MAE Centre | MAE Océan |
|---|---|---|---|
| Semaine précédente | Même jour de la semaine, la semaine d'avant (J+1 à J+7) ou 2 semaines avant (J+8 à J+14), pour n'utiliser que des jours déjà connus | 31,4 | 18,6 |
| Même jour l'an dernier | Même jour de la semaine, 364 jours avant. Proche de la méthode actuelle du directeur | 30,1 | 19,1 |

## Métriques

| Métrique | Définition | Pourquoi |
|---|---|---|
| MAE (principale) | Erreur moyenne, en arrivées par jour | Simple à comprendre pour le directeur : « on se trompe de X arrivées par jour » |
| MAE relative | MAE du modèle / MAE de « même jour l'an dernier » | Dit si on fait mieux que la méthode actuelle ; permet de comparer les deux hôtels |
| RMSE | Erreur qui pénalise fortement les gros écarts | Les gros ratés (jours de salon) causent les files d'attente |
| Biais | Erreur moyenne avec son signe (prévu − réel) | Savoir si on manque de personnel (biais négatif) ou si on en a trop (biais positif) |

Pas de MAPE (erreur en %) : avec des jours à 4-6 arrivées, une petite erreur donne un pourcentage énorme.

Chaque métrique est calculée par hôtel, par horizon (1 à 14 jours), par saison, et pour les jours de salon ou de congrès contre les autres jours.


