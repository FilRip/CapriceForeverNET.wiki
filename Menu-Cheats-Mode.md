Cheats Mode (aide pour les jeux où il faut secouer le joystick très vite, comme dans Caprice Forever) :
- mode Decathlon : le joystick 1 va à gauche puis à droite en alternance ;
- mode Combat School : le joystick 1 tourne (gauche, haut, droite, bas).
Un seul mode à la fois. La vitesse se règle par *Plus vite* / *Plus lentement* ou, pendant le jeu, par gauche /
droite du joystick 1 (manette ou clavier-joystick) : de 1 mouvement toutes les 2 images (1 pour Combat School)
à 1 toutes les 15 images, 8 au départ. Les autres directions et les boutons de feu restent utilisables.
*Poke...* : écrit un octet à une adresse de la mémoire vue par le Z80 (nombre de vies...). Adresse et valeur en
décimal comme le POKE du BASIC, ou en hexadécimal avec &, #, $, 0x ou h. *Valider* (ou Entrée) écrit la valeur,
autant de fois que voulu ; la fenêtre indique l'ancienne valeur.

*Action Replay...* : trouve l'adresse d'un compteur (vies, énergie, temps...) en comparant la mémoire écrite par
le Z80 entre deux moments du jeu. « Nouvelle recherche » (faite aussi à l'ouverture) prend une photo des 64 Ko ;
« Égal », « Différent », « Plus petit » et « Plus grand » ne gardent que les adresses dont l'octet se compare ainsi
à sa valeur précédente, ou à une valeur fixe. Les 4 banques de 16 Ko peuvent être exclues. Les résultats
(adresse, ancienne et nouvelle valeur) s'affichent seuls jusqu'à 200 (bouton « Afficher les résultats » au-delà).
Sur un résultat : point d'arrêt en écriture dans le débogueur (pour trouver la routine qui change le compteur),
« Voir en mémoire » (ou double-clic), et, en plus de l'original, « Écrire » une nouvelle valeur.

*Scripts...* : les scripts de Caprice Forever (port de `TFormCheatScripts` et des classes `TCheatAction*`). Le
script se tape dans la fenêtre, se charge et se sauvegarde en fichier texte (Charger, Sauvegarder), s'exécute
(Exécuter, puis Arrêter pendant qu'il tourne ; la ligne en cours est affichée) ; *Instructions* ouvre la liste
des commandes. Une commande par ligne (`;` commentaire, `:nom` étiquette) : goto (saut sans condition) et savedrivea / savedriveb (enregistrent la disquette ; drivea= la remplace sans l'enregistrer), ajouts de cette version, autotype, autotypeandwait, wait, poke,
diff, equal, reset, end, exit, pause, keydown, keyup, drivea, driveb, ejecta, ejectb, flipsides, swapdrives,
copyfile, tape, tapeplay, tapestop, tapecounter, tape2wav, tape2csw, tape2ppi, mf2stop, mf2reset, screenshot,
screenshotmode2, screendiff, screendiffmode2, fullspeed, realspeed, et celles trouvées dans les sources de
l'original (drivea_wp, driveb_wp, drivemotor, tapemotor, taperecord, creatediskdata, customspeed, loadsna,
savesna, cpckeypressed, pressedkeyscount, keyshiftpressed, keyctrlpressed, winkeydown, winkeyup, mouse,
mousepos, mousedown, mouseup, sectorflagsa, loadprofile, audiovolume, resumescriptatreset, refreshdisplay,
noscreenshot, notape, noprinter). Comme dans l'original, un reset fait par l'utilisateur arrête le script, sauf
après resumescriptatreset. Le script avance au rythme du CPC (une étape par image), les commandes immédiates s'enchaînent dans la
même image. Une ligne non reconnue est signalée et ignorée. Ajout : `\n` dans autotype = RETURN. Le texte et le
fichier du script sont gardés.
