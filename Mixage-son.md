Mixage (*Son > Mixage...*) : une barre de volume par source, de 0 à 200 % (100 % = niveau d'origine), appliquée tout
de suite et gardée : Speaker (le PSG, donc aussi le DMA du CPC+ et les bips), Lecteur (bruits du lecteur de disquette),
Cassette (le son du chargement), Speech (Techni-Musique, dk'tronics, SSA-1), Digiblaster et PlayCity.
L'amplification générale du menu Son s'applique en plus.

En haut de la fenêtre Mixage, la liste *Sortie audio* propose les sorties du système : haut-parleurs, casque,
écran HDMI…
- **D'où vient la liste** : c'est OpenAL Soft qui la fournit (`alcGetString`, `ALC_ALL_DEVICES_SPECIFIER`). Sous
  Linux, ce sont les sorties de PulseAudio ou de PipeWire, ou les cartes ALSA.
- **Sélection** : la sortie en service est choisie à l'ouverture. *Sortie par défaut du système* suit le réglage du
  système.
- **Changement** : il est immédiat, l'émulation et le volume continuent.
- **Mémorisation** : le choix est gardé (`AudioDevice` dans `settings.json`). Une sortie qui n'existe plus au
  démarrage (casque débranché) est remplacée par celle par défaut et marquée « (absent) » dans la liste.
