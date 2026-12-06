# Fréquencemètre numérique à microcontrôleur

**Mostapha Amine Tounsadi** · FST Béni Mellal · projet de licence

## Objectif

Mesurer la fréquence d’un signal électrique et afficher la mesure en temps réel.

## Démarche et contribution

J’ai utilisé un temporisateur interne pour définir une fenêtre de mesure et compté les périodes détectées pendant cette fenêtre. L’estimation suit f = N/T, avec N le nombre de périodes et T la durée de la fenêtre. Augmenter T améliore la résolution de comptage et augmente le délai de rafraîchissement.

## Résultats et validation

Le projet a abouti à un fréquencemètre fonctionnel. La plage utile et l’exactitude pourraient être caractérisées par comparaison à un générateur de référence sur plusieurs fréquences d’entrée.

## Principe de mesure et budget d’erreur

Le chronogramme de mesure comporte l’ouverture d’une fenêtre, le comptage des fronts, la lecture du résultat puis la remise à zéro avant l’acquisition suivante. Un comptage de 250 fronts en 0,5 s correspond, par exemple, à 500 Hz. Avec cette fenêtre, un front de différence représente 2 Hz. Cet exemple illustre la résolution du principe de mesure.

| Source d’erreur | Effet possible |
| --- | --- |
| Quantification du nombre de fronts | Écart relatif plus important quand peu de fronts sont comptés. |
| Erreur de la base de temps | Biais proportionnel à la durée de fenêtre réelle. |
| Signal bruité au seuil | Comptages supplémentaires si des franchissements parasites sont détectés. |
| Capacité maximale de comptage | Risque de dépassement aux fréquences élevées. |

Les essais de caractérisation peuvent comparer une fréquence basse, une fréquence intermédiaire puis une fréquence proche de la limite de comptage, avec répétition des mesures après stabilisation de l’affichage. La comparaison des valeurs moyennes et de leur dispersion permettrait de distinguer la résolution, la répétabilité et l’exactitude. Le modèle du microcontrôleur et la plage mesurée restent à documenter avec les fichiers d’origine.
