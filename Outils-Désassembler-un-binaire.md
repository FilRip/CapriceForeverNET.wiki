Désassembler un binaire (*Outils > Désassembler un binaire...*) : trois boutons, *Désassembler un fichier du lecteur
A*, *... du lecteur B* (le catalogue s'affiche à gauche : nom, extension, taille ; un clic sur un fichier le
désassemble) et *Désassembler un fichier de l'ordinateur...* (sélecteur de fichiers). L'en-tête AMSDOS est reconnu
tout seul (somme de contrôle des octets 0 à 66) et n'est pas désassemblé ; ses adresses de début (octets 21-22) et
d'exécution (octets 26-27) sont mises en commentaire en première ligne (`; Début : &C000   Exécution : &C000`). Le
champ *Adresse de début* permet de redésassembler à partir d'une autre adresse, utile pour un fichier sans en-tête
(désassemblé à partir de &0000 par défaut). L'adresse d'exécution est repérée par une ligne de commentaire ; une
instruction coupée par la fin du fichier est donnée en `db`. Format des lignes : celui du débogueur (adresse,
octets, instruction). *Enregistrer...* écrit le texte dans un fichier (`.asm` proposé).
