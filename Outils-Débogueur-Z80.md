Débogueur Z80 (*Outils > Débogueur Z80*) : désassemblage (désassembleur de l'original) qui suit PC,
registres et indicateurs (modifiables), pile, mémoire telle que la voit le Z80 (lecture, écriture d'octets),
points d'arrêt en exécution, lecture ou écriture (liés à la ROM présente à l'adresse), pas à pas (F7),
pas par-dessus les CALL/RST/DJNZ/LDIR (F8), exécution jusqu'au curseur (F4), point d'arrêt sur la ligne (F9,
ou double-clic pendant l'exécution), continuer/pause (F5), attendre le prochain VBL (F6 : exécution jusqu'au
début de la synchro verticale du CRTC, l'écran montre l'image dessinée jusque-là). Les points d'arrêt sont
conservés lors d'un changement de machine. Dans le désassemblage, les flèches haut/bas font défiler au-delà de la
page, Page précédente/suivante affichent la page d'avant/d'après.
Liste « Mémoire : » en haut à droite : les blocs de 64 Ko de la RAM (« 0 - 64 » sur un 464, « 0 - 64 » et
« 64 - 128 » sur un 6128, plus avec une extension de RAM). « 0 - 64 » est la mémoire vue par le Z80 ; les autres
blocs montrent la RAM elle-même (désassemblage, mémoire, écriture d'octets et assembleur), au choix seulement en
pause : la liste revient à « 0 - 64 » dès que le Z80 tourne (continuer, pas à pas...), puisqu'il ne peut pas
exécuter de code dans les autres blocs. Pas de PC ni de points d'arrêt dans les autres blocs.

La même liste propose aussi les ROMs, pour les déboguer : « ROM basse » et chaque ROM haute présente, nommée d'après
son en-tête (« ROM 0 : BASIC », « ROM 7 : CPM ROM »...). Ces vues sont en lecture seule ; un point d'arrêt posé dans
une ROM lui est attaché : il n'arrête le Z80 que si cette ROM est connectée à ce moment-là (un point d'arrêt en &0038
de la ROM basse ne s'arrête pas quand la RAM est visible à cette adresse).
- Clic droit sur une ligne du désassemblage : pose ou enlève un point d'arrêt (comme F9).
- Double-clic sur un point d'arrêt de la liste des points d'arrêt : le désassemblage va à son adresse (avec
  quelques lignes au-dessus), dans la ROM concernée si elle n'est pas connectée ; pour un point d'arrêt en lecture
  ou en écriture, la mémoire va aussi à l'adresse. Seule la vue change : ni le PC ni les registres ne bougent, et
  *Suivre le PC* se décoche.
- Recocher *Suivre le PC* ramène tout de suite le désassemblage à l'endroit où le Z80 est arrêté.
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
