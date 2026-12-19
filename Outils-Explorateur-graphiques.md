Explorateur graphique (*Outils > Explorateur graphique*) : la mémoire dessinée en tuiles, pour retrouver les
sprites, polices et décors d'un jeu (onglet « Tiles » de l'original). Réglages :
- Mode : celui de l'écran à cet instant, ou mode 0, 1, 2 (2, 4 ou 8 pixels par octet), avec les couleurs actuelles
  des stylos (palette de l'ASIC sur CPC+, moniteur choisi) ;
- Adressage : linéaire (les octets d'une tuile se suivent ligne après ligne, les tuiles se suivent colonne après
  colonne) ou écran (lignes d'une tuile espacées de &800, comme l'écran du CPC : 40 × 25 tuiles depuis &C000) ;
- Accès : lue par le Z80, écrite par le Z80 (ROM et banques de RAM du moment), ou RAM directe ;
- Mémoire (en haut à droite) : le bloc de 64 Ko de la RAM, comme dans le débogueur (« 0 - 64 », « 64 - 128 »
  sur un 6128, plus avec une extension) ; au-delà du premier bloc, l'accès est forcément la RAM directe ;
- Zoom, taille d'une tuile (octets × lignes), taille de la grille ou « Ajuster » pour remplir la fenêtre ;
- Quadrillage : les lignes de délimitation autour de chaque tuile (décoché : les tuiles se touchent).
La barre de défilement, la molette, Page préc./suiv., les boutons −1 / +1 (un octet), les boutons du pas (nombre
d'octets au choix, par exemple 80 pour une ligne de l'écran) et le champ d'adresse (hexadécimal ou décimal)
déplacent la première tuile. Un clic (ou les flèches) choisit une tuile, dessinée en
négatif ; on voit son adresse et son numéro, et sous la souris l'adresse et la valeur de l'octet. « Tuile en haut à
gauche » en fait la première tuile, « Voir en mémoire » ouvre ses octets dans le débogueur. « Surveiller »
redessine à chaque image (sinon « Rafraîchir »). « Enregistrer l'image » (PNG) et « Copier l'image » donnent les
tuiles sans le quadrillage, un pixel du CPC par point (8 points par octet en largeur, lignes doublées).
