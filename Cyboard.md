**Cyboard** (github.com/salafek/cyboard-for-cpc : un clone du Symbiface II sans RAM ni ROM, avec un module Ethernet) :
*Réglages de la machine > Périphériques > Cyboard*, avec en dessous l'image de sa carte Compact Flash (*...* pour la
choisir, *Créer* pour en faire une de 128 ou 512 Mo, FAT32, dans le dossier `Cyboard` des réglages) et la carte
réseau du PC qui sert de réseau à son module. Ses périphériques sont sur les ports du Symbiface II :
- **la Compact Flash** (&FD06-&FD0F, en mode mémoire, IDE en LBA) : l'interface IDE de l'X-Mass, avec l'image
  choisie ; &FD06 rend le registre d'état (état alternatif). Le voyant d'accès de la barre d'état est celui de
  l'X-Mass ;
- **la souris PS/2** (&FD10) : la souris Symbiface II ; la souris du PC lui est donnée au démarrage de la machine
  (*Entrées > Souris comme souris Symbiface* se coche) quand aucun autre périphérique n'a la souris ;
- **l'horloge** (DS12887, &FD14 donnée, &FD15 registre) : celle du Symbiface II, toujours là avec la Cyboard ;
- **le module réseau** (W5100S, &FD20-&FD23) : celui de la Net4CPC (voir plus haut).

La Cyboard ne va ni avec l'X-Mass ni avec la Net4CPC (mêmes ports) : cocher l'une décoche les autres, et une machine
qui aurait les deux démarre avec la Cyboard seule (message). Sans image de Compact Flash, la carte fonctionne sans
carte (message au démarrage). Essayé depuis les ports (horloge à l'heure du PC, IDENTIFY de la Compact Flash, VERR =
&51 du W5100S) ; pas de SymbOS ici.
