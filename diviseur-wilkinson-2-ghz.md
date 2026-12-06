# Diviseur de puissance Wilkinson à 2 GHz

**Mostapha Amine Tounsadi** · FST Settat · Keysight ADS

## Objectif

Concevoir un diviseur micro-ruban pour obtenir deux sorties équilibrées dans un système de référence à 50 Ω.

## Démarche et contribution

J’ai calculé les dimensions des lignes sur FR-4 de 1,6 mm, créé le schéma ADS et étudié les paramètres S. L’analyse a porté sur l’adaptation à l’entrée, la transmission vers les deux sorties et l’isolation entre elles. J’ai transféré la solution dans le layout ADS pour examiner la géométrie.

## Résultats et validation

La simulation indique un partage équilibré et une bonne adaptation et isolation. Des mesures au VNA sur un prototype permettraient d’évaluer l’influence des pertes du substrat et des transitions vers les connecteurs.

## Dimensionnement et lecture des paramètres S

Un Wilkinson symétrique idéal à deux voies avec des ports à 50 Ω emploie deux sections quart d’onde d’environ 70,7 Ω et une résistance de 100 Ω entre sorties. La longueur physique dépend de la permittivité effective de la ligne sur le substrat. Les valeurs idéales constituent le point de départ du calcul avant conversion en dimensions micro-ruban.

| Paramètre | Aspect vérifié autour de 2 GHz |
| --- | --- |
| S11 | Adaptation de l’entrée. |
| S21 et S31 | Niveau de transmission et équilibre entre les sorties. |
| S23 | Isolation entre les sorties. |
| S22 et S33 | Adaptation aux deux ports de sortie. |

Une séparation idéale donne environ −3 dB à chacune des sorties avant les pertes supplémentaires du circuit réel. Le schéma et le layout ADS permettent de vérifier si la géométrie respecte la symétrie et si l’adaptation et l’isolation sont obtenues dans la même zone de fréquence. Mesurer un prototype au VNA exigerait des plans de référence définis et une charge adaptée sur le port inutilisé. Les traces ADS d’origine permettraient de renseigner les valeurs numériques et la bande utile.
