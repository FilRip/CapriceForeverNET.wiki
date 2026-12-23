Explorateur graphique (*Outils > Explorateur graphique*) : la mémoire dessinée en tuiles, pour retrouver les
sprites, polices et décors d'un jeu (onglet « Tiles » de l'original). Réglages :
- Source : la mémoire du CPC, un fichier d'une disquette insérée (lecteur A ou B) ou un fichier du PC
  (« Choisir un fichier... », 4 Mo au plus) ; les fichiers d'une disquette sont listés selon son format (DATA,
  SYSTEM, ROMDOS D10 de ParaDOS), la liste est relue à chaque ouverture. On explore les données du fichier sans
  son en-tête AMSDOS quand il en a un (l'adresse de chargement et le type sont rappelés) :
  les adresses sont alors des positions dans le fichier, découpé en blocs de 64 Ko, l'accès est grisé. Une tuile
  éditée ne change que la copie du fichier (la disquette reste intacte). La source « Disquette entière » (lecteur A
  ou B) donne tous les secteurs de la disquette, piste après piste, face 0 puis face 1, les secteurs d'une piste dans
  l'ordre de leurs ID ; sous la souris et pour la tuile choisie, on lit la piste, la face, le secteur et la position
  dans le secteur. « Rafraîchir » relit la disquette (si elle a changé) ;
- Mode : celui de l'écran à cet instant, ou mode 0, 1, 2 (2, 4 ou 8 pixels par octet), avec les couleurs actuelles
  des stylos (palette de l'ASIC sur CPC+, moniteur choisi) ;
- Couleurs : les 16 stylos utilisés pour dessiner. Par défaut, ceux du CPC (suivis quand le programme les change) ;
  un clic sur un stylo choisit une autre des 27 couleurs, comme dans *Outils > Gate Array*, et ce sont alors les
  couleurs choisies qui servent (aussi dans l'éditeur de tuile, l'image enregistrée ou copiée) jusqu'à « Couleurs du
  CPC ». « Enregistrer .PAL... » et « Charger .PAL... » écrivent et lisent un fichier de palette d'Advanced OCP Art
  Studio (239 octets : mode, 16 stylos et bordure ; écrit avec un en-tête AMSDOS, adresse &8809 ; lu avec ou sans) ;
  le chargement choisit aussi le mode du fichier. L'animation des couleurs n'est pas reprise : la première image
  seulement, et les 12 images sont écrites avec la même couleur ;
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
gauche » en fait la première tuile, « Voir en mémoire » ouvre ses octets dans la fenêtre *Mémoire*. « Surveiller »
redessine à chaque image (sinon « Rafraîchir »). « Enregistrer l'image » (PNG) et « Copier l'image » donnent les
tuiles sans le quadrillage, un pixel du CPC par point (8 points par octet en largeur, lignes doublées).

Onglet « Carte » (le Mapper de l'original) : pour voir la carte d'un niveau faite de tuiles. Première tuile (tuile
n° 0) et dernière tuile (ou le nombre de tuiles), début des données de la carte, taille en cases, sens de
remplissage (de droite à gauche, de bas en haut) et indexation : octets linéaires (un octet par case), compression
RL0 (un 0 suivi d'un nombre donne autant de cases de la tuile 0), mots big endian (deux octets par case, poids fort
d'abord), compression et linéaire (un octet de compte : bit 7 à 1, les compte & 127 octets suivants sont des tuiles ;
sinon l'octet suivant est répété compte fois). Les numéros sont pris modulo le nombre de tuiles. Les boutons
« = tuile choisie » reprennent l'adresse de la tuile sélectionnée dans l'onglet Tuiles. « Aperçu de la carte » montre
la carte dans la grille : la barre de défilement, la molette, −1 / +1 et le pas déplacent alors le début de la carte ;
un clic sur une case donne la tuile et l'adresse de sa donnée (« Voir en mémoire » montre cette donnée), un
double-clic ouvre l'éditeur sur la tuile de la case. « Enregistrer l'image » et « Copier l'image » donnent alors la
carte entière. Dans l'onglet Tuiles, le numéro d'une tuile est compté depuis la première tuile de la carte.

Éditeur de tuile (double-clic sur une tuile, ou « Modifier la tuile... ») : les pixels de la tuile en grand, dans
le mode de l'explorateur. Outils : pipette (prend le stylo d'un pixel), crayon (on peut glisser), remplissage (les
pixels du même stylo qui se touchent). Bouton gauche : couleur de gauche, bouton droit : couleur de droite ; un clic
gauche ou droit sur un stylo de la palette (16, 4 ou 2 selon le mode) le choisit. Avec « Modifier la palette », un
clic sur un stylo ouvre les 27 couleurs du CPC et change la couleur dans la machine, comme INK. Ajouts par rapport à
l'original : Défaire (Ctrl+Z), quadrillage au choix, aperçu à la taille réelle, pixel et octet sous la souris, zoom
de départ qui remplit la fenêtre. « Copier l'image » met la tuile dans le presse-papiers. Appliquer (Entrée) écrit
la tuile dans la mémoire choisie, Annuler (Échap) la laisse telle quelle.
