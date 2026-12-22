**USIfAC II** (Universal Serial Interface for Amstrad CPC II, de John Konstantopoulos « ikonsgr ») : *Réglages de la
machine > Périphériques > USIfAC II*, avec en dessous le dossier de sa clé USB.
- **La carte** : elle n'a pas d'EPROM. Son microcontrôleur (un PIC 18F47Q10) répond lui-même aux lectures de sa ROM
  et sert, selon les adresses lues, d'autres morceaux de code (aide, jeux, terminal…) ; il parle au Z80 par les
  ports &FBD0 à &FBDF. L'émulateur reproduit ce que fait le programme du PIC (son source en Great Cow BASIC, firmware
  7g), avec ses tables (ressource `USIFAC2PIC`), et le module USB CH376 relié à son port série.
- **La ROM** : cocher la case met la ROM intégrée (« Default USIfAC II », *Intégrée ▾ > USIfAC II (7g)*) en 5 dans
  la liste des ROMs hautes, à la place de celle qui y est, sauf si une ROM USIfAC y est déjà ; la décocher l'enlève.
  Au démarrage : « USB Device Connected at 1Mbps » et « USIfAC II Enhanced (7g) ». La fin de la ROM (&FC00-&FFFD)
  est l'EEPROM du PIC (`|WROM`, `|LROM`), gardée avec ses réglages dans le dossier caché `.usifac` de la clé.
- **Clé USB** : un dossier du PC (`USIfAC USB` dans le dossier des réglages par défaut), activée dès le démarrage
  (comme `OUT &FBD1,92` sur la vraie carte). Les noms sont vus en 8.3 et en majuscules (un nom plus long devient
  « LONGNA~1.DSK »). En mode direct, `CAT`, `LOAD`, `RUN`, `SAVE` vont sur la clé ; `|CAT`, `|CD,"DOSSIER"` (`|CD`
  seul remonte, `|CDR` va à la racine), `|MD`, `|DEL`, `|DELD`, `|TYPE`, `|SIZE`, `|UCOPY`, `|MAN` aussi. `|DIS` revient
  aux disquettes. Sur un 464 (BASIC 1.0) : `a$="JEUX":|CD,@a$`.
- **Images DSK** : `|MG,"JEU.DSK"` (et `|MG2` à `|MG4`) choisit une image de la clé, `|FDC` active l'émulation du
  contrôleur de disquettes : l'image prend la place de la disquette du lecteur A (`CAT`, `RUN"`, `SAVE` : ce qui est
  écrit retourne dans le fichier de l'image). `|FDC` à nouveau (ou `|DIS`, *Réinitialiser*) remet la disquette
  d'avant. `|SMG` montre les 4 emplacements, `OUT &FBD1,70` à `73` en choisit un.
- **Bouton de changement de disquette** de la carte : touche Origine (*Entrées > Changer de disquette de la
  USIfAC II*, sur une machine avec la USIfAC II ; sinon Origine reste une touche du CPC). Chaque appui passe à
  l'image suivante parmi celles choisies par `|MG`, `|MG2`, `|MG3`, `|MG4` (après la 4, la 1 ; les emplacements
  vides sont sautés, comme sur la carte) ; avec `|FDC` actif, elle prend la place de la précédente dans le lecteur
  A. Un message montre le numéro et le nom de l'image.
- **ParaDOS** : `|DOS,2` puis `|464` : le CPC redémarre avec le ParaDOS de la carte et l'image en lecteur A (images
  ROMDOS D10 de 800 Ko par exemple) ; `|DOS,1` revient à AMSDOS. Les RSX de la carte reviennent au prochain
  *Réinitialiser*. Il faut une machine avec lecteur de disquette.
- **Instantanés** : `|SNA,"JEU.SNA"` (6128 : aussi les instantanés de 128 Ko). Comme sur la vraie carte, le code
  final est placé en &FFA6 : un instantané pris avec la ROM haute allumée (dans le BASIC par exemple) demande une
  autre adresse : `|SNA,"JEU.SNA",&9000`.
- **Gestionnaire de fichiers** de l'auteur (`file_manager.zip`, copié à la racine de la clé) : `RUN"FM`, répondre
  `N` à « Old board? » (la carte émulée a le firmware 7g).
- **Wi-Fi** : *Wi-Fi (ESP8266)* sous le dossier de la clé : *Aucun module Wi-Fi* (par défaut), *Celle du système*
  ou une carte réseau du PC, qui fait office de module ESP8266 branché sur la carte (firmware AT 1.7). Le module
  répond quand le port série n'est pas à la vitesse de la clé USB (1 Mbps, ou 9600 bps) : la vraie carte les
  distingue aussi par la vitesse. `|WF` (le `|WIFI` du guide) le configure : le point d'accès et le mot de passe sont
  acceptés tels quels (« Connect to Access point...ok »), puis la connexion à « host » et « port » est une vraie
  connexion TCP par la carte choisie, en mode transparent (ce qui est écrit en &FBD0 part, ce qui arrive se lit en
  &FBD0). Commandes AT : `AT`, `ATE0/1`, `AT+RST`, `AT+GMR`, `AT+CWMODE`, `AT+CWJAP`, `AT+CWQAP`, `AT+CWLAP`,
  `AT+CIFSR`, `AT+CIPMUX`, `AT+CIPMODE`, `AT+CIPSTART` (TCP, UDP), `AT+CIPSEND` (`=n` ou transparent, `+++` seul pour
  en sortir), `AT+CIPCLOSE`, `AT+CIPSTATUS`, `AT+CIPSERVER`, `AT+CIPDOMAIN`, `AT+PING` ; les données reçues arrivent
  en `+IPD,n:...` (ou `+IPD,id,n:...`), au débit du port série. `|USB` revient à la clé. Essai : `AT+CIPSTART` vers
  un serveur TCP local, `AT+CIPSEND=5` « HELLO », réponse reçue en `+IPD`.
- **Le reste** : `|HELP`, `|STAT`, les jeux intégrés `|GALA`, `|PACMAN`, `|KGOR`. Pas émulés : la liaison série avec
  un PC (`|EN`, `|2PC`, `|2CPC`, `|TER`…, y compris par le Wi-Fi : « Direct Mode 1 » de `|WF` attend l'utilitaire
  Windows de la carte), le module Bluetooth, et `|464` sur un 464 sans lecteur de disquette.
