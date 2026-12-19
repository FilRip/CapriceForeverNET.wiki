Clavier : les touches du PC correspondent aux touches du CPC **par position** ; le CPC français se
comporte donc en AZERTY et l'anglais en QWERTY, comme les vraies machines. Entrée = RETURN,
Entrée du pavé = ENTER, Retour arrière = DEL, Suppr = CLR, Alt gauche = COPY, pavé numérique = f0 à f9.
Raccourcis : F1 voir ou cacher le menu (*Affichage > Voir le menu* ; en plein écran, avec la barre d'état), F2 ouvrir et lancer, F3 sauvegarde rapide, Maj+F3 chargement rapide, F4 réglages de la machine, F10 STOP du Multiface 2, Fin bouton rouge du Hacker, F5 réinitialiser, F6/F7 lecture/stop cassette, Pause, F11 plein écran,
Fenêtre trop étroite pour tous les menus : les titres passent sur deux lignes (ceux qui ne tiennent pas sur la
première vont sur la seconde) ; si deux lignes ne suffisent toujours pas, elles sont équilibrées et des boutons ◀ ▶
à droite de la barre de menus (ou la molette sur la barre) font défiler les titres.
F12 débogueur Z80, Ctrl+F12 couper le son. Fermer la fenêtre principale quitte l'application (avec les fenêtres d'outils).

Clavier (*Entrées > Redéfinir les touches du clavier*) : un clavier complet de CPC 6128 avec le joystick 0 ;
cliquer une touche du CPC, appuyer sur la touche du PC voulue, *Affecter*. Sous chaque touche du CPC sont
indiquées les touches du PC qui l'actionnent. *Par défaut* revient à la disposition d'origine (positionnelle).
Onglets *Clavier UK*, *Clavier FR (AZERTY)*, *Clavier SP* (marquage des touches des CPC anglais, français et
espagnols, repris de l'original) et *Codes CPC* (numéros de touche du firmware, ceux d'INKEY(n) et KEY DEF n, avec en option la ligne et le bit de la
matrice lus directement par les programmes) ; avec le clavier FR, les touches du PC
sont nommées comme sur un clavier AZERTY. Le choix est gardé.
La disposition est enregistrée dans `keyboard.json` (à côté de `settings.json`, dans le dossier
`CapriceForever.NET` de l'utilisateur) et rechargée au démarrage. F2 à F12 et Pause restent réservées aux raccourcis de l'émulateur.
