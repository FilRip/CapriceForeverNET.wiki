## Organisation

```
CapriceForever.sln
src/CapriceForever.Core/          Moteur (bibliothèque .NET 10, aucune dépendance)
    Generated/                    Code C traduit automatiquement (ne pas modifier à la main)
    Runtime/                      Fonctions de support (mémoire, maths, champs de bits)
    Host/CpcMachine.cs            Pilotage du moteur (portage des parties moteur de TEmulator.cpp)
    Imaging/PngWriter.cs          Captures d'écran PNG
    Localization/Lang.cs          Langues de l'interface (fichiers languages/*.ini)
    Net/NetLink.cs                Jeu à deux en réseau : la liaison TCP, l'échange des touches image par image
    Host/CpcMachine.Rewind.cs     Retour arrière : l'état de chaque image, en différences avec la précédente
    Languages/                    fr.ini, en.ini, de.ini, es.ini : tous les textes de l'application
    Symbols/                      firmware.txt, system_variables.txt : les symboles de l'assistant du débogueur
src/CapriceForever.Desktop/       Application de bureau Avalonia (Windows, Linux, macOS)
    Views/MainWindow              Fenêtre principale, menus, clavier
    Views/CpcScreen.cs            Affichage de l'écran du CPC
    Emulation/EmulatorRunner.cs   Boucle d'émulation à 50 images/s (thread dédié)
    Audio/OpenALAudioOutput.cs    Son via OpenAL Soft (comme l'original)
    Input/KeyboardMapper.cs       Clavier PC -> matrice clavier du CPC (par position)
    Mobile/MobileWindow.cs        Android, iOS : les fenêtres deviennent des onglets de la vue principale
    AppTheme.cs                   Thème de l'interface : ses 4 couleurs, les fichiers du dossier Themes
    Updater.cs                    Mise à jour automatique depuis les releases de GitHub (Windows, Linux)
src/CapriceForever.Android/       Version Android (même code que le bureau, compilé avec MOBILE)
src/CapriceForever.iOS/           Version iOS, iPhone et iPad (même code, compilé avec MOBILE, en code natif)
tests/CapriceForever.BootTest/    Test de démarrage, de saisie clavier et ZEXDOC/ZEXALL
tests/CapriceForever.UiTest/      Test de l'interface sans écran (capture de la fenêtre)
tests/CapriceForever.MobileTest/  Test de la version téléphone sur PC (vue unique, onglets, touche Retour)
tests/CapriceForever.NetTest/     Test du jeu en réseau : deux émulateurs reliés, identiques image après image
tools/                            Traducteur C -> C# et scripts de régénération
tools/i18n/                       Recherche des textes restés dans le code (scan.py) et outils de leur passage aux .ini
tools/PackLinux/, PackWindows/    Assemblage des archives (.tar.gz Linux, .zip Windows)
packaging/linux/                  Version Linux : scripts de compilation, d'installation, menu, icônes
packaging/windows/                Version Windows redistribuable (x64, ARM64) : script de compilation
packaging/macos/                  Version macOS : paquet .app, Info.plist, icône, image disque .dmg
packaging/android/                Version Android : script de compilation et de signature du .apk
packaging/ios/                    Version iOS : script de compilation du .ipa (sur Mac), installation
.github/workflows/macos.yml       Compilation de la version macOS (arm64, x64) par GitHub
.github/workflows/ios.yml         Compilation de la version iOS par GitHub (.ipa)
```

### Options de compilation (important)

Les options (`AMSTRAD_PLUS`, `CRTC_ENGINE_V2`, `CRTC_PATCH_3`…) étaient définies dans les fichiers
`Options\*.options.h` et `Patches\*.patches.h` du projet d'origine, absents de la copie disponible.
Hypothèse retenue dans `tools/defines.txt` : toutes les fonctions et tous les correctifs activés, sauf :

- les options que l'auteur désactivait explicitement dans la version 2019 (`CapriceForEveryone`, où elles
  étaient encore écrites dans `Native_CPC.h` et `Native_CPCExecute.c`) : `ENABLE_TAPE_FORCE_PAUSES`, `USE_TAPE_SPEED_ADJUST`, `TAPE_CYCLE_COUNT_FLOAT`, `TMPI_SPEECH_FLOAT_MODE` ;
- exception : `CRTC_PATCH_3`, désactivé en 2019, est **activé** : le code CPC+ de la version 26.10
  (CRTC 3, `PATCH_PLUS_*`) utilise `raster_max`, qui n'est tenu à jour qu'avec ce correctif ; sans lui
  l'écran du CRTC 3 reste vide ;
- `FDC_PATCH_11` : il utilise une constante inexistante (`STA_ND`) et ne compile pas ;
- `DEBUG_VDU_CONSTANTS` : activé en 2019, mais il remplace des constantes CRTC par des valeurs réglables
  depuis l'interface ; sans elles l'image est cassée (à réactiver avec l'écran de réglage correspondant) ;
- les options de débogage, de test et de compatibilité (`_TESTU`, `_TRACE`, `CAPRICE_4_2_ENGINE`,
  `Z80_ORIGINAL_TIMINGS`, `PSG_AY_3_8910`, etc.).

Si les dossiers `Options` et `Patches` sont retrouvés, il suffira d'ajuster `defines.txt` et de régénérer.

## Lancer l'émulateur

```
dotnet run -c Release --project src/CapriceForever.Desktop
```

Versions : celle de l'application (propriétés de `CapriceForever.exe`, `<Version>` de
`src/CapriceForever.Desktop/CapriceForever.Desktop.csproj`) et celle du moteur (propriétés de
`CapriceForever.Core.dll`, `<Version>` de `src/CapriceForever.Core/CapriceForever.Core.csproj`), indépendantes, toutes
deux en 2.1 ; *Aide > À propos* affiche les deux.

Les ROMs standard sont **intégrées** à l'application, comme dans l'original (ressources `ROMCPC464_FR`,
`ROMCPC6128_SP`, `ROMAMSDOS`… copiées de `CapriceForEveryone\Resources\Amstrad ROMs`) : « Default OS »,
« Default BASIC », « Default AMSDOS » et « Default Silicon Disc 1.3 » ne demandent aucun fichier. Deux ROMs
d'extension sont aussi intégrées (ressources `ROMM4`, `ROMPARADOS12` et `ROMUSIFAC2`, proposées par *Intégrée ▾* des
ROMs hautes) : « Default M4 Board » (ROM de la carte M4, v2.0.6), « Default ParaDOS 1.2 » et « Default USIfAC II »
(ROM de la carte USIfAC II, firmware 7g). Cocher *Silicon Disc 256 Ko* dans
les réglages met sa ROM intégrée dans le premier emplacement libre (1 à 15, sauf 7) si elle n'y est pas ; le décocher
l'enlève (comme pour Speech dk'tronics).
Le dossier `Roms` sert aux autres ROMs d'extension (Utopia, Protext…) ; il est cherché à côté de

## Compiler et tester

Prérequis : SDK .NET 10 (ou plus récent). Le programme démarre avec le runtime .NET 10, ou à défaut avec un
runtime plus récent (.NET 11...) : `RollForward` vaut `Major` dans `CapriceForever.Desktop.csproj`.

```
dotnet build -c Release
dotnet run -c Release --project tests/CapriceForever.BootTest -- <dossier Roms> 150 boot.png
dotnet run -c Release --project tests/CapriceForever.BootTest -- <dossier Roms> 150 basic.png "PRINT 2+2\n"
dotnet run -c Release --project tests/CapriceForever.BootTest -- <dossier Roms> 10 x.png zex:zexdoc.com
```

Arguments : dossier des ROMs (`OS6128.ROM`, `BASIC1-1.ROM`, `AMSDOS.ROM`), nombre d'images à émuler,
fichier PNG de capture, puis éventuellement un texte à taper (`\n` = touche Return) ou `zex:<fichier .com>`
pour lancer le test d'instructions Z80 ZEXDOC/ZEXALL (long : de l'ordre d'une heure).
Variable `CPC_PROFILE=<fichier .ini>` : démarre la machine décrite par un profil de Caprice Forever.

## Version Windows redistribuable

```
packaging\windows\build.cmd                 (x64 et ARM64 ; ou : build.cmd win-x64, build.cmd win-arm64)
```
Le script produit `dist/CapriceForever-<version>-win-x64.zip` pour les PC Intel/AMD sous Windows 10 et 11, et
`dist/CapriceForever-<version>-win-arm64.zip` pour les PC ARM sous Windows 11 (Snapdragon, Surface Pro X...).
Chaque archive est autonome, sans .NET à installer (environ 43 Mo). Elle contient `CapriceForever.exe` et ses
bibliothèques, ainsi que `LISEZMOI.txt` (installation, ouverture des fichiers par double-clic, SmartScreen, ligne de
commande) et la licence. L'archive est assemblée par `tools/PackWindows`. On peut aussi la produire depuis Linux
(`sh packaging/windows/build.sh`), mais l'exe n'a alors ni icône ni numéro de version dans ses propriétés : le SDK
.NET ne sait les écrire que sous Windows.

## Version macOS (GitHub)

Le workflow `.github/workflows/macos.yml` fabrique la version macOS sur un Mac de GitHub. On le lance de deux
façons :
- à la main, dans l'onglet *Actions > macOS > Run workflow* : les `.dmg` sont ensuite dans les *Artifacts* de
  l'exécution ;
- en poussant une étiquette de version (`git tag v1.0` puis `git push origin v1.0`) : les `.dmg` sont aussi
  publiés dans la *Release* GitHub du même nom.

Il produit `CapriceForever-<version>-osx-arm64.dmg` (Mac à puce Apple, M1 à M4) et `...-osx-x64.dmg` (Mac Intel),
pour macOS 12 ou plus récent. Chaque `.dmg` contient l'application « Caprice Forever .NET », à glisser sur le
dossier Applications, avec le lien vers ce dossier, un `LISEZMOI.txt` et la licence. Comme sous Windows et Linux,
.NET est inclus. Le workflow vérifie aussi que le programme démarre et reste lancé 10 s.

Le travail est fait par `packaging/macos/build.sh`, utilisable aussi sur un Mac :
- il assemble le paquet `.app` (`Info.plist`, icône `CapriceForever.icns`) ;
- il signe l'application « ad hoc », signature qu'exigent les Mac à puce Apple ;
- il crée l'image disque avec `hdiutil`.

L'application n'est pas signée par un développeur Apple identifié. Au premier lancement, macOS la bloque : il
faut passer par *Réglages Système > Confidentialité et sécurité > Ouvrir quand même*, ou taper
`xattr -cr "/Applications/Caprice Forever .NET.app"` (expliqué dans `LISEZMOI.txt`).

Les `.dsk`, `.cdt`, `.sna` et `.cpr` s'ouvrent par double-clic dans le Finder ou en les déposant sur l'icône du
Dock. macOS transmet ces fichiers par un événement, pas par la ligne de commande : `App.axaml.cs` les reçoit et
`MainWindow.OpenFromSystem` les charge une fois la machine démarrée.

## Version Linux

```
packaging\linux\build.cmd                 (depuis Windows)
sh packaging/linux/build.sh               (depuis Linux)
```
Ces scripts produisent `dist/CapriceForever-<version>-linux-x64.tar.gz` et `...-linux-arm64.tar.gz` (Raspberry Pi
4/5 et autres machines ARM 64 bits). On peut n'en demander qu'une : `build.cmd linux-x64`. Chaque archive est
autonome, sans .NET à installer (environ 40 Mo). L'archive est assemblée par `tools/PackLinux`, qui donne aux
programmes et aux scripts leurs droits d'exécution Linux, même quand elle est faite sous Windows. Elle contient :
- `app/` : le programme ;
- `capriceforever` : lancement sans installation, par exemple `./capriceforever jeu.dsk` ;
- `install.sh` : installe pour soi dans `~/.local`, ou pour tous les utilisateurs avec `sudo ./install.sh --system`
  (dans `/opt/capriceforever`). Il ajoute le menu des applications (Jeux), l'icône, la commande `capriceforever` et
  l'ouverture des `.dsk`, `.cdt`, `.sna` et `.cpr` par double-clic ;
- `uninstall.sh` : désinstalle, en gardant les réglages ;
- `LISEZMOI.txt` : mode d'emploi.

Particularités sous Linux :
- **Ligne de commande** : `-Turbo` et `--Turbo` valent `/Turbo`. Un argument qui est un fichier ou un dossier
  existant, comme `/home/moi/jeu.dsk`, reste un fichier. Une commande BASIC avec guillemets se met entre
  apostrophes : `'/Command=RUN"DISC'`.
- **Chemins venus de Windows** : les ROMs, cartouches et fichiers cités dans un profil `.ini` ou un script
  (`Roms\Utopia.rom`, `disques\jeu.dsk`) sont trouvés sans tenir compte de la casse ni des `\`. Un chemin
  `C:\...` est cherché par son seul nom de fichier dans le dossier des ROMs.
- **Boîtes d'ouverture de fichiers** : celles de GTK 3 ou du portail du bureau. Les filtres acceptent les
  extensions en majuscules (`JEU.DSK`).
- **Presse-papiers** : *Copier l'image* donne un PNG que GIMP, LibreOffice, etc. savent coller. Les atomes X11 du
  presse-papiers sont créés au démarrage (`LinuxX11.cs`), pour que la copie marche aussi dans une session X où
  l'émulateur tourne seul, sur une borne par exemple.
- **Son** : OpenAL Soft (fourni), qui passe par PulseAudio, PipeWire ou ALSA.
- **Manettes** : SDL2 (fourni).
- **Wayland** : le programme passe par XWayland.
