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
