# Commande d’un moteur asynchrone par backstepping

**Mostapha Amine Tounsadi** · FST Settat · MATLAB/Simulink

## Objectif

Étudier le suivi de vitesse d’un moteur asynchrone avec une commande non linéaire en présence de variations de charge et d’incertitudes paramétriques.

## Démarche et contribution

J’ai modélisé le moteur dans le repère de Park, décomposé le système en sous-systèmes et construit progressivement la loi de commande. J’ai simulé plusieurs conditions de fonctionnement pour observer le suivi de consigne et la réponse aux perturbations.

## Résultats et validation

Les simulations ont donné une régulation satisfaisante dans les scénarios étudiés. Pour comparer des réglages, les indicateurs pertinents sont l’écart maximal après un changement de charge, le temps de retour à la consigne et l’effort de commande.

## Construction de la commande

Le modèle de Park représente les variables électriques dans un repère tournant. La décomposition du backstepping traite d’abord l’erreur de suivi externe et produit une référence virtuelle pour une dynamique interne. Les étages suivants relient cette référence aux entrées physiques. Une construction de Lyapunov par étapes sert à examiner le signe de la dérivée sous les hypothèses du modèle.

| Scénario de simulation | Grandeurs à observer |
| --- | --- |
| Changement de consigne | Vitesse, dépassement, erreur finale et courant demandé. |
| Variation du couple résistant | Chute de vitesse maximale et durée de récupération. |
| Variation de paramètres | Dégradation du suivi à réglage constant. |

Les courbes peuvent être comparées avec les mêmes états initiaux, perturbations et limites d’actionnement. Une consigne suivie rapidement peut demander un courant élevé. La comparaison entre vitesse et effort de commande est donc importante pour juger du réglage. La stabilité théorique dépend des hypothèses utilisées et la simulation documente la réponse sur les scénarios exécutés. Les gains, le pas de simulation et les figures d’origine seraient nécessaires pour reproduire quantitativement le résultat.
