# Station de remplissage automatisée et supervisée

**Mostapha Amine Tounsadi** · FST Settat · TIA Portal, PLCSIM, PROFINET

## Objectif

Coordonner le mélange, le remplissage et l’étiquetage de jus dans un modèle de ligne automatisée.

## Démarche et contribution

J’ai travaillé sur la logique de commande dans TIA Portal et sur la supervision via IHM. L’architecture du projet utilise PROFINET pour les échanges entre la CPU centrale et les équipements d’automatisation. L’IHM permet de suivre l’état du cycle et d’afficher les alarmes utiles au diagnostic.

## Résultats et validation

La séquence a été simulée dans PLCSIM. La réception matérielle demanderait de vérifier les échanges avec les périphériques réels et la réaction de la ligne lorsqu’une information de fin d’étape est absente.

## Séquence et supervision

| Phase | Information attendue du système |
| --- | --- |
| Mélange | Disponibilité du poste et état d’avancement de la préparation. |
| Remplissage | Présence du contenant et fin de l’opération avant transfert. |
| Étiquetage | Disponibilité du poste aval et confirmation de fin de cycle. |
| Supervision | Étape active, commandes opérateur et cause visible en cas d’attente. |

Cette représentation fonctionnelle rend explicite le lien entre une commande et la confirmation qui autorise le passage à l’étape suivante. Dans TIA Portal, la CPU coordonne la séquence, les échanges d’E/S structurent les états terrain et l’IHM donne une lecture opérateur du cycle. PROFINET fait partie de l’architecture prévue pour l’échange d’informations avec les équipements d’automatisation.

## Cas de validation de la séquence

Le scénario nominal permet de vérifier l’ordre des phases. Un scénario de contenant absent teste l’attente avant remplissage. Un retour d’étape manquant teste l’affichage d’un état exploitable sur l’IHM, puis la reprise après résolution. Ces cas forment une grille de réception à partir de la séquence simulée. La simulation PLCSIM valide la logique dans son périmètre. Les essais de communication sur matériel et la mesure des temps de cycle relèvent de la réception physique.
