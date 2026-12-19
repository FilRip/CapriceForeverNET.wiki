Sessions (*Fichier > Enregistrer une session (.snr)* / *Rejouer une session (.snr)*), format « CPC Sessions » de
Caprice Forever : l'enregistrement prend un snapshot puis note, image par image, chaque touche et chaque mouvement de
joystick (clavier, manettes, frappe automatique, Cheats Mode) ; la lecture remet la machine du snapshot, ses
disquettes, et rejoue exactement la partie (le clavier est ignoré pendant la lecture). Les disquettes sont cherchées
à leur place d'origine, sinon par leur nom dans le dossier de la session. Un bouton dans la barre d'état (● ou ▶ SNR
avec la durée) arrête l'enregistrement ou la lecture. Non enregistrés : souris, pistolets et cassette.

Sessions SNR 2 (*Fichier > Enregistrer / Rejouer une session SNR 2 (.snr2)*), format propre à Caprice Forever .NET,
qui se rejoue seul sur n'importe quel PC : en plus de ce que contient un SNR, le fichier garde la machine (modèle,
CRTC, mémoire, périphériques) avec toutes ses ROMs et sa cartouche, toute la RAM et l'état fin du Z80, du CRTC, du
Gate Array, du PPI, du PSG et de l'ASIC, les disquettes telles qu'elles sont en mémoire (modifications non
enregistrées comprises), la cassette avec sa position, la souris ou le pistolet branché ; puis, image par image, en
plus du clavier : disquettes et cassettes insérées, éjectées, protégées, lecture / arrêt / rembobinage de la
cassette, reset, bouton de la Multiface 2, souris et pistolets, et les changements faits avec les outils (Poke,
registres du débogueur, assembleur, registres du CRTC, encres, couleurs de l'ASIC). Les écritures du CPC sur les
disquettes se refont à l'identique pendant la lecture. Le fichier est compressé. Si la machine change pendant un
enregistrement (modèle, snapshot...), la session est écrite avec ce qui a été enregistré.
