Souris (*Entrées*, comme dans Caprice Forever) : la souris du PC peut jouer le rôle d'un périphérique du CPC.
Choisir à nouveau le même rétablit la souris normale.
- Maj+F7 : souris Symbiface II (boutons gauche, milieu, droit). Avec elle, l'horloge de la Symbiface II est là aussi
  (ajout : &FD15 choix du registre, &FD14 lecture/écriture ; une DS12887 à l'heure du PC, sa mémoire gardée tant
  que la machine vit) : SymbOS s'en sert pour reconnaître la carte, et donc utiliser sa souris (et afficher l'heure) ;
- Maj+F8 : souris AMX (déplacements sur le port joystick, boutons = feu 1, feu 3, feu 2) ;
- souris Multiplay, port A (boutons en &F990, déplacements en &F992/&F993), sans raccourci comme dans l'original ;
- Maj+F9 : crayon optique (l'adresse du CRTC sous le pointeur est lue par R16/R17) ;
- Maj+F10 : pistolet Magnum Light Phaser (crayon optique, visée tant que la gâchette est appuyée) ;
- Maj+F11 : pistolet Gunstick (gâchette = feu 1, rayon détecté = bas) ;
- Maj+F12 : pistolet West Phaser (gâchette = feu 2 pendant 20 ms, rayon détecté = haut).
Les pistolets « voient » les pixels clairs sous le viseur (pointeur en croix) ; pour les souris le pointeur
est caché sur l'écran du CPC, le programme dessine le sien.
La visée est mesurée pendant le dessin de l'image (ajout) : quand le moteur dessine les lignes autour du pointeur,
il note pour chaque caractère du CRTC son adresse, sa colonne et les pixels qu'il couvre. Le crayon optique donne
l'adresse du caractère sous le pointeur ; le Gunstick et le West Phaser guettent le faisceau sur sa colonne ; le
Magnum Light Phaser, dont le capteur voit un disque autour de la visée (2 lignes de caractères de rayon), se
déclenche sur le premier pixel clair de ce disque dans l'ordre du balayage, et R16/R17 prennent l'adresse de ce
caractère plus 2 (retard du pistolet et du CRTC). Sur un fond clair, c'est donc au-dessus de la visée, comme avec
le vrai pistolet : le menu du disque Magnum Light Phaser compte là-dessus (la ligne lue doit être 2 à 3 lignes
au-dessus du jeu visé). L'original estimait ces valeurs avec une formule tirée de R0, R2, R4 et R7, juste pour
certains réglages du CRTC seulement : elle sert encore tant que rien n'est mesuré (visée dans la bordure).
