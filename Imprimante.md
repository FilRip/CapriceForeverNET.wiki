Imprimante (*Imprimante > Rediriger la sortie...*, case à cocher) : tout ce que le CPC envoie à l'imprimante (port
Centronics &EFxx : `PRINT #8,"Hello world!"`, `LIST #8`, les programmes qui impriment) est écrit dans un fichier
texte choisi au moment de cocher (créé, ou remplacé). Les caractères arrivent tels que le CPC les envoie (7 bits,
lignes terminées par CR LF) et le fichier est vidé à chaque image : on peut le lire pendant que le CPC imprime.
Un nouveau clic décoche et ferme le fichier ; le chemin est rappelé dans le menu. La redirection suit les
changements de machine. Sans redirection (ni fenêtre de sortie ouverte), l'imprimante ne retient rien et ne
bloque pas les programmes.
*Imprimante > Voir la sortie...* : une fenêtre montre le texte imprimé depuis le lancement de l'émulateur, au fur
et à mesure (même sans redirection : l'imprimante est en ligne tant que la fenêtre est ouverte). Par défaut une
dizaine de lignes de 80 caractères, sur fond blanc ; le texte s'agrandit avec la fenêtre, avec des barres de
défilement verticale et horizontale (les lignes ne sont pas coupées). « Copier tout » et « Effacer ». Comme une
vraie imprimante, le CPC envoie environ 100 caractères par seconde.
