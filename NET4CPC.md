**Net4CPC** (carte Ethernet de salafek, aussi présente sur la Cyboard) : *Réglages de la machine > Périphériques >
Net4CPC*, avec en dessous la carte réseau du PC qui lui sert de réseau. Pas de ROM : la carte est un WIZnet W5100S
en mode bus parallèle indirect, que pilotent SymbOS (démon `netd-n4c`) et les utilitaires KCNet sous CP/M (NCFG,
PING, NTIME, CPMNET...).
- **Les ports** : &FD20 MR (registre de mode), &FD21/&FD22 adresse dans la puce (haut, bas), &FD23 donnée ; avec
  MR.AI l'adresse avance à chaque accès et reboucle à la fin du tampon TX ou RX d'un socket.
- **La puce** : registres communs (VERR = &51, lien Ethernet actif), 4 sockets, 8 Ko de mémoire d'émission et 8 Ko
  de réception (2 Ko par socket au départ, RMSR/TMSR et Sn_RXBUF_SIZE/Sn_TXBUF_SIZE), interruptions (IR, Sn_IR,
  effacées en écrivant 1), reset par MR.RST et par le reset du CPC.
- **Le réseau** passe par celui du PC (comme la M4 et la USIfAC II), pas par un TAP : chaque socket TCP ou UDP du
  CPC est une socket du PC sur la carte choisie. TCP : connexion sortante (CONNECT), attente d'une connexion
  (LISTEN : le PC et le réseau local peuvent se connecter au port du CPC), fermeture par l'autre côté
  (CLOSE_WAIT), DISCON, CLOSE. UDP : avec l'en-tête de 8 octets du W5100S en réception, diffusion (broadcast).
- **Ce que le W5100S fait sur le fil** est fait par l'émulateur : le DHCP (requêtes vers le port 67) reçoit une
  réponse de l'émulateur avec l'adresse, le masque, la passerelle et le DNS de la carte du PC (l'adresse du CPC est
  celle du PC : les connexions partent de là) ; le ping (socket IPRAW ICMP, commande PING sans socket) passe par le
  ping du PC ; l'ARP sans socket répond tout de suite. Un CPC configuré avec une adresse fixe (NCFG) marche aussi :
  les sockets partent toujours de la carte du PC.
- **Pas émulé** : MACRAW (trames Ethernet brutes, acceptées mais rien n'est envoyé), PPPoE, le réveil par le
  réseau (WOL).
- Essayé sans logiciel du CPC (pas de disque SymbOS ni de CP/M ici) : registres, DHCP, TCP dans les deux sens,
  UDP, ping, depuis les ports &FD20-&FD23 comme un pilote, et en BASIC (`OUT &FD20,3:OUT &FD21,0:OUT &FD22,&80:
  PRINT HEX$(INP(&FD23))` affiche 51).
