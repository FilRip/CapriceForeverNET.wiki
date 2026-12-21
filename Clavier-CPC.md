Clavier : les touches du PC correspondent aux touches du CPC **par position** ; le CPC français se
comporte donc en AZERTY et l'anglais en QWERTY, comme les vraies machines. Entrée = RETURN,
Entrée du pavé = ENTER, Retour arrière = DEL, Suppr = CLR, Alt gauche = COPY, pavé numérique = f0 à f9.
Raccourcis : F1 voir ou cacher le menu (*Affichage > Voir le menu* ; en plein écran, avec la barre d'état), F2 ouvrir et lancer, F3 sauvegarde rapide, Maj+F3 chargement rapide, F4 réglages de la machine, F10 STOP du Multiface 2, Fin bouton rouge du Hacker, F5 réinitialiser, F6/F7 lecture/stop cassette, Pause, F11 plein écran,
*Affichage > Voir la barre d'état* (cochée par défaut, retenue dans les préférences) cache ou affiche la barre en bas de
la fenêtre (absent de l'original). Un clic gauche sur l'état du son dans la barre (*Actif* / *Coupé*) coupe ou remet le son,
comme *Son > Couper le son* (Ctrl+F12) ; un clic droit ouvre *Son > Mixage*. Un clic sur la vitesse (en bas à droite)
ouvre juste au-dessus le menu *Machine > Vitesse*. Le bouton Power (⏻), à gauche du son, réinitialise le CPC (F5).

Fenêtre trop étroite pour tous les menus : les titres passent sur deux lignes (ceux qui ne tiennent pas sur la
première vont sur la seconde) ; si deux lignes ne suffisent toujours pas, elles sont équilibrées et des boutons ◀ ▶
à droite de la barre de menus (ou la molette sur la barre) font défiler les titres.
F12 débogueur Z80, Ctrl+F12 couper le son. Fermer la fenêtre principale quitte l'application (avec les fenêtres d'outils).

*Entrées > Utiliser la redéfinition des touches du clavier* (cochée par défaut) : cochée, les touches sont
positionnelles (ou redéfinies) : la touche du PC qui est à la place d'une touche du CPC appuie sur cette touche, comme
sur la vraie machine. Décochée, une touche qui donne un caractère sur le PC (lettres, chiffres, signes, espace) tape
ce caractère sur le CPC, avec les touches et SHIFT qu'il y faut : sur un clavier PC français, la touche à gauche du
SHIFT droit écrit `!` (et non le `=` de la touche du CPC à cet endroit), et `1` se tape avec SHIFT comme sur le PC.
Un caractère que le CPC n'a pas (é sur un CPC anglais) est ignoré. Le pavé numérique (touches f0 à f9), les flèches,
RETURN, DEL, SHIFT, CONTROL, COPY et les combinaisons avec CONTROL restent positionnels. Le choix est gardé.

Clavier (*Entrées > Redéfinir les touches du clavier*) : un clavier complet de CPC 6128 avec le joystick 0 ;
cliquer une touche du CPC, appuyer sur la touche du PC voulue, *Affecter*. Sous chaque touche du CPC sont
indiquées les touches du PC qui l'actionnent. *Par défaut* revient à la disposition d'origine (positionnelle).
Onglets *Clavier UK*, *Clavier FR (AZERTY)*, *Clavier SP* (marquage des touches des CPC anglais, français et
espagnols, repris de l'original) et *Codes CPC* (numéros de touche du firmware, ceux d'INKEY(n) et KEY DEF n, avec en option la ligne et le bit de la
matrice lus directement par les programmes) ; avec le clavier FR, les touches du PC
sont nommées comme sur un clavier AZERTY. Le choix est gardé.
La disposition est enregistrée dans `keyboard.json` (à côté de `settings.json`, dans le dossier
`CapriceForever.NET` de l'utilisateur) et rechargée au démarrage. F2 à F12 et Pause restent réservées aux raccourcis de l'émulateur.

*Entrées > Saisir le contenu du presse-papiers* (Ctrl+Maj+V ; Ctrl+V seul reste une combinaison du CPC) : le texte
du presse-papiers est tapé au clavier du CPC, touche après touche, par exemple un listing BASIC copié d'une page web.
- **Retours à la ligne** : chaque ligne finit par RETURN, suivi d'une courte pause pour que le CPC ait le temps de
  prendre la ligne ou d'afficher ce qu'elle produit.
- **Caractères adaptés au clavier de la machine** :
  - les guillemets et apostrophes typographiques (’ “ ” « »), les tirets, les points de suspension et les espaces
    insécables sont remplacés par leurs équivalents simples ;
  - les accents sont tapés sur un CPC français, et deviennent la lettre simple sur un CPC anglais ou espagnol ;
  - les caractères sans touche (€…) sont ignorés, et leur nombre est indiqué.
- **Vitesse** : un texte de plus de 40 caractères est tapé en vitesse maximale, qui revient à la normale à la fin.
  La barre d'état indique les caractères restants.
- **Arrêter** : pendant la saisie, la même entrée du menu devient *Arrêter la saisie du presse-papiers*.
