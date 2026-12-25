Débogueur Z80 (*Outils > Débogueur Z80*) : désassemblage (désassembleur de l'original) qui suit PC,
registres et indicateurs (modifiables), pile, points d'arrêt en exécution, lecture ou écriture (liés à la ROM présente à l'adresse), pas à pas (F7),
pas par-dessus les CALL/RST/DJNZ/LDIR (F8), exécution jusqu'au curseur (F4), point d'arrêt sur la ligne (F9,
ou double-clic pendant l'exécution), continuer/pause (F5), attendre le prochain VBL (F6 : exécution jusqu'au
début de la synchro verticale du CRTC, l'écran montre l'image dessinée jusque-là). Les points d'arrêt sont
conservés lors d'un changement de machine. Dans le désassemblage, les flèches haut/bas font défiler au-delà de la
page, Page précédente/suivante affichent la page d'avant/d'après.
Liste « Mémoire : » en haut à droite : les blocs de 64 Ko de la RAM (« 0 - 64 » sur un 464, « 0 - 64 » et
« 64 - 128 » sur un 6128, plus avec une extension de RAM). « 0 - 64 » est la mémoire vue par le Z80 ; les autres
blocs montrent la RAM elle-même (désassemblage et assembleur), au choix seulement en
pause : la liste revient à « 0 - 64 » dès que le Z80 tourne (continuer, pas à pas...), puisqu'il ne peut pas
exécuter de code dans les autres blocs. Pas de PC ni de points d'arrêt dans les autres blocs.

La même liste propose aussi les ROMs, pour les déboguer : « ROM basse » et chaque ROM haute présente, nommée d'après
son en-tête (« ROM 0 : BASIC », « ROM 7 : CPM ROM »...). Ces vues sont en lecture seule ; un point d'arrêt posé dans
une ROM lui est attaché : il n'arrête le Z80 que si cette ROM est connectée à ce moment-là (un point d'arrêt en &0038
de la ROM basse ne s'arrête pas quand la RAM est visible à cette adresse).
- Clic droit sur une ligne du désassemblage : pose ou enlève un point d'arrêt (comme F9).
- La pile est à droite des registres : 10 mots à partir de SP (le nom d'un label quand un mot en est un), avec une
  barre de défilement (et la molette) pour aller plus loin vers &FFFF.
- Sous les registres, deux onglets : *Points d'arrêt* et *Labels*. Dans la liste des points d'arrêt, Maj / Ctrl +
  clic en choisit plusieurs, Suppr (ou *Supprimer*) les supprime. L'onglet *Labels* liste les labels écrits dans le
  désassemblage, par adresse, avec la première ligne de leur commentaire (et leur bloc de RAM ou leur ROM quand ce
  n'est pas la mémoire vue par le Z80) : double-clic ou Entrée, le désassemblage va au label ; Suppr efface le
  label (son commentaire reste).
- Onglet *Espions* (après *Labels*) : une ligne par adresse espionnée, en trois colonnes : son nom (label,
  firmware, `SCREEN`) et son adresse, ses 2 octets et le mot qu'ils forment, ses 16 octets en texte (`.` pour un
  octet non affichable), lus dans la mémoire vue par le Z80 et relus à chaque rafraîchissement (pause, pas à pas,
  point d'arrêt). La dernière ligne est toujours vide : un clic, une adresse ou un nom, Entrée, et l'espion est
  ajouté (Échap efface la saisie). Suppr retire les espions choisis (Maj / Ctrl + clic : plusieurs). Les espions
  sont gardés dans les réglages.
- Points d'arrêt sur les ports : *Port (OUT)* s'arrête après une écriture vers le port, *Port (IN)* après une
  lecture. `&7F` vise tous les ports `&7Fxx` (comme le CPC les décode : Gate Array), `&7F00` ce port seul ; la barre
  d'état dit le port, l'octet écrit et l'adresse de l'instruction (`Port &7F00 écrit (OUT &8D) par l'instruction en
  &0879`), le PC est sur l'instruction suivante.
- Condition et passage (ligne sous le type et l'adresse) : un point d'arrêt ne s'arrête que si sa condition est
  vraie, et seulement à partir du passage donné ; la liste montre ses passages (`— 10 passage(s)`), *Modifier* donne
  la condition et le passage aux points d'arrêt choisis. Conditions : nombres (`&41`, `#41`, `65`, `%0101`),
  registres (`A`... `HL`, `IX`, `SP`, `PC`, `IXH`, `AF'`...), `PORT` et `VAL` (le port et l'octet écrit d'un OUT,
  l'octet de l'adresse pour la mémoire), `PEEK(x)` et `DEEK(x)`, les labels et les noms du firmware, les opérateurs
  `= <> < <= > >=`, `AND OR NOT`, `& | ^ + -` (un espace après un `&` opérateur : `A & &0F`). Exemples : `A = &41`,
  `HL >= &C000 AND B <> 0`, `VAL & &C0 = &40` (un OUT vers le Gate Array qui choisit une couleur).
- Traces (case *Trace (sans arrêt)* sous la condition) : le point d'arrêt ne s'arrête plus, il écrit une ligne dans
  l'onglet *Traces* (après *Espions*) à chaque passage où sa condition est vraie (et à partir du passage donné), et
  la machine continue. Chaque ligne donne les cycles depuis le reset, l'adresse de l'instruction et le message, où
  les valeurs entre accolades sont calculées à chaque passage : un registre (`{A}`, `{HL}`, `{IX}`, `{SP}`...),
  l'octet à une adresse ou à un label (`{[&C000]}`, `{[vies]}`, `{[KM_READ_CHAR]}`), le mot qui y est
  (`{[[&BE00]]}`, `{[[HL]]}` : le mot pointé par HL), ou toute expression des conditions (`{PEEK(IX+2)}`, `{VAL}`,
  `{PORT}`, `{HL+2}`). En hexadécimal par défaut (2 chiffres pour un octet, 4 pour un registre 16 bits ou un mot) ;
  `{[vies]:d}` en décimal, `{A:c}` en caractère, `{{` et `}}` pour des accolades. Message vide : tous les registres.
  Exemple : `A={A} HL={HL} vies={[vies]:d}`. L'onglet garde les 20 000 dernières lignes ; *Effacer*, *Copier* (les
  lignes choisies, ou toutes), *Suivre les dernières lignes*. Avec *Affichage en direct*, les traces arrivent pendant
  que le CPC tourne. La case et le message s'appliquent tout de suite aux points d'arrêt choisis dans la liste (le
  message à Entrée ou en quittant la zone), sans *Modifier* ; sans point d'arrêt choisi, ils vont au prochain point
  d'arrêt ajouté (*Ajouter*, F9, clic droit dans le désassemblage). *Ajouter* sur un point d'arrêt qui existe déjà au
  même endroit le remplace (nouvelle condition, passage, trace) au lieu d'en créer un second.
- Bouton *Historique d'exécution* (à droite de la pile) : tant que le débogueur est ouvert, les 16 384 dernières
  instructions exécutées par le Z80 sont gardées ; le bouton les montre dans une fenêtre, de la plus ancienne à la
  dernière avant l'arrêt (« comment est-on arrivé là ? »). Une ligne par instruction : sa place avant l'arrêt (-1 : la
  dernière), les cycles depuis le reset, l'adresse, les octets et l'instruction (désassemblée depuis ses octets tels
  qu'ils étaient quand elle a été exécutée : un code qui se modifie ou une ROM déconnectée depuis restent justes), les
  registres AF BC DE HL IX IY SP avant elle, et les noms (label de l'adresse, `→ KM_READ_KEY` pour l'appel d'une
  entrée du firmware). Une ligne marque chaque interruption prise (`── interruption : saut en &0038 ──`), la dernière
  ligne donne la prochaine instruction (le PC). Le texte est en lecture seule, on peut le sélectionner et le copier
  (Ctrl+C, ou *Copier tout*) ; *Actualiser* le relit après un pas à pas ou un nouvel arrêt.
- Onglet *Pile d'appels* (après *Traces*) : la chaîne des appels en cours, retrouvée dans la pile du Z80 (les 128
  mots à partir de SP ; arrêt à &C000 quand la pile est en dessous, l'écran est au-delà). Un mot qui suit un
  `CALL nn` / `CALL cc,nn`, ou un RST du firmware suivi de son adresse (`RST #08` LOW JUMP, `#10` SIDE CALL, `#18`
  FAR CALL, `#28` FIRM JUMP), est pris pour une adresse de retour ; les autres (PUSH, données) sont ignorés. En haut
  la routine en cours (le PC, « dans afficheScore »), puis une ligne par appel : l'adresse et l'instruction de
  l'appel, la routine appelée (`→ TXT_OUTPUT`, avec les labels et les noms du firmware), la routine qui appelle, la
  place de l'adresse de retour dans la pile (`&BFF6 (SP+0)`). Double-clic ou Entrée : le désassemblage va à la ligne
  de l'appel (au PC pour la première). Les appels sont probables : un mot de données peut ressembler à une adresse
  de retour, et une interruption ne laisse pas de CALL devant la sienne.
- Couverture de code : tant que le débogueur est ouvert, chaque instruction exécutée est marquée, avec le nombre de
  fois où elle a tourné et ses cycles, par page de la mémoire (banc de RAM, ROM : la même adresse peut être de la RAM
  ou une ROM). Le désassemblage montre la chaleur de chaque ligne exécutée juste avant l'adresse : `░` exécutée, `▒`
  au moins 0,01 % du temps, `▓` au moins 0,1 %, `█` au moins 1 % (ces trois seuils se règlent dans *Fichier >
  Préférences*, rubrique *Couverture de code du débogueur Z80* ; ils sont remis dans l'ordre croissant). Avec l'option *Couverture de code : les octets
  exécutés sont du code* des *Paramètres de l'assistant* (cochée par défaut), une instruction exécutée n'est jamais
  prise pour des données (ni `db`, ni texte, ni `ds`), et le désassemblage se recale sur elle : les octets d'avant
  qui la chevaucheraient deviennent des `db`. Le reste est désassemblé comme avant : la reconnaissance des données
  par l'assistant ne devine plus que là où le code n'a pas tourné.
- Onglet *Couverture* (après *Pile d'appels*) : la carte de chaleur des routines de la mémoire affichée, de celle qui
  prend le plus de temps à celle qui en prend le moins (part du temps, cycles, instructions exécutées et nombre
  d'exécutions). Une routine commence à une adresse appelée par un CALL ou un RST, ou nommée (labels, firmware) ; ses
  cycles sont ceux de ses instructions, sans les routines qu'elle appelle. Double-clic ou Entrée : le désassemblage
  va à la routine. *Réinitialiser* oublie la couverture et les temps (pour mesurer une seule partie d'un programme),
  *Chaleur dans le désassemblage* montre ou cache la colonne de chaleur.
- Double-clic sur un point d'arrêt de la liste des points d'arrêt : le désassemblage va à son adresse (avec
  quelques lignes au-dessus), dans la ROM concernée si elle n'est pas connectée ; pour un point d'arrêt en lecture
  ou en écriture, la mémoire va aussi à l'adresse. Seule la vue change : ni le PC ni les registres ne bougent, et
  *Suivre le PC* se décoche.
- Recocher *Suivre le PC* ramène tout de suite le désassemblage à l'endroit où le Z80 est arrêté.
- Clic droit sur un registre : la fenêtre *Mémoire* (ouverte s'il le faut) montre la mémoire à l'adresse qu'il
  contient (I : I × 256). Un double-clic sur un point d'arrêt en lecture ou en écriture y montre aussi son adresse,
  quand elle est ouverte.
- Annotations : Entrée sur une ligne du désassemblage ouvre une zone de saisie sur la ligne. « nom: » en première
  ligne en fait le label de l'adresse (« sousFonction1: »), « nom = &8000 » nomme une autre adresse (une variable :
  les vies du joueur...), le reste est un commentaire, affiché au-dessus de l'instruction (Maj+Entrée : nouvelle
  ligne, Entrée : valider, Échap : annuler, zone vidée : annotation effacée). Partout où l'adresse d'un label est
  utilisée (CALL, JP, JR, LD...), son nom remplace l'adresse, qui est rappelée entre parenthèses à la fin de
  l'instruction (`call sousFonction1 (#4000)`), avec la première ligne de son commentaire. Les zones d'adresse
  (*Aller*, mémoire, points d'arrêt) acceptent aussi un nom : label, entrée du firmware (`TXT_OUTPUT`), `SCREEN`.
  Les annotations sont gardées pour la session (fermer et rouvrir le débogueur les retrouve) et enregistrées à
  chaque changement dans le dossier `Debugger` à côté du programme (dans le dossier des réglages s'il ne peut pas
  y écrire), un fichier par jeu : nommé d'après la disquette du lecteur A, sinon la date. La barre *Annotations*
  donne le nom du fichier en cours, la liste des fichiers enregistrés, *Charger* et *Nouvelles* (annotations vides,
  la suivante crée un nouveau fichier). Chaque annotation garde les 4 octets de son adresse : quand le débogueur
  retrouve en mémoire ceux d'un fichier enregistré (au moins 2 annotations, 85 % identiques), il reprend ce fichier
  tout seul (débogueur ouvert sans annotations, ou annotations en cours qui ne correspondent plus à la mémoire).
- Données : une ligne `db 16` dans la zone d'une annotation montre les 16 octets à partir de son adresse comme des
  octets (`db #3E,#01...`, 8 par ligne), `dw 4` comme 4 mots (`dw #1234...`, 4 par ligne, avec le nom d'un label quand
  un mot en est un : tables d'adresses), `text 12` comme du texte (`db "Hello",#0D,#0A`) ; la longueur en décimal,
  ou en hexadécimal avec `&`, `#`, `$` ou `0x` (`db` seul : 8 octets, `dw` seul : un mot). `code` : des instructions
  à cette adresse (l'assistant n'y cherche pas de données). Avec l'assistant (option *Reconnaissance des chaînes de
  caractères et des tableaux d'octets*), il trouve aussi tout seul les textes (au moins 6 caractères, surtout des lettres, terminés par un 0 ou par leur dernier
  caractère + &80 comme dans les ROM du CPC, 12 caractères sans fin), montrés en `db "Ready",#00` ou
  `db "Loadin","g"+#80`, et les octets répétés (8 fois au moins, `ds 23,#C7`), jamais sur la ligne du PC.
- Références croisées (« Rechercher toutes les références ») : **X** sur une ligne du désassemblage cherche les
  instructions qui utilisent son adresse, **Maj+X** celles qui utilisent l'adresse de son opérande (cible d'un CALL,
  variable lue ou écrite), **X** ou le clic droit dans l'onglet *Labels* celles d'un label. La recherche parcourt les
  64 Ko du bloc affiché, comme le débogueur les désassemble (données `db` / `dw` / `text`, textes et octets répétés
  sautés), et garde les CALL, RST, JP, JR, DJNZ, les lectures et écritures `LD (nn)`, les adresses chargées
  (`LD HL,nn`...) et les `dw`. Chaque recherche ouvre un onglet à côté de *Points d'arrêt* et *Labels* (la même
  adresse réutilise son onglet ; croix rouge : fermé ; *Actualiser* : refait la recherche) : adresse, instruction,
  type (appel, saut, lecture, écriture, adresse, donnée) et label de la routine qui la contient ; double-clic ou
  Entrée : le désassemblage y va. Les adresses calculées par le programme (`JP (HL)`, tables) ne sont pas trouvées.
- *Exporter .asm...* (sous le désassemblage) : écrit une partie du désassemblage dans un fichier source `.asm`
  à réassembler (RASM, WinAPE). On choisit l'adresse de début, l'adresse de fin (comprise) et le point d'entrée
  (proposés : la ligne choisie, 256 octets), en hexadécimal ou par un nom, et l'assistant ou non.
  Le fichier reprend les lignes comme le débogueur les montre (bloc de mémoire affiché, données `db` / `dw` / `ds`,
  `rst #08` suivi de son `dw`, octet inconnu en `db`), avec les labels de l'utilisateur, un label `l_XXXX` pour
  chaque CALL / JP / JR / DJNZ vers une instruction de la zone qui n'en a pas, les noms utilisés dans les
  instructions, ceux qui sont hors de la zone (firmware, labels extérieurs, `SCREEN`) donnés par `equ`, les
  commentaires de l'utilisateur au-dessus de leur ligne et ceux de l'assistant en fin de ligne, puis `org` et `run`
  avec le point d'entrée (son label quand il en a un).
- Plusieurs lignes : Maj+clic, Ctrl+clic (Ctrl+A : toutes) ; Ctrl+C les copie telles qu'affichées (labels et
  commentaires compris). Les lignes choisies et la ligne courante sont gardées par leur adresse : faire défiler
  (molette, barre de défilement) ne les déplace pas ; un Maj+clic choisit depuis la première ligne choisie, même
  sortie de la vue, et Ctrl+C copie aussi les lignes choisies hors de la vue.
- *Affichage en direct* (à côté de *Point d'arrêt (F9)*, coché par défaut, gardé dans les réglages) : pendant
  l'exécution, la fenêtre (PC, registres, pile, désassemblage) est remise à jour à chaque image du CPC, comme dans
  Caprice Forever, au lieu de 3 fois par seconde ; la vitesse de l'émulation ne change pas.
- Temps entre deux arrêts : sous le désassemblage, à droite, « Depuis l'arrêt précédent : 3 120 cycles (780 µs) ».
  À chaque arrêt (point d'arrêt, pause, pas à pas, pas par-dessus, jusqu'à la ligne), les cycles du Z80 depuis
  l'arrêt d'avant : entre deux points d'arrêt, le temps d'un CALL passé par *Pas par-dessus*, d'une instruction faite
  par *Pas à pas*. Les cycles sont les T-states du CPC, attentes du Gate Array comprises (un NOP fait 4 cycles), les
  µs sont donc des NOP. Rien après un reset ou un retour arrière.
- *Position balayage vidéo* (à côté d'*Affichage en direct*, gardé dans les réglages) : machine en pause, une
  ligne en hauteur et une ligne en largeur traversent toute l'image du CPC et se croisent là où en est le balayage
  vidéo (le point que le moteur dessine ensuite ; l'image montre ce qui est dessiné jusque-là). Elles clignotent en
  blanc et noir toutes les 500 ms ; la ligne et le pixel sont écrits à côté de la case (« hors de l'image » dans
  les bords et la synchro non affichés : seule la ligne en hauteur est alors visible). Une pause (F5) s'arrête à la
  fin d'une image : le balayage est alors une trentaine de lignes au-dessus de l'image (environ 900 instructions
  avant la première ligne affichée). Le pixel vient de la position horizontale du moniteur du CRTC (16 pixels par
  caractère), connue aussi sur les lignes non dessinées. Rien pendant l'exécution.
- Boutons *<<* (Ctrl+F7) et *>>* (Ctrl+F8) (à droite de *Position balayage vidéo*), machine en pause : un état du retour arrière en
  arrière ou en avant, soit une image (1/50 s). Arrêté au milieu d'une image (point d'arrêt, pas à pas), *<<*
  revient d'abord au début de cette image. *>>* réavance jusqu'au dernier état gardé. La barre d'état du débogueur
  donne la position (images et secondes avant le dernier état gardé), celle de la fenêtre principale aussi ; F5
  relance la machine depuis là (ce qui venait après est oublié). L'image du CPC est redessinée sans déclencher les
  points d'arrêt ni les traces ; l'historique d'exécution est effacé. Désactivés pendant l'exécution, quand il n'y
  a pas d'état de ce côté, ou quand le retour arrière n'est pas possible (voir *Retour arrière*).
- Barres de défilement du désassemblage : la verticale parcourt les 64 Ko (flèches : une ligne, clic dans la
  barre : une page, curseur glissé : l'adresse sous lui), l'horizontale montre la fin des lignes longues.
- Assistant du désassemblage (des règles, pas une IA générative), activé par la case *Activer l'assistant*
  (à droite de *Suivre le PC*, gardée dans les réglages). Le bouton *Paramètres de l'assistant* (en haut à droite,
  sous *Mémoire :*) choisit ce qu'il fait, une case par option, toutes cochées par défaut et gardées dans les
  réglages : commentaires automatiques sur les appels au firmware (noms, descriptions, RST lus avec leur adresse),
  sur les références aux variables système (et l'écran, `SCREEN`), reconnaissance des chaînes de caractères et des
  tableaux d'octets (`db`, `ds`), commentaires automatiques sur le matériel et le code (ports, boucles, JP (HL),
  LDIR, HALT, IM 2, mémoire pointée au PC). Les labels, commentaires et données de l'utilisateur restent toujours
  affichés. Décochée, le désassemblage ne montre plus que ce que
  l'utilisateur a écrit : ses labels (et leurs noms dans les CALL, JP...), ses commentaires, et la première ligne
  du commentaire de la cible d'un saut ; les RST du firmware y sont lus comme une seule instruction :
  - le firmware : quand ses vecteurs sont en RAM, chaque entrée des blocs de sauts (&B900-&BDF7) et des restarts
    (&0000-&003F) a son nom (`TXT_OUTPUT:`) et une courte description ; un CALL ou un JP vers elle montre le nom
    et la description. Un RST &08, &10, &18 ou &28 des blocs de sauts est lu avec les 2 octets d'adresse qui le
    suivent (une seule ligne, `rst #08,#93FE ; LOW JUMP vers #13FE, ROM basse active...`) au lieu d'instructions
    sans sens ;
  - les variables du système (AMSDOS, BASIC, firmware, aux adresses du 464 ou du 664/6128) : un accès à leur
    adresse est commenté (`ld a,(#A701) ; AMSDOS : numéro d'utilisateur courant`) ;
  - l'écran : le premier octet de la mémoire vidéo (d'après les registres 12 et 13 du CRTC, &C000 par défaut) est
    le label `SCREEN` ; une adresse de l'écran est donnée par sa ligne, son octet et son trait dans le caractère ;
  - les noms et descriptions du firmware et les variables du système viennent de deux fichiers texte du dossier
    `symbols` à côté du programme : `firmware.txt` (`&BB5A | TXT_OUTPUT | français | English | 664+`, la dernière
    colonne pour une entrée absente du 464) et `system_variables.txt` (`&A701 | &A701 | 1 | français | English`,
    adresse 664/6128, adresse 464 ou `-`, taille). Les colonnes sont séparées par ` | `, les lignes qui commencent
    par `;` sont des commentaires. On peut y ajouter, modifier ou supprimer des lignes pour personnaliser
    l'assistant : ils sont relus à l'ouverture du débogueur, une ligne illisible est ignorée et signalée dans la
    barre d'état. Sans le dossier (Android, iOS, RetroArch), ceux intégrés au programme servent ;
  - les entrées-sorties : les registres sont suivis le long des lignes (`ld bc,#7F10` ... `out (c),c`), et le port
    d'un IN ou d'un OUT est expliqué avec l'octet envoyé : Gate Array (stylo, couleur et son nom, mode et ROM,
    configuration de la RAM), CRTC (registre choisi et son rôle), sélection de ROM, PPI (port C : PSG, ligne du
    clavier, moteur de la cassette), moteur des lecteurs, FDC, imprimante ;
  - sur la ligne du PC, les vraies valeurs des registres : adresse visée par (HL), (IX+d)..., JP (HL), et ce que
    fait un LDIR (nombre d'octets, source, destination) ;
  - un JR ou un DJNZ vers l'arrière est signalé comme une boucle ; HALT et IM 2 sont expliqués.
- Sous les registres : ceux qui pointent sur une adresse connue (label, `SCREEN`, variable du système, place de
  l'écran).
- Pas sortant (Maj+F8, bouton *Pas sortant*) : exécute jusqu'au retour de la procédure en cours. Le Z80 avance
  instruction par instruction et s'arrête juste après un retour effectué (RET, RET cc pris, RETI, RETN) avec la pile
  au niveau ou au-dessus de celle du moment où l'on a appuyé : les retours des sous-procédures et des interruptions
  sont ignorés, et ce que la procédure a empilé (PUSH) ne gêne pas. L'exécution se fait par paquets : la fenêtre
  reste utilisable, F5 l'interrompt, et un point d'arrêt rencontré en chemin l'arrête aussi.

Assembleur en ligne : machine en pause, double-clic sur une ligne du désassemblage, la saisie s'ouvre à droite
de la ligne (qui reste visible). Entrée écrit l'instruction à l'adresse de la ligne (quelle que soit sa taille)
et passe à la ligne suivante ; Entrée sur une saisie vide ou Échap pour sortir ; flèches haut/bas pour changer
de ligne. Même syntaxe que le désassembleur, instructions non documentées comprises (`sll`, `ixh`, `out (c),0`...).
Nombres : `&12`, `#12`, `$12`, `0x12`, `12h`, décimal, `'A'` ; `$` = adresse de la ligne (`jr $-2`) ;
additions/soustractions simples (`ld hl,&C000+80`) ; directives `db` (octets et "texte") et `dw`.
Le désassemblage s'élargit avec la fenêtre.
