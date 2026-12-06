# Antenne dipôle demi-onde à 665 MHz

**Mostapha Amine Tounsadi** · FST Settat · CST Microwave Studio

## Objectif

Étudier l’adaptation et le rayonnement d’un dipôle filaire demi-onde au voisinage de 665 MHz.

## Démarche et contribution

J’ai modélisé le dipôle dans CST et examiné S11, le rapport d’ondes stationnaires, le gain, la directivité et la polarisation. L’interprétation du diagramme distingue le plan azimutal autour de l’axe du dipôle et les directions proches de cet axe.

## Résultats et validation

La simulation montre un comportement omnidirectionnel dans le plan azimutal et une bonne adaptation. Une caractérisation sur antenne construite permettrait de quantifier l’effet de l’alimentation et du support.

## Géométrie et indicateurs

À 665 MHz, la longueur d’onde dans le vide est d’environ 45,1 cm. Une demi-onde vaut donc environ 22,5 cm comme ordre de grandeur initial. La longueur électrique obtenue dépend du diamètre des brins, de l’alimentation et des effets d’extrémité du modèle.

| Indicateur | Lecture |
| --- | --- |
| S11 et ROS | Évaluent l’adaptation à l’impédance de référence du port. |
| Directivité | Indique la concentration angulaire du rayonnement. |
| Gain | Relie la forme du rayonnement au rendement pris en compte par le modèle. |
| Polarisation | Se lit à partir de l’orientation dominante du champ électrique. |

Le diagramme attendu est maximal dans le plan transversal et présente des minima dans l’axe des brins. Une coupe azimutale et une coupe d’élévation sont nécessaires pour montrer ces deux caractéristiques. Une représentation 3D donne leur orientation relative. Sur un prototype, le câble d’alimentation et le support peuvent modifier la mesure. Une comparaison expérimentale devrait préciser le montage et la référence utilisée au port.
