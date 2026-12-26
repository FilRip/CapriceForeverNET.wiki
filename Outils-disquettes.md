Disquette (*Outils > Disquette*) : le contenu des disquettes, secteur par secteur. Boutons Lecteur A: et Lecteur B:,
informations sur la disquette (fichier, DSK standard ou étendu, pistes et faces, format Data / Système / IBM ou non
standard avec le nombre et la taille des secteurs, pistes irrégulières, protection, modifiée ou non), liste des pistes
(avec la face et le nombre de secteurs), liste des secteurs de la piste dans leur ordre sur la piste (ID, position,
taille), ID C H R N, ST1 et ST2 du secteur (CRC, données effacées, secteurs faibles), puis ses octets en lignes de 16
avec leur texte. Comme dans la fenêtre Mémoire, un double-clic sur un octet ou sur son texte passe en saisie
(hexadécimal ou texte, Tab change de colonne, flèches, Page précédente/suivante, Entrée ou Échap termine) : la
disquette devient modifiée comme si le CPC l'avait écrite (à enregistrer avec le menu du lecteur), et la
modification est gardée dans une session SNR 2. La fenêtre est rafraîchie 4 fois par seconde : les écritures du CPC
s'y voient tout de suite.

Sélection et copie, comme dans un éditeur de texte : un clic sélectionne un octet, glisser une plage, Maj+clic va de
l'octet de départ jusqu'au clic, Ctrl+clic ajoute une autre plage (ou retire un octet déjà sélectionné), Maj+flèches
étend la sélection au clavier, Ctrl+A sélectionne tout le secteur, Échap l'annule. Ctrl+C ou un clic droit
(*Copier*) met la sélection dans le presse-papiers : les valeurs en hexadécimal (`5A 4F 52`) si la sélection a été
faite dans la colonne hexadécimale, le texte si elle a été faite dans la colonne texte ; une ligne par plage.
Coller : Ctrl+V ou clic droit (*Coller*). Le presse-papiers est lu en hexadécimal (`C3 00 BE`, `C300BE`, `&C3,&00`,
`0xC3`, sur une ou plusieurs lignes) si le curseur est dans la colonne hexadécimale, comme du texte dans la colonne
texte. Il est collé à l'octet en saisie, sinon au premier octet sélectionné ou au dernier octet cliqué. Une question
demande comment : *Insérer* ajoute les octets à cet endroit et décale ceux qui suivent (le secteur garde sa taille :
ses derniers octets sont perdus) ; *Remplacer* remplace autant d'octets que le presse-papiers en contient, à partir
de cet endroit, sans rien décaler. Les octets collés sont sélectionnés, et la disquette devient modifiée.
Supprimer : Suppr ou clic droit (*Supprimer*), après confirmation, retire les octets sélectionnés (une ou plusieurs
plages) ; ceux qui suivent sont décalés vers le début et, le secteur gardant sa taille, il est complété à la fin par
autant d'octets &00.

Boutons *Désassembler* et *Lire le BASIC* (à droite de l'ID du secteur) : le contenu du secteur s'ouvre dans une
nouvelle fenêtre, en texte non modifiable qu'on sélectionne et copie (Ctrl+C, Ctrl+A, clic droit, ou bouton
*Tout copier*), avec les couleurs du thème (Fichier > Préférences : adresses, octets, instructions, commentaires ;
en BASIC, numéros de ligne, mots du BASIC, chaînes et REM). Si le secteur commence par un en-tête AMSDOS (somme de
contrôle juste), l'en-tête n'est pas désassemblé et donne l'adresse de début, le type et l'adresse d'exécution ; si
c'est le premier secteur d'un fichier du catalogue, la case *Tout le fichier* (cochée) prend le fichier entier,
décochée ce secteur seulement. *Désassembler* : adresse de début modifiable, et la même case *Activer l'assistant*
(avec *Paramètres de l'assistant*) que dans le débogueur, les octets étant placés dans la mémoire du CPC (restarts
du firmware, variables système, écran, matériel). *Lire le BASIC* : les lignes du programme comme LIST les
afficherait ; un BASIC protégé (`SAVE "x",P`, chiffré sur la disquette) est déchiffré comme dans le Débogueur
BASIC ; un fichier qui n'est pas du BASIC ou des octets qui ne ressemblent pas à un programme sont signalés, et une
dernière ligne qui continue dans le secteur suivant est indiquée.

Case *Ordre physique* (décochée par défaut) : cochée, les secteurs sont listés dans leur ordre sur la piste ;
décochée, triés par ID. Des boutons `<` et `>` de part et d'autre des listes passent à la piste ou au secteur
d'avant ou d'après ; ceux des secteurs passent d'une piste à l'autre et sautent les pistes non formatées.
Bouton Rechercher (en haut à droite, ou Ctrl+F) : texte ou octets en hexadécimal (`C3 00 BE`, `C300BE`, `&C3,&00`,
`??` pour n'importe quel octet), en texte sans tenir compte des majuscules sauf si « Respecter la casse » est coché
(le bit 7 est ignoré, comme dans l'affichage : les noms du catalogue sont trouvés même avec leurs attributs).
Suivant / Précédent (Entrée, Maj+Entrée, F3, Maj+F3) parcourent toute la disquette dans l'ordre logique des données
(piste par piste, face 0 puis 1, secteurs par ID croissant), ce qui trouve aussi un texte à cheval sur deux secteurs
qui se suivent dans un fichier ; la recherche repart du début (ou de la fin) quand elle arrive au bout. Le résultat
est sélectionné et surligné dans les octets.
