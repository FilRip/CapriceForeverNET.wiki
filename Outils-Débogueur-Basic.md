Débogueur BASIC (*Outils > Débogueur BASIC*) : le BASIC Locomotive vu depuis la mémoire du CPC (BASIC 1.0 du 464 ou
1.1 des 664, 6128 et Plus, reconnu par la ROM 0). En haut : la ligne en cours d'exécution (aucune en mode direct),
la place restante (entre les tableaux et les chaînes, comme FRE(0)), la taille du programme, des variables et des
tableaux, HIMEM. *Rafraîchir* relit la mémoire ; *Rafraîchir en permanence* la relit 5 fois par seconde.
- Onglet *Variables* : nom (`%` entier, `$` chaîne, rien pour un réel), type, adresse et valeur ; une valeur
  entière de 32 à 255 est suivie de son caractère (`65  ('A')`) ; les `DEF FN` avec la ligne où elles sont définies.
- Onglet *Tableaux* : chaque tableau (`DIM` et taille) avec la valeur de chaque élément (2000 au plus par tableau).
- Onglet *Code BASIC* (l'onglet BASIC du Code explorer de l'original) : le programme en mémoire (de &0170) en texte,
  la ligne en cours marquée ►, *Suivre la ligne en cours* (le code défile jusqu'à elle quand elle est hors de
  vue), la langue des caractères (français : é è à ç ù à la
  place de { } @ \ |, espagnol : Ñ ñ), et *Charger* : met un fichier de la disquette A en mémoire comme LOAD
  (un programme protégé est déchiffré), sans le lancer.
Pointeurs lus (BASIC 1.1 / 1.0) : programme &AE64 / &AE81, variables &AE68 / &AE85, tableaux &AE6A / &AE87, place
libre &AE6C-&B071 / &AE89-&B08D, HIMEM &AE5E / &AE7B, ligne en cours &AE1D / &AE36.
