1. Organisation et Tri
[x] Tri automatique : Les cartes sont classées par état de connexion (les appareils online en haut, les offline en bas).

[x] Tri alphabétique : À l'intérieur du groupe "En ligne", les lampes sont triées de A à Z.

[x] Badges de connexion : Présence d'un indicateur visuel textuel pour confirmer si l'appareil est bien vu sur le réseau.

2. Contrôle et Ergonomie
[x] Modale de confirmation : Présence d'une fenêtre de sécurité avant de tout éteindre via le bouton "Master Off".

[x] Gestion Hybride : Le code différencie les ampoules (code switch_led) des interrupteurs (code switch_1) automatiquement.

[x] Badges de statut : Indication claire "● Allumé" (en bleu) ou "○ Éteint" (en gris) sur chaque carte.

3. Gestion de la Lumière (Le point critique)
[x] Intensité sans changement de couleur : Le slider d'intensité détecte si l'ampoule est en mode colour ou white pour ne pas réinitialiser la couleur par erreur.

[x] Mémoire d'état : Utilisation d'une variable deviceStates pour mémoriser le dernier mode utilisé par chaque lampe.

[x] Mode Blanc forcé : Un bouton dédié pour repasser instantanément en éclairage blanc propre.

4. Design et Ambiance
[x] Thème Adaptatif (Mode Nuit) : Basculement automatique sur un thème sombre après 20h.

[x] Changement manuel : Possibilité de forcer le thème jour ou nuit via le bouton 🌗 en bas de page.

[x] Feedback visuel : La carte "brille" (glow) et change de bordure quand la lampe est allumée.
