## Core RetroArch (libretro)

`src/CapriceForever.Libretro` : le moteur en core pour RetroArch, sans rien réécrire. NativeAOT compile le C# en une
bibliothèque native qui exporte les fonctions `retro_*` de l'API libretro (`LibretroCore.cs`) ; le runtime .NET est
dedans : un seul fichier, rien à installer sur la machine qui le reçoit (les ROMs aussi sont dedans : pas de BIOS
à fournir à RetroArch).

```
dotnet publish src/CapriceForever.Libretro -c Release -r win-x64      # capriceforever_libretro.dll
dotnet publish src/CapriceForever.Libretro -c Release -r linux-x64    # capriceforever_libretro.so
```

NativeAOT compile pour le système où il tourne (pas de version Windows depuis Linux, ni l'inverse). Sous Windows il
lui faut l'éditeur de liens de Visual Studio : charge de travail « Développement Desktop en C++ » (Visual Studio
2022 ou ses Build Tools) ; sous Linux, clang et zlib. Le fichier se trouve dans
`bin/Release/net10.0/<rid>/publish/` ; seul `capriceforever_libretro.dll` (ou `.so`) est à copier dans le dossier
`cores` de RetroArch (les fichiers `.pdb`/`.dbg` sont les symboles de débogage, `libSystem.IO.Ports.Native` n'est
pas utilisé par le core).

Le workflow GitHub *Libretro* (`.github/workflows/libretro.yml`, lancé à la main par *Actions > Libretro > Run
workflow*, ou par un tag `v*` qui met aussi les fichiers dans une release) compile le core sur les machines de
GitHub : Windows x64 (`.dll`), Linux x64 et arm64 (`.so`, Ubuntu 22.04 : glibc 2.35 ou plus récente), macOS
universel Apple Silicon et Intel (`.dylib`). Chacun dans un `.zip` avec le fichier `.info`.

`.gitlab-ci.yml` (à la racine) : un brouillon de recette pour le serveur de compilation de libretro
(git.libretro.com), à discuter avec l'équipe libretro pour que le core soit proposé par le *Online Updater* de
RetroArch. Le core ne se compile pas avec make comme les autres : chaque job installe le SDK .NET 10 et fait le
`dotnet publish`, sur une machine du système visé (Linux x64 et arm64, Windows x64, macOS universel ; les tags des
machines arm64, Windows et macOS sont à demander à l'équipe libretro).

Copier aussi `src/CapriceForever.Libretro/capriceforever_libretro.info` dans le dossier `info` de RetroArch : sans
lui, RetroArch croit que le core ne sait pas sauvegarder son état et refuse les sauvegardes d'état, le rembobinage
et le run-ahead (ou activer *Réglages > Cœurs > Ignorer les capacités de sauvegarde instantanée du cœur*). Si
RetroArch ne le prend pas en compte, supprimer `core_info.cache` dans ce même dossier `info` (il le refait).

Dans RetroArch : *Charger un core > Caprice Forever*, puis *Charger du contenu* (ou un `.zip` qui en contient un :
RetroArch le sort de l'archive). Le contenu démarre comme dans l'émulateur :
- **DSK** : dans le lecteur A, `RUN"` du programme trouvé sur la disquette (sinon `CAT`), après un reset ;
- **M3U** : une liste de disquettes (un fichier par ligne, chemin depuis le dossier de la liste, `fichier|nom` pour
  le nom montré, `#` pour un commentaire), pour les jeux sur plusieurs disquettes ou faces : la première démarre,
  *Disk Control* de RetroArch (menu rapide) éjecte, choisit une autre disquette de la liste, la met dans le
  lecteur, en ajoute (*Charger un nouveau disque*) ; RetroArch se souvient de la disquette en cours (fichier
  `.ldci`). Ce que le CPC écrit sur une disquette reste avec elle tant que RetroArch tourne, pas dans son fichier ;
- **SNA** : sur la machine du snapshot (464, 664, 6128, 464 ou 6128 Plus), ou sur le modèle des options ;
- **CPR** : un 6128 Plus (ou le Plus choisi dans les options) avec la cartouche ;
- **CDT** : dans le lecteur de cassettes, `|TAPE` (si le CPC a un lecteur de disquettes) puis `RUN"` avec PLAY
  enfoncé ;
- sans contenu (*Démarrer le core*) : le CPC en BASIC.

L'image fait 768 × 272 (la zone visible de l'émulateur, rapport d'aspect 1,41 : une ligne du CPC fait 2 pixels de
haut), à 50,08 images par seconde ; le son 62 500 Hz stéréo (celui de l'émulateur avec les périphériques
sonores). Les ROMs sont celles intégrées au Core (machines anglaises).
- **Clavier** : la touche du PC à l'endroit d'une touche du CPC (comme dans l'émulateur), le pavé numérique est
  celui du CPC, Alt gauche = COPY (la langue des options donne le clavier du CPC : AZERTY en français). Activer le *mode jeu* de RetroArch (touche Arrêt défil, *Game Focus*), sinon ses
  raccourcis prennent des touches.
- **Manettes** : les ports 1 et 2 de RetroArch sont les joysticks 0 et 1 du CPC (la croix, B = feu 1, A = feu 2 ;
  le joystick 1 partage les touches 6, 5, R, T, G, F du CPC). Chaque port est « Joystick » ou « Keyboard only »
  (*Contrôles > Port 1 > Type de périphérique*) : en « Keyboard only », la manette n'est pas lue, et les touches du
  PC que RetroArch donne à la manette (les flèches, X, Z…) ne sont plus que celles du CPC.
- **Sauvegardes d'état** (et le retour arrière, le run-ahead de RetroArch) : l'état exact de la machine (les blocs
  de mémoire du retour arrière de l'émulateur : RAM, Z80, CRTC, Gate Array, PSG, FDC, cassette, ASIC), avec un
  snapshot SNA du même moment : relu dans la même session, l'état exact ; après un redémarrage de RetroArch, le
  snapshot. Les disquettes elles-mêmes ne sont pas dans l'état.
- **Options du core** (*Menu rapide > Options du cœur*, en français si RetroArch est en français) :
  - *Machine* : modèle (Auto : 6128, la machine du snapshot, un 6128 Plus pour une cartouche ; 464, 464 + DDI-1,
    664, 6128, 464 Plus, 6128 Plus), langue et clavier (ROMs et clavier du CPC : anglais QWERTY, français AZERTY,
    espagnol ; Auto : la langue de RetroArch ; les touches du PC agissent au même endroit sur le clavier du CPC :
    avec un clavier AZERTY, choisir français), marque (Amstrad, Orion,
    Schneider... : le nom affiché au démarrage), mémoire (celle du modèle, 128 Ko, 320 Ko, 4 Mo), CRTC (type 0 à 4,
    CPC classiques), lecteur de disquettes rapide, PlayCity. Elles servent à la prochaine mise en route : un
    changement est appliqué par *Redémarrer* (le CPC est refait et le contenu relancé ; les disquettes gardent ce
    que le CPC a écrit) ou au prochain contenu ;
  - *Vidéo* : moniteur (couleur, vert, nuit) et luminosité, appliqués tout de suite ;
  - *Médias* : démarrage automatique des disquettes et cassettes (sans lui, la disquette est dans le lecteur, la
    cassette dans le lecteur avec PLAY enfoncé, et le CPC attend en BASIC).

Essayé : RetroArch 1.18 sous Linux (le core charge, DSK, ZIP, M3U avec son *Disk Control* étendu, BASIC sans
contenu) et un petit frontal libretro en C : clavier, son, changement de disquette d'une liste M3U (`CAT` montre
la deuxième), ports « Joystick » / « Keyboard only » (`JOY(0)`), état exact et état relu par le snapshot, SNA,
CPR (menu du 6128 Plus), CDT (1942 se charge), options (6128 et 464 français : la touche Q du PC donne A, 6128
Plus espagnol, 664 anglais pour l'espagnol, moniteur vert tout de suite, 464 Schneider après
*Redémarrer*, Gunfright sur 6128 Plus, 1942 sur 464, cartouche sur 464 Plus, options lues par RetroArch).
