# Commande d’un moteur à courant continu par retour d’état

**Mostapha Amine Tounsadi** · Projet académique · automatique

## Objectif

Appliquer la représentation d’état à la régulation d’un moteur à courant continu.

## Démarche et contribution

Le projet porte sur la modélisation couplée des dynamiques électrique et mécanique et la synthèse d’une commande par retour d’état. Le courant d’induit et la vitesse forment un choix naturel de variables d’état. La commandabilité du modèle conditionne le choix des pôles par retour d’état.

## Résultats et validation

Les éléments disponibles décrivent le sujet. Les paramètres du moteur, les gains et les courbes de réponse permettraient de documenter le comportement obtenu, notamment le dépassement et le temps d’établissement.

## Modèle et synthèse

Pour une machine à courant continu à excitation constante, le modèle associe l’équation électrique $L\dot i = u - Ri - K_e\omega$ et l’équation mécanique $J\dot\omega = K_t i - b\omega - T_L$. Le vecteur d’état peut être formé du courant $i$ et de la vitesse $\omega$. Le couple de charge $T_L$ représente une perturbation externe.

Avec une loi de type $u=-Kx+Nr$, le gain $K$ règle la dynamique du système linéaire et le coefficient $N$ peut être choisi pour le suivi nominal d’une consigne constante. Vérifier la commandabilité permet de déterminer si le placement de pôles souhaité est possible pour le modèle choisi. Si le courant est indisponible, il faut justifier le mode d’estimation retenu avant une application matérielle.

## Dossier de validation à compléter

Une comparaison reproductible renseignerait les paramètres du moteur, les pôles ouverts et fermés, la tension maximale et le couple perturbateur. Les tracés de vitesse, de courant et de tension permettraient de lire le temps d’établissement et l’effet des saturations. Les équations de ce rapport explicitent la méthode. Les valeurs de gains et les performances obtenues restent à renseigner à partir du dossier académique.
