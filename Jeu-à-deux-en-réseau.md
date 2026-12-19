*Réseau > Créer une partie* : l'ordinateur attend le second joueur (port 6128 par défaut) et affiche ses adresses
sur le réseau local. *Réseau > Rejoindre une partie* : le second joueur donne l'adresse de cet ordinateur. Dès qu'il
est là, l'hôte lui envoie tout l'état de sa machine (modèle, ROMs, mémoire, puces, disquettes, cassette : le format
des sessions SNR 2), et les deux machines repartent de cet état (l'hôte aussi, par le même chemin, pour qu'elles
soient identiques). Ensuite chacun joue avec son clavier, ses manettes, le clavier comme joystick ou le joystick
tactile : à chaque image, les touches des deux joueurs vont aux deux CPC.

J'ai utilisé un système qui s'apparrente à ce que j'ai fait pour mon jeu Open Fire Department (disponible dans un autre de mes dépôts : https://www.github.com/filrip/FireDepartment)

Rien d'autre n'est envoyé : l'émulation est déterministe (comme le montrent les sessions SNR), les deux machines
font exactement la même chose, « hasard » des jeux compris (registre R, compteurs, moment des touches). Les touches
de l'image n sont envoyées 3 images à l'avance (60 ms) et appliquées des deux côtés au début de la même image : le
réseau a le temps de les porter, et le jeu attend l'autre joueur s'il est en retard (ou en pause). Toutes les
secondes, chaque côté envoie une empreinte de sa mémoire et du Z80 : si elles diffèrent, la barre d'état l'indique.

Seul l'hôte change la machine. Ce qu'il fait sur la machine (insérer ou éjecter une disquette, inverser les
disquettes, cassette, reset, *Lancer*, bouton STOP et RESET de la Multiface II, débogueur...) n'est pas fait tout de
suite : l'action part avec ses touches d'une image à venir, et les deux machines l'appliquent au début de cette même
image (les actions sont celles que les sessions SNR 2 enregistrent déjà). Un jeu sur deux faces se joue donc à deux :
l'hôte change de face, l'invité la reçoit. Ce qui relance sa machine (snapshot, sauvegarde rapide, cartouche,
réglages de la machine) renvoie tout son état, comme au début, et les deux machines repartent de lui. L'invité
ne peut rien de tout cela (un message le dit).

La vitesse est celle de l'hôte : quand il en choisit une (pourcentage prédéfini ou saisi), l'invité la prend aussi,
et retrouve la sienne à la fin. La vitesse maximale (F9) et le turbo automatique des chargements sont refusés : les
deux machines doivent aller au même pas. Le volume et la coupure du son restent ceux de chacun. Les sessions SNR et
le bouton du Hacker (sa ROM n'est pas envoyée) restent refusés. *Réseau > Quitter la partie* la termine pour les
deux ; chaque machine continue seule.

*Réseau > Remapper les touches envoyées* permet à chacun de jouer avec sa manette quand le jeu attend des touches
du clavier. Exemple : le second joueur de Double Dragon joue avec A, Q, O, P et ESPACE ; on met en face de
« Joystick haut » la touche A, de « Joystick bas » la touche Q, etc. La colonne de gauche est ce que le joueur
appuie (touche, direction ou bouton de la manette, clavier comme joystick), celle de droite la touche du CPC envoyée
à la place : un clic sur une case attend la touche ou la manette. Une case de droite vide : la touche part telle
quelle (par défaut, rien n'est remappé). « + » ajoute une ligne, « Vider » enlève le remappage d'une ligne. Le
remappage est fait juste avant l'envoi, sur les touches de ce joueur : les deux machines reçoivent la même chose.

Le lien est en TCP : rien n'est perdu ni dans le désordre, ce qui suffit sur un réseau local ou une bonne connexion.
Sur une liaison Internet qui perd des paquets, un paquet perdu retient les deux jeux le temps qu'il soit renvoyé (de
l'UDP avec les touches des dernières images répétées dans chaque paquet, comme GGPO ou RetroArch, tiendrait mieux).

Sur Internet, l'hôte doit ouvrir le port (6128, en TCP) de sa box vers son ordinateur, et donner l'adresse de sa
box. `tests/CapriceForever.NetTest` relie deux émulateurs dans le même programme et vérifie qu'ils restent
identiques pendant une partie de Double Dragon à deux (chaque image, le second joueur au joystick remappé sur
A Q O P ESPACE), avec en cours de partie une disquette insérée
en B, deux inversions, une éjection, un changement de vitesse et l'envoi de toute la machine de l'hôte.
