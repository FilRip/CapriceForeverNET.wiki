Réglages : dans le dossier `CapriceForever.NET` de l'utilisateur (`C:\Users\<nom>\CapriceForever.NET` sous
Windows, `~/CapriceForever.NET` sous Linux et macOS) : `settings.json` (réglages, mixage, position et taille des
fenêtres) et `keyboard.json` (touches redéfinies). Les fichiers des premières versions (`%AppData%\CapriceForever`)
y sont recopiés au premier démarrage. Les disquettes (A et B) et la cassette insérées à la fermeture sont remises au
démarrage suivant : seul leur chemin est gardé (`DiskA`, `DiskB`, `Tape`, avec `archive.zip|fichier` pour une
archive), les images sont relues dans leurs fichiers ; un fichier qui n'est plus là (déplacé, clé USB retirée) est
signalé et laissé de côté. Chaque fenêtre (principale, débogueur, composants, Disquette, Poke, Mixage,
clavier, test des manettes, configuration, préférences) revient à sa position et à sa taille ; une fenêtre fermée
agrandie se rouvre agrandie, avec sa taille normale gardée ; une position hors des écrans du moment (écran
débranché) n'est pas reprise, la fenêtre est alors centrée sur l'écran principal.

Les fenêtres d'outils ouvertes au moment de quitter sont rouvertes au démarrage suivant, chacune à sa place, une
fois la machine lancée. La liste est gardée dans `OpenWindows` de `settings.json`. Elle comprend :
- le débogueur et les fenêtres des composants ;
- Disquette, Fichiers, Explorateur graphique, Éditeur d'entrées/sorties, Opérations Albireo ;
- la sortie de l'imprimante, Mixage, Poke, Action Replay, Scripts, Contenu de la cassette ;
- Redéfinir les touches.

Les boîtes de dialogue (réglages, préférences, vitesse, conversion de cassette, test des manettes) ne sont pas
rouvertes. Le clavier reste à la fenêtre principale. Avec `/HideAll` sur la ligne de commande, l'émulateur démarre
sans elles, et elles reviendront au démarrage suivant.

Machines : *Machine > Modèle / profil* propose les modèles intégrés et les profils `.ini` de Caprice Forever,
dans le sous-menu *Profils de Caprice Forever (dossier Settings)*. Les 18 profils de Caprice Forever (464 et 6128
UK, FR, SP, le 464 avec ou sans DDI-1 et 64 Ko, les 464 Plus et 6128 Plus) sont fournis dans le dossier `Settings`
à côté du programme (`src/CapriceForever.Desktop/Settings`, copié à la compilation) : c'est le dossier des profils
par défaut. Un autre se choisit dans *Fichier > Préférences* (*Dossier des profils (Settings)* ; *Par défaut* y
revient). Sans dossier `Settings` à côté du programme (Android, iOS), c'est celui voisin du dossier `Roms` choisi
dans les préférences, comme dans l'original (pour `...\Caprice Forever\Roms`, `...\Caprice Forever\Settings`). *Machine > Réglages de la machine* (F4) : modèle, marque (Amstrad, Schneider, Orion…), type de CRTC
0 à 4, lecteur de disquette, extensions mémoire, ROM basse et ROMs hautes. Les profils s'ouvrent et
s'enregistrent au format `.ini` d'origine (les clés non gérées sont conservées).

CPC+ : 464 Plus et 6128 Plus (UK, FR, SP) avec l'ASIC (4096 couleurs, sprites matériels, DMA sonore,
défilement fin). Le système (BASIC, AMSDOS, Burnin' Rubber) est dans la cartouche.

Les trois cartouches système (anglaise, française, espagnole) sont **intégrées** à `CapriceForever.Core.dll`
(`Resources/Roms/CPC_PLUS_UK.cpr`, `_FR`, `_SP`). Elles portent les noms « Default CPC+ UK », « Default CPC+ FR »
et « Default CPC+ SP », comme « Default BASIC » pour les ROMs, et ne demandent aucun fichier. Chaque CPC+
démarre par défaut sur celle de sa langue. On les choisit à deux endroits :
- dans *Machine > Réglages de la machine*, ligne *Cartouche* : « Défaut » donne la cartouche de la langue du
  modèle, « Intégrée ▾ » propose les trois ;
- par *Cartouche > Cartouche système du CPC+* : *Français*, *Anglais* ou *Espagnol*, qui donnent aussi un CPC+ de
  cette langue (pour le clavier), ou `CPC_PLUS.CPR` du dossier des ROMs comme dans l'original.

Un profil qui nomme `CPC_PLUS.CPR` utilise ce fichier s'il est dans le dossier des ROMs, sinon la cartouche
intégrée de la langue du modèle. *Cartouche > Insérer* (ou glisser un `.cpr` sur la fenêtre) passe la machine en
CPC+ de la même langue et démarre la cartouche. *Cartouche > Éjecter* enlève la cartouche insérée (par le menu, un
glisser-déposer ou `|CTR` de la carte M4) : le CPC+ redémarre sur la cartouche système de sa langue (grisé quand la
machine n'est pas un CPC+ ou qu'elle est déjà sur sa cartouche système). Les profils `.ini` « PLUS » d'origine sont reconnus ; si leur
cartouche (`Cartridges\...`) est absente, la cartouche système intégrée de leur langue est utilisée (un message le
signale).
Les snapshots CPC+ (bloc `CPC+`) se chargent et s'enregistrent ; ils gardent la cartouche en cours.

## Fichiers récents

Chaque menu garde ses 10 derniers fichiers, le dernier utilisé en premier :
**Disquettes > Lecteur A > Fichiers récents**, **Disquettes > Lecteur B > Fichiers récents**,
**Cassette > Fichiers récents**, **Cartouche > Fichiers récents** et **Fichier > Snapshots récents**.
Un clic insère le fichier (ou charge le snapshot), sans le lancer. Le chemin complet s'affiche en infobulle.
Un fichier qui n'existe plus est retiré de la liste. **Vider la liste** efface la liste du menu.
Les listes sont gardées dans les paramètres de l'utilisateur (`settings.json`).
