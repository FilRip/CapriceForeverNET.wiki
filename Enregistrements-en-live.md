Enregistrement du son (*Son > Enregistrer le son dans un fichier WAV*) : tout ce que l'émulateur envoie à la carte
son (PSG, DMA du CPC+, bips, Techni-Musique, PlayCity, Digiblaster), en WAV 16 bits stéréo, avec l'amplification
choisie. La fréquence se choisit avant : celle d'origine du son de l'émulateur (62 500 Hz) ou 44 100 Hz (qualité CD,
conversion par interpolation sinc à 32 points qui coupe proprement les aigus au-dessus de 20 kHz). Le son est enregistré même quand il est coupé (Ctrl+F12) ou sans
carte son ; pas pendant la vitesse maximale (turbo). Pendant l'enregistrement, un bouton ■ REC dans la barre d'état
(avec la durée) l'arrête à tout moment ; fermer l'application termine aussi le fichier proprement.

Enregistrement vidéo (*Fichier > Enregistrer une vidéo...*), image et son, sous Windows, Linux et macOS :
- `.avi` : intégré, rien à installer. Images en Motion JPEG (qualité 90) et son PCM 16 bits stéréo à 48 000 Hz, dans
  un AVI OpenDML (AVI 2.0, sans limite de taille : segments de 1 Go avec leurs index), lu par VLC, les lecteurs de
  Windows, ffmpeg et les logiciels de montage. Environ 4 Mo par seconde ;
- `.mp4` : H.264 + AAC, beaucoup plus compact, proposé quand ffmpeg est installé (dans le PATH, ou à côté de
  l'émulateur). Les images vont à ffmpeg par un tube, le son dans un WAV temporaire, les deux sont réunis à l'arrêt.
Une image par image du CPC (50 par seconde) avec le son qui lui correspond, quelle que soit la vitesse de
l'émulateur : une vidéo enregistrée en turbo (ou avec le chargement rapide) se lit à la vitesse réelle du CPC, avec
son son. Les lignes du CPC sont doublées (768 x 544, la forme de l'écran du moniteur). Le son est celui de
l'émulateur avec l'amplification choisie, même coupé. Pause et points d'arrêt du débogueur : rien n'est enregistré
pendant ce temps. Un bouton ■ VIDÉO dans la barre d'état (avec la durée) arrête l'enregistrement ; fermer
l'application termine aussi la vidéo.
