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
