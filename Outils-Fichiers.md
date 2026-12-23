Fichiers (*Outils > Fichiers*) : les fichiers AMSDOS de la disquette du lecteur A ou B. À gauche : le lecteur, le
format (AMSDOS DATA, secteurs &C1-&C9, SYSTEM, &41-&49, ou ROMDOS D10 / ParaDOS, &11-&1A sur 2 faces ; reconnu
tout seul) et la piste du catalogue (0 en DATA et en ROMDOS D10, 2 en SYSTEM, ou une autre au choix : les pistes d'avant sont alors réservées), la liste des fichiers
(`utilisateur: NOM.EXT taille`, L = lecture seule, C = caché), la place libre et les entrées libres du catalogue,
l'en-tête AMSDOS du fichier choisi (type, chargement, longueur, exécution). À droite : la carte des secteurs, les
pistes en colonnes et les secteurs en lignes : gris libre, blanc occupé par un fichier, jaune le fichier choisi,
orange le catalogue, bleu les pistes réservées (en ROMDOS D10, une colonne par face, le numéro de la face sous
celui de la piste) ; un clic sur un secteur choisit son fichier et ouvre la fenêtre *Disquette* (si elle ne
l'est pas déjà) sur ce secteur : même lecteur, même piste, même face, même ID. Boutons :
- Importer : un fichier du PC, puis son nom AMSDOS (8 caractères + 3, majuscules au choix, utilisateur) ; un
  fichier qui a déjà un en-tête AMSDOS le garde (avec le nouveau nom), sinon un en-tête binaire peut être ajouté
  (adresses de chargement et d'exécution), sans lui le fichier est un fichier ASCII ;
- Exporter : les octets du fichier dans un fichier du PC, avec ou sans l'en-tête AMSDOS (case à cocher) ;
- Copier : vers le lecteur A ou B, sous le même nom ou un autre ;
- Supprimer : comme ERA (les entrées du catalogue reçoivent &E5).
Un fichier du même nom est remplacé après confirmation. La disquette devient modifiée (à enregistrer), refusé si elle
est protégée. Les écritures sont gardées dans une session SNR 2. Rafraîchie deux fois par seconde.
Glisser des fichiers du PC sur la fenêtre les importe, comme le bouton Importer (le nom AMSDOS est demandé pour
chacun).