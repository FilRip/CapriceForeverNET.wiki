Périphériques (*Machine > Réglages de la machine*, F4, et profils `.ini`) :
- **Multiface 2** : bouton STOP rouge = F10 (*Entrées > Bouton STOP du Multiface 2*). ROM intégrée
  (identique à `multface.rom`) ou fichier au choix ; la RAM du Multiface est conservée au reset.
  Bouton RESET (*Entrées > Bouton RESET du Multiface 2*, absent de l'original) : réinitialise le CPC en gardant
  la mémoire du Multiface, qui revient à son état de mise sous tension.
- **Le Hacker / Hackit** (Duchet Computers, Siren Software) : une ROM d'avant-plan, un interrupteur et un bouton
  rouge qui réinitialise le CPC. Allumé, sa ROM répond comme ROM haute 0 à la place du BASIC : au reset, le CPC
  démarre sur Le Hacker, et la mémoire (qu'un reset n'efface pas) contient encore le programme qui tournait, à
  examiner, modifier ou sauver. *Réglages de la machine > Le Hacker / Hackit*, avec le fichier de sa ROM (elle n'est
  pas fournie avec l'émulateur). Le bouton rouge est la touche Fin (*Entrées > Bouton rouge du Hacker*, sur un
  téléphone) : il allume Le Hacker et réinitialise le CPC en gardant sa mémoire. *Réinitialiser* (F5) l'éteint : le
  BASIC revient. Sa commande BASIC fonctionne (elle prend la ROM 1, où, sans ROM, répond le BASIC du CPC).
- **Carte M4** (Duke, www.spinpoint.org) : carte d'extension avec une carte micro SD et le Wi-Fi. Voir *Carte M4*
  plus bas.
- **USIfAC II** (ikonsgr) : carte d'extension avec une clé USB et l'émulation de disquettes. Voir *USIfAC II* plus
  bas.
- **Net4CPC** (salafek) : carte Ethernet (WIZnet W5100S). Voir *Net4CPC* plus bas.
- **Cyboard** (salafek) : un Symbiface II sans RAM ni ROM, avec un module Ethernet. Voir *Cyboard* plus bas.
- **Techni-Musique** (synthétiseur vocal TMPI, MEA 8000) : la voix est mélangée au son du CPC, échantillon par
  échantillon. Test : disquette de démonstration, `RUN"DEMO"` (horloge parlante toutes les 10 secondes).
- **PlayCity** : deux puces AY supplémentaires (ports &F8xx/&F9xx), en stéréo, plus son CTC.
- **Digiblaster** : convertisseur 8 bits sur le port imprimante (&EFxx).
- **Speech dk'tronics** et **Speech Amstrad SSA-1** (synthétiseurs vocaux à puce SP0256-AL2, clés `.ini` d'origine
  `DKTronicsSpeech` et `SSA1`) : un seul à la fois, cocher l'un décoche l'autre. Absents des sources de Caprice
  Forever, ils viennent de JavaCPC (Markus Hohmann, `jemu.core.device.speech`) : un enregistrement WAV par allophone
  (64), un jeu de sons par interface (`Resources/Speech/SSA1` et `Resources/Speech/DKTronics`, intégrés à la DLL).
  Le CPC écrit le numéro de l'allophone (0 à 63) sur le port et y lit l'état de la puce :
  dk'tronics en &FBFE (bit 7 = LRQ : 1 occupé, 0 prêt) ; SSA-1 en &FBEE, aussi &FAEE (seuls A10, A4 et A0 décodés ;
  bit 7 = SBY : 1 silence, 0 parle ; bit 6 = LRQ). La puce a un tampon d'un allophone : celui écrit pendant qu'elle
  parle attend (LRQ = 1) et passe à la fin du précédent ; la durée de chaque allophone est celle de son
  enregistrement, comptée en cycles du Z80 (les programmes qui attendent LRQ marchent à toute vitesse). Les
  allophones sont joués à la suite, mélangés au son du CPC (volume Speech du mixage).
  La ROM de la dk'tronics (`DKSPEECH.ROM`, « SPEECH ROM 1.1 » : `|SAY`, `|SPEAK`, `|SPON`, `|SPOF`...) est intégrée
  à la DLL (`Default DK'Tronics Speech`, bouton *Intégrée* des ROMs hautes). Cocher *Speech dk'tronics* la place
  dans le premier emplacement libre (1 à 15, sauf 7) si elle n'y est pas ; le décocher (ou cocher la SSA-1)
  l'enlève de la liste (ainsi qu'un fichier `DKSPEECH...`). Exemple : `10 |SPON` / `20 |SAY,"HELLO"` /
  `30 |SPOF`. La SSA-1 n'a pas de ROM : son pilote se charge depuis sa cassette ou sa disquette (`RUN"SSA1"`).

Stockage (*Réglages de la machine*, section *Stockage*, et clés `.ini` d'origine `XMEM`, `XMEMBoot`, `XMEM_SST`,
`XMass`, `Albireo`, `XMemROM`, `XMassFilename`, `SharedDirectory`). Un fichier ou un dossier donné par son seul nom
est rangé dans le dossier des réglages : `X-Mem/`, `X-Mass/`, et `Share/` par défaut pour l'Albireo.

**X-Mem** : 512 Ko de flash, soit 32 ROMs, plus 512 Ko de RAM (576 Ko au total).
- **ROMs** : toutes les ROMs hautes sauf la 7 (AMSDOS) sont prises dans la flash.
- **Démarrer sur la X-Mem** : le système vient de la page 7 de la flash et le BASIC de la page 0.
- **Le fichier** :
  - *Créer* fait une flash vierge (512 Ko à &FF, `New X-Mem.xmem`) ;
  - quand le CPC programme la flash, elle est réenregistrée dans son fichier deux secondes après la dernière
    écriture, ainsi qu'au reset et à l'arrêt de la machine ;
  - un fichier absent désactive la X-Mem, avec un message.
- **Winbond ou SST** : les deux fabricants de la puce flash montée sur les cartes. Les logiciels qui écrivent la
  flash ne la programment pas de la même façon ; l'émulation suit celle choisie, et c'est aussi l'identifiant que
  la puce renvoie.

**X-Mass** : interface IDE (ports &FD08 à &FD0F) avec un disque de 128 ou 512 Mo, sous forme de fichier image.
- **Créer** : fait une image de la taille choisie, déjà formatée comme une carte préparée sur un PC (table de
  partitions, une partition FAT32 à 1 Mo du début). `fsck.fat` la trouve correcte.
- **Accès depuis le PC** : on peut y copier des fichiers, par exemple avec `mtools` : `mcopy -i image.xmass@@1M`.
- **Géométrie** : celle que renvoie la commande IDENTIFY est déduite de la taille : 500 cylindres × 16 têtes
  × 32 secteurs pour 128 Mo, 1015 × 16 × 63 pour 512 Mo.
- **Barre d'état** : « X-Mass ▶ » en lecture, « X-Mass ● » en écriture.
- **Logiciel** : le CPC a besoin d'un pilote pour la X-Mass, par exemple UniDOS avec son module FatFs.
  Montage essayé : UniDOS en ROM 7, `fatfs-p1.rom` en 8 (au-dessus d'UniDOS et en dessous de 16), `fatfs-p2.rom`
  en 9, `fatfs-ft.rom` en 10. Le disque est alors le lecteur `IDE:` (« SymbifaceII/X-Mass hard disk ») :
  `LOAD"IDE:"`, `CAT`, `RUN`, `SAVE`. Après ces opérations, `fsck.fat` trouve toujours l'image correcte.

**Albireo** (puce USB CH376, ports &FE80 et suivants) : la carte microSD est un dossier du PC.
- **Utilisation** : avec UniDOS en ROM 7 et son module `albireo.rom` dans un autre emplacement (UniTools en plus si
  l'on veut), le dossier est le lecteur `SD:` du CPC :
  - `LOAD"SD:"` puis `CAT`, `RUN"JEU"`, `SAVE"PROG"` ;
  - `|REN`, `|ERA` ;
  - les sous-dossiers : `LOAD"SD:JEUX"`.
  
  UniDOS y range aussi sa mémoire de réglages (`!UNIDOS!.NVM`).
- **Différences avec l'original** :
  - les noms sont trouvés sans tenir compte de la casse, ce qui est nécessaire sous Linux et macOS ;
  - les noms trop longs pour le CPC lui sont présentés en 8.3 (`UNNOMD~1.TXT`) et restent utilisables ;
  - le CPC ne peut pas sortir du dossier partagé ;
  - `BYTE_LOCATE` &FFFFFFFF va à la fin du fichier.
- **Port USB** : il n'est pas émulé, comme dans l'original. UniDOS l'interroge régulièrement et reçoit « pas de
  périphérique ».
- **Outils > Opérations Albireo** : suit les opérations du CPC sur le dossier (ouverture, lecture, écriture,
  liste, effacement…), avec leur résultat. Le bouton *Suivi actif* met le suivi en pause, et *Tout afficher*
  montre aussi chaque commande et chaque octet échangés.
