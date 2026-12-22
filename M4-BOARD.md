**Carte M4** (Duke) : *Réglages de la machine > Périphériques > Carte M4*, avec en dessous le dossier de sa carte
SD et la carte réseau du PC à utiliser (clés `.ini` `M4Board`, `M4Directory` et `M4Interface`). Absente des sources
de Caprice Forever ; faite d'après le source de la ROM et la documentation de Duke (`m4info.txt`, dépôt
`M4Duke/m4rom` pour les numéros des commandes).
- **La ROM** : cocher la case met la ROM intégrée (« Default M4 Board », *Intégrée ▾ > M4 Board 2.0.6*) en 6 dans
  la liste des ROMs hautes, à la place de celle qui y est, sauf si une ROM M4 (intégrée ou fichier `M4...`) y est
  déjà ; la décocher l'enlève de la liste. Un fichier `M4ROM` (« M4 BOARD ») peut aussi servir. Sans
  elle, un message le signale ; à l'inverse, la ROM sans la case cochée fait redémarrer le CPC en boucle (comme sans
  la carte). Au démarrage : « M4 Board v2.0.6 » sous la version du BASIC. *M4* s'affiche dans la barre d'état.
- **Fonctionnement** : la ROM envoie chaque commande sur le port &FE00 (octets) et la lance par une écriture sur
  &FC00 ; la carte répond dans sa propre ROM, qu'elle peut écrire : réponse en &E800, configuration en &F400
  (gardée jusqu'à la remise sous tension : remise à zéro par *Réinitialiser*), table des sockets en &FE00.
- **Carte SD** : un dossier du PC (`M4 SD` dans le dossier des réglages par défaut). Au démarrage, la carte SD est
  le lecteur courant : `CAT`, `LOAD`, `RUN`, `SAVE`, `|DIR` (avec filtre : `|DIR,"*.BAS"`), `|LS` (noms longs),
  `|CD` (`|CD,".."`, `|CD,"/"`), `|MKDIR`, `|ERA` (jokers), `|REN`, `|COPYF`, `|LONGNAME`, `|TIME` (heure du PC),
  `|VERSION`. Un `AUTOEXEC.BAS` à la racine est lancé au démarrage, comme sur la vraie carte.
  - Les noms sont trouvés sans tenir compte de la casse ; un nom long est aussi trouvé par son nom 8.3, celui que
    montre `CAT` (`LONGFI~1.TXT`).
  - Comme AMSDOS : un nom sans extension est cherché tel quel, puis en `.BAS` et `.BIN` ; un fichier enregistré sans
    extension reçoit `.BAS` ou `.BIN` selon son type. Les fichiers gardent leur en-tête AMSDOS.
  - Le CPC ne peut pas sortir du dossier de la carte.
- **Disquettes** : `|DISC` revient à AMSDOS (puis `|A`, `|B`), `|SD` retourne sur la carte SD, `|TAPE` sur la
  cassette. `|FCP,"A:JEU.BIN","C:JEU.BIN"` copie entre les lecteurs (`A:`, `B:`, `C:` la carte SD, `T:` la cassette).
- **Images DSK** : une image `.dsk` de la carte s'ouvre comme un dossier : `|CD,"JEU.DSK"` (`CAT` montre
  « Drive C:/JEU.DSK »), `|CD,".."` pour en sortir. On y lit et écrit les fichiers (`LOAD`, `RUN`, `SAVE`, `|ERA`,
  `|REN`), et les commandes de secteurs du BIOS (&84 et &85) lisent et écrivent ceux de l'image ; l'image est
  réécrite sur le PC à chaque modification. `|DSKX,"JEU.DSK","/DOSSIER"` extrait ses fichiers dans un dossier de la
  carte. Formats AMSDOS (Data, Système) seulement : pas de ROMDOS ni de PARADOS 80, pas de formatage de piste.
- **Jeux de disquette convertis en cartouche** (GX4000, « CPR DSK images » de la carte) : une cartouche `.CPR` qui
  contient la disquette d'origine s'ouvre comme une image DSK, en lecture seule : `|CD,"1942.CPR"`, `CAT`, `LOAD`,
  `RUN`, `|DSKX`. Ces cartouches ont le système, le BASIC et un AMSDOS modifié dans leurs premières pages, puis la
  zone de données de la disquette (format DATA) : ses blocs de 1 Ko à la suite, du catalogue (blocs 0 et 1) aux
  fichiers, à partir du début d'une page (la page 3 pour 1942). La page est trouvée en cherchant un catalogue
  AMSDOS valide, et la disquette est refaite en image DSK DATA. Essai : 1942 (`RUN"1942"`, et `LOAD"1942.ECR"`
  affiche l'écran titre).
- **Archives ZIP** (ajout de l'émulateur, la vraie carte ne les connaît pas) : une archive `.zip` de la carte s'ouvre
  aussi comme un dossier : `|CD,"JEUX.ZIP"` (`CAT` montre « Drive C:/JEUX.ZIP »), avec ses sous-dossiers
  (`|CD,"SOUS"`, `|CD,".."`) ; `|CD,".."` à sa racine ou `|CD,"/"` en sortent. On y fait tout comme sur la carte :
  `CAT` (noms longs en 8.3), `LOAD`, `RUN`, `SAVE`, `|ERA`, `|REN`, `|MKDIR`, `|COPYF` (entre l'archive et la
  carte aussi), `|DSKX`. Une image DSK ou une cartouche `.CPR` de l'archive s'ouvre comme sur la carte
  (`|CD,"JEU.DSK"`), et ses modifications sont écrites dans l'archive. L'archive est lue en mémoire à l'entrée
  (64 Mo au plus une fois décompressée) et réécrite entièrement à chaque modification. Un chemin depuis la racine
  (`/JEUX.ZIP/X.BAS`) n'entre pas dans une archive : il faut y être.
- **Images ISO** (CD, DVD ; ajout de l'émulateur aussi) : une image `.iso` (ISO 9660) s'ouvre de la même façon,
  en lecture seule : `|CD,"CPC.ISO"`, ses dossiers, `CAT` (fichiers marqués en lecture seule, tailles en Mo au-delà
  de 9999K), `LOAD`, `RUN`, `|COPYF` vers la carte, `|DSKX`, et les images DSK ou cartouches qu'elle contient
  (en lecture seule). Noms longs Joliet, sinon Rock Ridge, sinon les noms ISO 9660. L'image n'est pas chargée : seuls
  les dossiers parcourus sont gardés en mémoire et les fichiers sont lus dans l'image à la demande (une image de
  700 Mo s'ouvre et se copie avec moins de 100 Mo de mémoire pour tout l'émulateur). Un `SAVE` y est refusé (la ROM
  affiche alors « File already open »).
- **Réseau** : celui du PC, par la carte réseau choisie dans les réglages (*Celle du système* par défaut), sans
  émulation du Wi-Fi. `|NETSTAT` (IP, masque, passerelle, DNS et MAC de la carte), `|HTTPGET,"adresse"` (télécharge
  dans le dossier courant de la carte SD ; l'émulation attend la fin, 30 secondes au plus), `|HTTPMEM,"adresse",&4000,
  taille` (télécharge le début du fichier, taille octets au plus, dans la mémoire du CPC), et pour les programmes :
  sockets TCP en client et en serveur (connexion, envoi, réception, attente d'un client), résolution des noms,
  téléchargement en mémoire. Les connexions et réceptions se font en arrière-plan ; leur état est remis dans la
  table des sockets à chaque image. TCP seulement, comme la vraie carte ; `|NETSET`, `|WIFI` et `|UPGRADE` ne font
  rien. Essayé avec les exemples de Duke (dépôt `M4Duke/M4examples`) : `telnet.bin` et `tcpserv.bin`.
- **Cartouches** (CPC+) : `|CTRUP,"JEU.CPR"` copie une cartouche de la carte SD (`.CPR` ou binaire, 512 Ko au plus)
  dans la « flash » de la carte (`m4/cartridge.cpr` sur la carte SD, gardée d'une session à l'autre) ; `|CTR` la
  démarre, comme *Médias > Insérer une cartouche* (la machine devient un CPC+ si besoin et redémarre dessus ; la vraie
  carte plante sur un CPC qui n'est pas un Plus).
- **Instantanés** : `|SNA,"JEU.SNA"` charge un instantané (64 ou 128 Ko) de la carte SD. Un instantané v3 à mémoire
  compressée (taille de mémoire à 0 dans l'en-tête, blocs `MEM0` et `MEM1` compressés en RLE avec &E5) est décompressé
  par la carte (commande C_SNAFLAT) : la ROM le lit ensuite comme un instantané non compressé. À son
  démarrage, la carte sélectionne la ROM haute de l'instantané (octet &55 de l'en-tête) et finit le saut de la ROM
  M4 d'un coup : un instantané pris dans une ROM (BASIC…) repart bien. L'instantané doit venir du même modèle (un
  instantané de 464 pris dans le BASIC 1.0 plante sur un 6128). Le nom passé par `|SNA` est suivi de 3 octets de
  plus : il s'arrête au premier caractère de contrôle ou guillemet.
- **ROMs de la carte** : comme la vraie carte, elle garde ses ROMs sur sa carte SD, dans `m4/romslots.bin` (32 ROMs
  de 16 Ko) et `m4/romconfig.bin` (pour chaque emplacement : 0 éteinte, 1 allumée, 2 envoyée et à flasher, et son
  nom), créés vides au premier démarrage. Une ROM allumée remplace, dans son emplacement, celle de la liste des ROMs
  de la machine (pas la ROM M4 elle-même).
  - `|ROMUP,"UTOPIA.ROM",15` : envoie une ROM de la carte SD (avec ou sans en-tête AMSDOS) dans l'emplacement 15 ;
  - `|ROMSET,15,0` / `|ROMSET,15,1` : éteint ou rallume l'emplacement ;
  - `|ROMUPD` : applique les changements (les ROMs envoyées sont « flashées ») ; un reset du CPC (`CALL 0`) les
    initialise ;
  - `|M4HELP` liste les ROMs 0 à 31, `|M4HELP,15` les commandes d'une ROM ;
  - `|M4ROMOFF` : éteint la ROM M4 et réinitialise le CPC (pour la vraie disquette ou une cartouche CPC+) ;
  - `|ROMSOFF` : éteint toutes les ROMs ; `|ROMSOFF,6,1` toutes sauf la 6, avec un reset (`,0` : sans reset).
    L'AMSDOS du CPC (ROM 7) n'est pas une ROM de la carte et reste là.
  
  Ces deux extinctions durent jusqu'à la prochaine mise sous tension : *Réinitialiser* (F5) remet toutes les ROMs.
  Essai : Utopia envoyée en 15 (`|HELP` d'Utopia répond, `|M4HELP` la montre), `|ROMSOFF,6,1` puis `|M4ROMOFF`.
