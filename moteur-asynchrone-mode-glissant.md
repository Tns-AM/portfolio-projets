# Commande d’un moteur asynchrone par mode glissant

**Mostapha Amine Tounsadi** · FST Settat · MATLAB/Simulink

## Objectif

Évaluer une stratégie robuste de commande de vitesse sous perturbations et variations des paramètres du moteur.

## Démarche et contribution

J’ai modélisé le moteur dans le repère d-q, défini une surface de glissement et conçu une loi visant la convergence vers cette surface. J’ai comparé les réponses simulées à celles d’une commande classique dans le cadre du projet.

## Résultats et validation

Dans les scénarios simulés, la méthode a donné un bon rejet des perturbations et un temps de réponse inférieur à celui de la référence étudiée. Le passage à un banc demanderait d’évaluer les oscillations de commande et les contraintes de commutation.

## Surface de glissement et réponse

Le modèle d-q sert à représenter les dynamiques du moteur. La surface de glissement regroupe les erreurs que la commande cherche à ramener vers zéro. La conception examine d’abord la convergence vers cette surface, puis l’évolution des erreurs lorsque la trajectoire reste dans son voisinage.

| Grandeur comparée | Critère de lecture |
| --- | --- |
| Vitesse | Temps de réponse, dépassement et erreur de suivi. |
| Couple résistant | Rejet d’un échelon de charge à l’instant choisi. |
| Courant ou effort de commande | Amplitude de pointe et oscillations associées à la commutation. |

La rapidité de convergence dépend du réglage. Un gain de commutation élevé peut améliorer le rejet d’une perturbation modélisée et accentuer les oscillations près de la surface. Une couche limite est une variante possible à évaluer en simulation pour examiner ce compromis. Le résultat qualitatif du projet s’applique à la référence classique et aux conditions simulées. Les courbes et paramètres d’origine permettraient de chiffrer le gain de temps de réponse sans extrapolation.
