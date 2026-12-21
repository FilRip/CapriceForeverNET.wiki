Ligne de commande : un fichier (ou un dossier) en argument est chargé dans une machine neuve (les disquettes et la
cassette de la session précédente ne sont alors pas remises) :
```
CapriceForever jeu.dsk        (aussi .ipf, .raw : dans le lecteur A)
CapriceForever jeu.cdt        (aussi .tzx, .csw, .wav : dans le lecteur de cassette)
CapriceForever partie.sna     (le snapshot ; .cpr : la cartouche ; .zip : le fichier choisi dans l'archive)
CapriceForever programme.bin  (aussi .bas ou un fichier sans extension : exécuté comme depuis une disquette)
CapriceForever MonDossier     (tous les fichiers du dossier sur une disquette, lancée)
```
Un `.bin`, un `.bas` ou un fichier sans extension est copié sur une disquette DATA neuve (nom AMSDOS tiré du nom du
fichier : 8 lettres ou chiffres, en majuscules ; extension BIN, BAS ou aucune), enregistrée dans le dossier
temporaire (`CapriceForever\NOM.dsk`) et mise dans le lecteur A ; la machine est réinitialisée puis `RUN"NOM.BIN`
est tapé. Avec un en-tête AMSDOS (binaire, BASIC), il est chargé à ses adresses ; sans en-tête, AMSDOS le lit
comme un fichier ASCII (programme BASIC enregistré avec `,A`). Pour un dossier, tous ses fichiers (pas ses
sous-dossiers) vont sur la disquette (noms AMSDOS tirés de leurs noms, un chiffre au bout en cas de doublon), lancée
comme une disquette ordinaire (le programme trouvé par le démarrage automatique de l'original, sinon CAT) ; s'ils
dépassent 178 Ko ou 64 entrées (une disquette DATA), la disquette est une ROMDOS D10 (796 Ko, 128 entrées), sans
question (il faut alors la ROM ParaDOS ou ROMDOS à la place d'AMSDOS pour la lire) ; au-delà, rien n'est fait (un
message le dit). Il faut une machine avec lecteur de disquette.

Les paramètres du Caprice Forever d'origine sont aussi reconnus (majuscules ou minuscules indifférentes ; une
valeur avec des espaces se met entre guillemets, `""` dans les guillemets donnant un `"`) :
```
CapriceForever /DriveA="C:\Jeux\Gunfright.dsk" /Turbo /KeyboardAsJoystick
CapriceForever /NewDiskData /ImportFile=monprog.bin /Command="RUN""MONPROG.BIN"
```
| Paramètre | Effet |
|---|---|
| `/DriveA=fichier` | disquette dans le lecteur A, lancée (démarrage automatique) |
| `/DriveB=fichier` | disquette dans le lecteur B |
| `/Tape=fichier` | cassette insérée, lancée (`RUN"` puis lecture) |
| `/SNA=fichier` | snapshot chargé |
| `/Cartridge=fichier` | cartouche CPC+ (.cpr) |
| `/Settings=fichier` | réglages de la machine lus dans ce fichier (`.ini` de l'original ou `settings.json`) ; les réglages ne sont alors pas réenregistrés |
| `/Script=fichier` | script lancé (comme *Cheats Mode > Scripts*) |
| `/Command=texte` | texte tapé au clavier une fois le BASIC prêt, suivi de Entrée |
| `/NewDiskData` | disquette DATA vierge (`NEWDISK.dsk`, dossier temporaire) dans le lecteur A |
| `/ImportFile=fichier` | fichier copié sur la disquette du lecteur A (en-tête AMSDOS gardé) |
| `/ImportFileNoHeader=fichier` | idem, en-tête AMSDOS retiré |
| `/Turbo` | vitesse maximale |
| `/KeyboardAsJoystick` | clavier en manette |
| `/Minimized`, `/Fullscreen`, `/Windowed` | fenêtre réduite, plein écran ou fenêtrée |
| `/Quiet` | aucun message en fenêtre : ils vont dans la barre d'état |
| `/NoSettingsUpdate` | les réglages ne sont pas enregistrés à la fermeture |
| `/HideAll` | démarre sans rouvrir les fenêtres d'outils de la session précédente (leur liste est gardée pour le démarrage suivant) |
| `/HideMenu` | démarre sans la barre de menus ; F1 (*Affichage > Voir le menu*) l'affiche (absent de l'original) |

L'ordre est celui de l'original : cartouche, disquette A (ou `/NewDiskData`), disquette B, fichier importé,
cassette, snapshot, commande, script, puis manette, turbo et fenêtre. Avec `/Command`, la disquette A et la
cassette ne sont pas lancées automatiquement (c'est la commande qui le fait). Les disquettes et la cassette non
données sont remises depuis la session précédente, comme dans l'original. `/Symbols` n'est pas pris en charge ; un
paramètre inconnu est signalé.
