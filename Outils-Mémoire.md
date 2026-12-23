Mémoire (*Outils > Mémoire*, fenêtre à part, redimensionnable) : des lignes d'octets et leur texte, lues 3 fois par
seconde, autant de lignes que la hauteur de la fenêtre en contient, avec une barre de défilement verticale sur les
64 Ko et une horizontale quand les lignes sont plus larges que la fenêtre. *Octets par ligne* (16 par défaut, de 1
à 64) et *Groupe* (8 par défaut : deux espaces entre les groupes ; 0 : pas de groupes) sont gardés dans les réglages.
La liste « Mémoire : » choisit ce qui est montré : la mémoire vue par le Z80 (« 0 - 64 »), un bloc de 64 Ko de la
RAM elle-même (6128, extensions, même pendant que le CPC tourne), la ROM basse ou une ROM haute présente (lecture
seule). *Aller* (une adresse, ou un nom : label du débogueur, entrée du firmware, `SCREEN`), *Écrire* un octet à
une adresse, double-clic sur un octet : saisie en hexadécimal, dans le texte : saisie de caractères (Tab : changer,
Entrée/Échap : terminer), molette et flèches pour défiler. Sous les octets : ce que contient l'adresse pointée par
la souris (label, entrée du firmware, variable du système, place de l'écran). Elle s'ouvre aussi par un clic droit
sur un registre du débogueur Z80 et par « Voir en mémoire » des autres fenêtres (Action Replay, explorateur
graphique).

*Rechercher* : un texte, ou des octets en hexadécimal (`C3 00 BB`, `??` pour n'importe quel octet), dans la mémoire
affichée et, avec *Inclure les ROM*, dans la ROM basse et les ROM supérieures présentes (la vue passe dans la ROM
où c'est trouvé). *Expression régulière* : la syntaxe .NET, en texte (`Ready|Bye`, `[A-Z]{4,}`) comme en hexadécimal
autour des octets (`3E (01|02) C9`, `CD .. BB`). *Respecter la casse* (texte), *Ignorer le bit 7* (les textes des
ROM finissent par leur dernier caractère + &80). *Suivant* / *Précédent* (Entrée / Maj+Entrée) repartent des
derniers octets trouvés et font le tour de la mémoire ; les octets trouvés sont colorés en vert.
