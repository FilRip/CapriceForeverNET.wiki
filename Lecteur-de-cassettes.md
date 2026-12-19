Créer une cassette (*Cassette > Créer une cassette...*) : l'emplacement du fichier, puis une cassette vierge est
insérée, touche REC enfoncée (comme `RecordTape` de l'original). Quand le CPC enregistre (SAVE), le bit d'écriture
cassette du PPI est relevé 44 100 fois par seconde ; le tout est écrit en WAV 8 bits mono (le format des cassettes
enregistrées par l'original), à chaque arrêt du moteur. La barre d'état affiche « ● REC » et la durée. Lecture,
Stop ou Rembobiner terminent l'enregistrement : la cassette redevient une cassette ordinaire, au début, que LOAD
relit ; Éjecter, un changement de machine ou la fermeture de l'émulateur écrivent aussi le fichier.

Contenu de la cassette (*Cassette > Voir le contenu...*, « Tape CDT viewer » de l'original) : les blocs de la
cassette CDT / TZX insérée, une couleur par type (données standard ou turbo avec le nom du fichier AMSDOS et le
numéro de bloc, ton pur, impulsions, enregistrement direct, pause, groupe, texte, message, infos d'archive,
matériel...), le bloc en cours de lecture marqué ▶ et suivi pendant la lecture ; nombre de blocs et durée totale.
À droite, le détail du bloc choisi : *Infos* (position, durée et champs du bloc), *Données* (hexadécimal et texte),
*En-tête* (l'en-tête AMSDOS de l'enregistrement : nom, type, longueur, adresses, CRC) et *Paramètres* (les durées
des impulsions des blocs &11, &12 et &15, modifiables dans la cassette en mémoire, « Appliquer »). *Bloc lu*
sélectionne le bloc en cours, *Aller au bloc* un autre, *Lire à partir de ce bloc* en fait le prochain bloc lu.
Une cassette WAV ou CSW n'a pas de blocs : la fenêtre le dit.

Convertir une cassette (*Cassette > Convertir...*) : CDT / TZX, WAV et CSW dans tous les sens. La cassette insérée
est proposée comme source, la destination prend son nom avec la nouvelle extension (modifiable). La cassette est
d'abord lue en impulsions (WAV : seuil à 0 ; CSW : ses durées ; CDT : jouée par le moteur sur une copie, la
cassette du lecteur n'est pas touchée), puis écrite :
- WAV 8 bits mono, à 22 050, 44 100, 48 000 ou 96 000 Hz ;
- CDT, au choix : *Blocs de données (&11)* (les blocs du firmware du CPC, son pilote, synchro et octets, deviennent
  des blocs turbo avec les durées mesurées, les silences des pauses &20, et ce qui n'est pas reconnu, chargeur
  spécial ou bruit, reste en enregistrement direct &15 ; fichier compact, comme CSW2CDT), ou *Enregistrement direct
  seulement (&15)* (tout échantillon par échantillon : n'importe quel chargeur protégé) ;
- CSW 1.01 (RLE).
Essai avec la cassette originale de 1942 : CDT → WAV (33 Mo) → CDT redonne les 60 blocs de données identiques
octet pour octet (67 Ko), et le jeu se charge depuis ce CDT.

Convertir une cassette en disquette (*Cassette > Convertir en disquette...*) : les fichiers d'une cassette (CDT / TZX,
WAV ou CSW ; la cassette insérée est proposée) sont copiés sur une nouvelle disquette DSK, au format *DATA* (178 Ko)
ou *SYSTEM* (169 Ko, 2 pistes réservées à CP/M). La fenêtre liste les fichiers trouvés (nom sur la cassette, type,
adresse de chargement et d'exécution, taille, nom sur la disquette, état), chacun avec une case à cocher : tous sont
cochés au départ (*Tout cocher*, *Tout décocher*) et seuls les fichiers cochés sont copiés ; un fichier illisible
n'est pas cochable. *Convertir* écrit la disquette (le nom de
la cassette avec l'extension .dsk par défaut) et peut l'insérer dans le lecteur A, et lancer le programme.
- Les fichiers sont lus dans les blocs au format standard du firmware (enregistrement d'en-tête &2C et de données
  &16, segments de 256 octets vérifiés par leur CRC), regroupés par leurs numéros de bloc ; une WAV, une CSW ou une
  CDT en enregistrement direct est d'abord décodée. Les chargeurs spéciaux (turbo, protections) ne sont pas lus.
- Noms AMSDOS : celui de la cassette (lettres et chiffres, 8 + 3), extension BAS (BASIC, ASCII) ou BIN par défaut,
  un chiffre ajouté aux noms en double, SANSNOM pour un fichier sans nom. En-tête AMSDOS avec le type, l'adresse,
  la longueur et l'exécution de la cassette ; pas d'en-tête pour un fichier ASCII. Un programme BASIC protégé est
  chiffré comme le BASIC le fait sur disquette (il ne l'est pas sur cassette).
- Un fichier illisible (CRC), incomplet ou qui ne tient plus sur la disquette est signalé, les autres sont écrits.
- Un chargeur BASIC qui charge ses fichiers par leur nom marche en général aussi depuis la disquette (AMSDOS ignore
  le « ! » des noms et cherche NOM, NOM.BAS puis NOM.BIN). Mais l'AMSDOS se réserve de la mémoire : un programme qui
  l'occupe aussi (1942, chargé de &0258 à &A668) donne « Memory full », comme depuis la cassette sur un CPC 6128.

Enregistrer sur une cassette qui a déjà des données (*Cassette > Enregistrer (REC) à la position actuelle*), comme
sur une vraie cassette : l'enregistrement part de la position de la cassette, efface ce qui est dessous et garde ce
qui suit. *Aller à la fin (après les données)* (sous Rembobiner) place la cassette juste après ses dernières données
(une demi-seconde après), et *Enregistrer à la suite (REC à la fin)* fait les deux d'un coup, pour ajouter des
programmes. Une cassette WAV est enregistrée dans son fichier ; une CDT, une CSW ou une cassette d'archive dans un
nouveau fichier WAV (demandé), la cassette d'origine étant d'abord convertie en échantillons (comme
`ConvertCDTToPPI` de l'original).

Relais de la cassette (`SOUND_K7_RELAY_464.wav`, 7 ms) : le « clac » du relais du moteur quand le CPC lance la
cassette, en lecture comme en écriture (bit 4 du port C du PPI), sur toutes les machines ; au volume de
*Son > Mixage > Cassette*.
