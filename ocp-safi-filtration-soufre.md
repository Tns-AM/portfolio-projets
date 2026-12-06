# Automatisation de la préparation du mélange pour la filtration du soufre

**Mostapha Amine Tounsadi** · OCP Maroc Phosphore, Safi · PFE master · février à juin 2025

## Objectif

Rendre reproductible la préparation du mélange avant son transfert vers les filtres. Le projet intègre une cuve chauffée à la vapeur et équipée d’un agitateur pour mélanger le soufre liquide et les additifs solides.

## Démarche et contribution

J’ai conçu l’architecture fonctionnelle, traduit les phases de préparation et de distribution en GRAFCET, puis programmé les séquences en LAD dans TIA Portal. La conception associe un automate Siemens S7-1500 à une IHM TP1200 Comfort. Les mesures de niveau et de pression, les temporisations et les confirmations opérateur déterminent quand la séquence peut progresser et quand une alarme doit être affichée.

## Résultats et validation

La logique Ladder a été validée en simulation. Le bénéfice attendu est une préparation plus régulière et une réduction des manipulations manuelles. Une évaluation industrielle comparerait le temps de préparation et la variabilité entre cycles sur un ensemble de lots comparables.

## Architecture et enchaînement des opérations

| Fonction | Mise en œuvre étudiée |
| --- | --- |
| Préparation | Cuve chauffée à la vapeur, agitation et gestion du niveau. Le mélange associe le soufre liquide à des additifs solides. |
| Distribution | Sélection de la voie vers le filtre demandé et coordination de la position des vannes avec l’état de la séquence. |
| Commande | GRAFCET pour décrire les étapes puis réseaux LAD dans TIA Portal. Temporisations TON et mise à l’échelle des voies analogiques. |
| Supervision | IHM Siemens TP1200 Comfort pour lire les états, les niveaux, les alarmes et les confirmations opérateur. |
| Instrumentation | Comparaison de solutions radar de niveau et examen des remontées de pression et des fins de course. |

Le découpage préparation, agitation et distribution permet de relier chaque transition à une condition observable. L’intérêt des retours de position est de distinguer une commande envoyée d’une position réellement atteinte. Les conditions de niveau et de pression appartiennent à la logique de conduite du procédé. La réception industrielle doit vérifier la cohérence entre ces conditions, l’instrumentation réelle et les dispositifs de sécurité du site.

## Bilan du PFE

La simulation Ladder a permis de vérifier le déroulement logique. L’étude estimait un potentiel de réduction du temps de préparation des filtres de 50 à 70 % et un retour sur investissement d’environ 20 mois. Ces valeurs sont des estimations de projet. Pour les confirmer, il faudrait horodater les débuts et fins de préparation sur plusieurs lots, documenter les arrêts et calculer les gains sur une base comparable. Les cas de réception pertinents comprennent la perte d’un signal analogique, une vanne sans retour d’état et l’interruption d’un cycle.
