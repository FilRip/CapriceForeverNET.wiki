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
- **Module série** (sous le dossier de la clé) : *Aucun* (par défaut), *Wi-Fi (ESP8266)* ou *Bluetooth (HC-05)*,
  branché sur le port série de la carte à côté de la clé USB. Il répond quand le port série n'est pas à la vitesse
  de la clé USB (1 Mbps, ou 9600 bps) : la vraie carte les distingue aussi par la vitesse. Comme sur la vraie carte,
  un programme qui change la vitesse du port alors que la clé est active (mode direct) peut rester bloqué à la fin
  (la fermeture du fichier attend la clé) : `OUT &FBD1,8` coupe d'abord la clé (`|USB` la remet).
- **Wi-Fi** : la carte réseau choisie (*Celle du système* ou une carte du PC) fait office de module ESP8266
  (firmware AT 1.7). `|WF` (le `|WIFI` du guide) le configure : le point d'accès et le mot de passe sont
  acceptés tels quels (« Connect to Access point...ok »), puis la connexion à « host » et « port » est une vraie
  connexion TCP par la carte choisie, en mode transparent (ce qui est écrit en &FBD0 part, ce qui arrive se lit en
  &FBD0). Commandes AT : `AT`, `ATE0/1`, `AT+RST`, `AT+GMR`, `AT+CWMODE`, `AT+CWJAP`, `AT+CWQAP`, `AT+CWLAP`,
  `AT+CIFSR`, `AT+CIPMUX`, `AT+CIPMODE`, `AT+CIPSTART` (TCP, UDP), `AT+CIPSEND` (`=n` ou transparent, `+++` seul pour
  en sortir), `AT+CIPCLOSE`, `AT+CIPSTATUS`, `AT+CIPSERVER`, `AT+CIPDOMAIN`, `AT+PING` ; les données reçues arrivent
  en `+IPD,n:...` (ou `+IPD,id,n:...`), au débit du port série. `|USB` revient à la clé. Essai : `AT+CIPSTART` vers
  un serveur TCP local, `AT+CIPSEND=5` « HELLO », réponse reçue en `+IPD`.
- **Bluetooth** : une liaison série sans fil, transparente : ce que le CPC écrit en &FBD0 part vers l'appareil relié,
  ce qu'il envoie arrive dans le tampon de réception. *Relié à* :
  - *Un port série du PC* (`COM3`, `/dev/ttyUSB0`…) : un vrai port, un port virtuel (com0com sous Windows : à
    l'autre bout l'utilitaire Windows de la carte, `|EN`, `|2PC`, `|2CPC`, ou un terminal), ou le port d'un PC
    appairé à un vrai HC-05. Il est ouvert à la vitesse du port série de la carte (`|SET`, `OUT &FBD1,10` à `23`)
    et rouvert s'il disparaît. Les ports du PC sont listés sous la liste.
  - *Se connecter à (hôte:port)* : une connexion TCP, refaite toutes les 2 secondes tant qu'elle n'est pas établie ;
  - *Attendre une connexion (port)* : le module attend une connexion TCP sur ce port (deux Caprice Forever reliés :
    l'un attend, l'autre s'y connecte).

  Sans liaison (port non ouvert, pas de connexion), le module répond à ses commandes AT (`AT`, `AT+VERSION?`,
  `AT+NAME`, `AT+UART`, `AT+ROLE`…), comme un vrai HC-05 en mode AT. Essais : « PING FROM CPC » reçu par un
  programme du PC et « REPLY FROM PC » affiché par le CPC, par TCP (dans les deux sens) et par un port série
  virtuel (socat).
- **Le reste** : `|HELP`, `|STAT`, les jeux intégrés `|GALA`, `|PACMAN`, `|KGOR`. La liaison avec l'utilitaire
  Windows de la carte (`|EN`, `|2PC`, `|2CPC`…) passe par le Bluetooth relié à un port série (virtuel) du PC, ou
  par le Wi-Fi (`|WF` se connecte au serveur TCP de l'utilitaire, « Direct Mode 1 ») ; pas essayée ici (pas de
  Windows). Pas émulé : `|464` sur un 464 sans lecteur de disquette.
