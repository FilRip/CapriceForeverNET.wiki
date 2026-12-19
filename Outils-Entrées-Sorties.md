Éditeur d'entrées/sorties (*Outils > Éditeur d'entrées/sorties*, « Input/Output decoder » de l'original) : ce que fait
un OUT ou un IN sur le CPC. Le port (A15 à A0) et la valeur (D7 à D0) se choisissent bit par bit (bouton enfoncé =
bit à 1) ou en hexadécimal. En dessous, les circuits choisis par les lignes d'adresse à 0 et l'opération, d'après
l'état actuel de la machine : Gate Array (stylo, couleur et INK, ROM, mode, configuration de RAM), CRTC (registre
choisi et sa valeur), choix de la ROM haute, imprimante, PPI (PSG, ligne du clavier, cassette, port B...),
contrôleur de disquette, extension 4 Mo, X-Mass, Albireo, Multiface 2. Pour un IN, la valeur est lue sur le port
(sauf la donnée du contrôleur de disquette, que la lecture changerait). « Instruction à PC » reprend le IN ou le
OUT à l'adresse de PC (avec la valeur du registre) ; « Suivre PC » le fait à chaque image, et la fenêtre le fait
toute seule en pause, à chaque pas du débogueur.
