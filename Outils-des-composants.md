Composants (*Outils*) : une fenêtre par circuit, rafraîchie 5 fois par seconde, les valeurs qui viennent de
changer en orange (pratique en pas à pas) :
- CRTC 6845 : registres R0-R17 (boutons − et + pour changer R0-R15 d'un cran à la volée), type, adresse de l'écran, fréquence de l'image, compteurs (HCC, VCC, VLC), synchros ;
- Gate Array : mode, ROM basse/haute, configuration RAM, mémoire vue par le Z80, compteur d'interruptions, encres (clic sur une couleur : choix parmi les 27 couleurs du CPC, appliqué à la volée ; sous BASIC les tables de couleurs du firmware suivent, comme avec INK) ;
- PPI 8255 : ports A, B, C et contrôle, détail des bits (VBL, marque, 50/60 Hz, moteur, PSG...) ;
- PSG AY-3-8912 : registres, fréquence, mixeur et volume de chaque voie, bruit, enveloppe ; bouton devant chaque voie
  pour la couper ou l'activer (dans le son de l'émulateur, toutes réactivées à la fermeture de la fenêtre) et
  vu-mètre du niveau de chaque voie (dégradé blanc, jaune, rouge) ;
- contrôleur de disquette µPD765 : phase, moteur, MSR, commande et résultat, ST0-ST3, lecteurs ;
- ASIC (CPC+) : verrou, interruption programmable, écran coupé, défilement fin, DMA, sprites, palette 12 bits ;
  clic sur une couleur de la palette (stylos, bord, couleurs des sprites) : barres rouge/vert/bleu de 0 à 15, OK ou Annuler ;
  images des 16 sprites (4 x 4) à droite de leur liste, bouton devant chaque sprite (ou clic sur son image) pour le
  cacher sur l'écran du jeu, boutons « Afficher tous » et « Cacher tous » ;
  bouton et vu-mètre pour chaque canal DMA (canal coupé : ses écritures de volume dans le PSG sont mises à 0).
  Les sprites cachés et les canaux coupés reviennent à la fermeture de la fenêtre.
