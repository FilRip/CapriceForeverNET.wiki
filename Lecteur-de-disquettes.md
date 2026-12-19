Fichiers : disquettes `.dsk`, `.ipf` et `.raw` (lecteurs A et B, enregistrement des modifications), cassettes `.cdt`, `.tzx`,
`.csw` et `.wav`, snapshots `.sna` (chargement et enregistrement). Un fichier glissé sur la fenêtre est
chargé et lancé automatiquement (`RUN"` détecté sur la disquette, `|TAPE` + `RUN"` pour une cassette).
Archives `.zip` : acceptées partout (ouvrir et lancer, glisser-déposer, menus des lecteurs, cassette,
snapshot, cartouche). Un seul fichier compatible est inséré directement ; s'il y en a plusieurs, une
fenêtre demande lequel insérer. L'archive n'est jamais modifiée : une disquette d'archive modifiée par le CPC
s'enregistre dans un nouveau fichier `.dsk` (proposé à côté de l'archive).

Disquettes IPF (SPS/CAPS) et RAW (CT Raw de KryoFlux) : converties en DSK étendu au chargement par le
décodeur de l'original (portage de `TIPFContainer`/`TRAWContainer`, sans la DLL CAPS) : secteurs faibles, GAP3
particuliers et erreurs de CRC conservés. L'image d'origine n'est jamais réécrite (enregistrement en `.dsk`).
`tests/tools/mkipf.py` et `mkraw.py` fabriquent des images de test à partir d'un DSK.
