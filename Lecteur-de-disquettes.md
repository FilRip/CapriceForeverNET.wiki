Fichiers : disquettes `.dsk`, `.ipf` et `.raw` (lecteurs A et B, enregistrement des modifications), cassettes `.cdt`, `.tzx`,
`.csw` et `.wav`, snapshots `.sna` (chargement et enregistrement). Un fichier glissé sur la fenêtre est
chargé et lancé automatiquement (`RUN"` détecté sur la disquette, `|TAPE` + `RUN"` pour une cassette).
Archives `.zip` : acceptées partout (ouvrir et lancer, glisser-déposer, menus des lecteurs, cassette,
snapshot, cartouche). Un seul fichier compatible est inséré directement ; s'il y en a plusieurs, une
fenêtre demande lequel insérer. L'archive n'est jamais modifiée : une disquette d'archive modifiée par le CPC
s'enregistre dans un nouveau fichier `.dsk` (proposé à côté de l'archive).

Disquettes IPF (SPS/CAPS) et RAW (CT Raw de KryoFlux) : converties en DSK étendu au chargement par le
décodeur de l'original (portage de `TIPFContainer`/`TRAWContainer`, sans la DLL CAPS) : secteurs faibles, GAP3
particuliers et erreurs de CRC conservés. L'image d'origine n'est jamais réécrite (enregistrement en `.dsk`).
`tests/tools/mkipf.py` et `mkraw.py` fabriquent des images de test à partir d'un DSK.

Bruits du lecteur de disquette (case *Son > Activer le son du lecteur de disquette*, cochée par défaut et gardée ;
décochée, le lecteur se tait sans perdre le volume choisi dans Mixage), sur toutes les machines qui en ont un (6128, 664, 464 avec DDI-1 / FD-1, CPC+) :
le moteur (`SOUND_FDC_MOTOR_6128.wav`, 200 ms = un tour de disquette à 300 tr/min) tourne en boucle tant que le
moteur est allumé (port &FA7E), avec une montée pendant les 300 ms du démarrage et une descente à l'arrêt ; la tête
(`SOUND_FDC_HEAD_6128.wav`, 12 ms) claque à chaque changement de piste du FDC, à l'échantillon près : « brrrt » des
déplacements sur plusieurs pistes, « tac... tac... » d'une lecture piste après piste. Rien n'est entendu en vitesse
maximale (turbo, turbo automatique du lecteur), qui coupe tout le son.

Création d'une disquette (*Disquettes > Création d'une disquette...*) : l'emplacement du fichier, puis le format
(deux questions à la suite), d'après la table des formats de l'original (`Common/disk_format.h`) : DATA (178 Ko,
secteurs &C1 à &C9) ou SYSTEM (« Vendor », 169 Ko, secteurs &41 à &49, 2 pistes gardées pour CP/M), 40 pistes,
1 face, 9 secteurs de 512 octets entrelacés, remplis de &E5 (catalogue vide) ; ou ROMDOS D10 (796 Ko, 80 pistes,
2 faces, 10 secteurs &11 à &1A de 512 octets, blocs de 2 Ko, 128 entrées de catalogue : le format « D10 » de ROMDOS,
lu aussi par ParaDOS, qu'il faut mettre à la place d'AMSDOS pour le lire sur le CPC, par exemple la ROM intégrée
« Default ParaDOS 1.2 » dans l'emplacement 7). Dans la même question : case

Inverser les disquettes (*Disquettes > Inverser les disquettes (A ↔ B)*) : la disquette de A passe dans B et celle
de B dans A ; un lecteur vide passe vide de l'autre côté. Les modifications non enregistrées, le nom, le chemin et la
protection en écriture suivent la disquette (elle reste « modifiée », l'enregistrement sera toujours proposé).

Insérer un répertoire (*Disquettes > Lecteur A (ou B) > Insérer un répertoire...*) : un dossier du PC est choisi,
ses fichiers sont copiés sur une disquette temporaire au format DATA, mise dans le lecteur (sans lancer de RUN).
S'ils dépassent 178 Ko (ou 64 entrées) mais tiennent sur une ROMDOS D10 (796 Ko, 128 entrées), une question propose
de créer plutôt une disquette ROMDOS D10 (lue avec la ROM ParaDOS ou ROMDOS à la place d'AMSDOS) ; *Annuler* ne fait
rien. Au-delà de 796 Ko, un message le dit et rien n'est fait.
Si l'autre lecteur a déjà une disquette temporaire au même nom, celle-ci reçoit le suffixe `-2`. Sur Android et iOS,
le dossier est lu par le sélecteur de dossiers du système.

Insérer des disquettes (*Disquettes > Insérer des disquettes...*, en bas du menu) : plusieurs fichiers choisis d'un
coup, triés par nom ; le premier va dans le lecteur A, le second dans le lecteur B. Un message liste ceux qui n'ont
pas été insérés (au-delà de deux).

Voyant du lecteur de disquette : dans la barre d'état, l'icône du lecteur avec sa lettre (A ou B) tant que le CPC lit
la disquette (lettre en rouge quand il écrit), gardée 120 ms après chaque accès pour qu'un accès court se voie ;
une info-bulle précise lecture ou écriture.

## Insérer, cataloguer et lancer

**Disquettes > Lecteur A** (ou **Lecteur B**) **> Insérer, cataloguer et lancer...** insère la disquette choisie puis
affiche ses fichiers (nom, extension, taille ; le programme de démarrage est présélectionné). Le format (DATA / SYSTEM /
ROMDOS D10, pour les disquettes 800 Ko de ParaDOS) et la piste du catalogue se choisissent dans la fenêtre, comme dans Outils > Fichiers. Un double-clic sur un
fichier tape `|A` (ou `|B`, ùA / ùB sur un clavier français) puis `RUN"FICHIER` au clavier du CPC, sans
redémarrage : le CPC doit être au BASIC. Si la disquette utilise d'autres utilisateurs que 0, `|USER,n` est tapé aussi.
Une disquette qui se lance par `|CPM` (détectée comme dans **Fichier > Ouvrir et lancer**) n'a pas de fichier à
choisir : `|CPM` est tapé directement. Depuis le lecteur B, un message rappelle que `|CPM` démarre toujours sur le lecteur A.
