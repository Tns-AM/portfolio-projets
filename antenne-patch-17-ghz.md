# Antenne patch micro-ruban à 1,7 GHz

**Mostapha Amine Tounsadi** · FST Settat · CST Microwave Studio

## Objectif

Concevoir une antenne micro-ruban accordée autour de 1,7 GHz et examiner son diagramme de rayonnement.

## Démarche et contribution

J’ai construit le modèle 3D sur FR-4 avec un plan de masse, un patch et une alimentation micro-ruban excitée par un port de guide. J’ai utilisé le solveur temporel et des moniteurs de champ. L’ajustement des dimensions du patch a permis de rapprocher la résonance de la fréquence cible avant l’analyse du lobe principal.

## Résultats et validation

La simulation donne un minimum de S11 proche de −15 dB à la résonance. Un contrôle expérimental pourrait confronter cette valeur aux effets du connecteur, des tolérances de gravure et de la permittivité réelle du substrat.

## Choix de modélisation

Le patch rayonne principalement à partir des champs de bord. La longueur détermine une grande partie de l’accord autour de la résonance et la largeur influe sur l’impédance et le rayonnement. Le substrat FR-4 sépare l’élément rayonnant du plan de masse. La ligne d’alimentation et son raccordement doivent être inclus dans le modèle pour interpréter correctement la réflexion observée au port.

| Observation dans CST | Interprétation |
| --- | --- |
| Minimum de S11 | Localise la fréquence où l’adaptation au port est la meilleure. |
| Champ proche | Montre les zones de champ autour du patch et de l’alimentation. |
| Diagramme en champ lointain | Permet de lire l’orientation du lobe principal et d’examiner les plans de coupe. |

À −15 dB, environ 3,2 % de la puissance incidente est réfléchie au port dans le modèle. Ce calcul caractérise l’adaptation. Le rendement de rayonnement dépend aussi des pertes diélectriques et métalliques. Pour reproduire le résultat, il serait utile de joindre les dimensions finales, la courbe S11 et les coupes du diagramme à 1,7 GHz. Une mesure VNA et une mesure de rayonnement apporteraient une validation expérimentale.
