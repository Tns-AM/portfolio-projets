# Étude et maintenance d’un variateur moyenne tension PowerFlex 7000

**Mostapha Amine Tounsadi** · OCP IDK/GE, Khouribga · PFE licence · avril à juin 2023

## Objectif

Comprendre la commande des moteurs asynchrones employés dans des stations de pompage et structurer les informations nécessaires au diagnostic du variateur.

## Démarche et contribution

J’ai étudié les composants du variateur en distinguant conversion de puissance, commande, refroidissement et auxiliaires. J’ai recensé les pièces de rechange critiques, contribué à la définition de procédures de maintenance en cas de panne et étudié l’architecture de communication entre les stations. Le travail incluait une revue de l’environnement électrique haute et moyenne tension.

## Résultats et validation

L’étude a produit un inventaire de pièces critiques et des procédures de maintenance. Elle relie le diagnostic local du variateur au contexte du pompage et permet de distinguer une défaillance interne d’un problème lié aux auxiliaires ou à la communication.

## Sous-ensembles étudiés

| Sous-ensemble | Question de maintenance |
| --- | --- |
| Conversion de puissance | Quels composants sont propres au variateur et ont un délai de remplacement significatif ? |
| Commande et surveillance | Quels états, défauts et signaux permettent de délimiter la panne ? |
| Refroidissement | Une alarme auxiliaire explique-t-elle l’arrêt de la chaîne de puissance ? |
| Communications | Le défaut est-il local au variateur ou lié à un échange entre stations ? |

L’analyse du PowerFlex 7000 a couvert la topologie à source de courant, les composants de puissance SGCT et le refroidissement. Le point de départ du diagnostic est la chronologie de l’événement, avec le premier défaut enregistré et les états des auxiliaires. Comparer les états de demande de marche, de disponibilité du variateur et de communication aide à localiser le sous-ensemble à examiner par l’équipe habilitée.

## Exploitation des livrables

La criticité d’une pièce dépend de son impact sur la disponibilité, de son délai d’approvisionnement et des possibilités de substitution. Une nomenclature exploitable associe à chaque référence sa fonction et le motif de son classement. La revue d’un cas de panne consisterait à comparer le défaut affiché, la cause finalement établie et le temps nécessaire pour rétablir le service. Le stage documente l’étude technique et les procédures préparées. L’historique d’incidents nécessaire pour quantifier un gain de disponibilité est à compléter.
