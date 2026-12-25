Le projet `src/CapriceForever.Android` se compile avec Visual Studio : charge de travail « Développement .NET
Multi-platform App UI » (ou la charge « android » de `dotnet workload install android`), puis *Déployer* sur un
téléphone branché ou un émulateur. Android 7 ou plus récent, processeur 64 bits (ARM64, ou x64 pour l'émulateur
Android du PC).

Le projet vise la version de .NET du SDK installé (`net$(BundledNETCoreAppTargetFrameworkVersion)-android`), et non
.NET 10 comme le PC (la charge android de .NET 8, elle, n'est plus prise en charge : erreur NETSDK1202).
**Il faut le SDK .NET 11
ou plus récent** : à partir de .NET 11, le code tourne sur CoreCLR, le moteur du PC, et le Z80 va à pleine vitesse ;
avec .NET 10 et avant, c'est le moteur Mono, et l'émulation plafonne vers 30 % de la vitesse réelle, même compilée
d'avance (AOT, LLVM). Les réglages étant lus par réflexion (JSON), le code n'est pas élagué, donc pas précompilé
(ReadyToRun) : il est compilé au démarrage. CoreCLR n'existe pas en ARM 32 bits : les très vieux téléphones sont
exclus.

Pages mémoire de 16 Ko (téléphones récents, Android 15 et plus, exigé par Google Play) : le projet Android remplace
le SkiaSharp 2.88.9 d'Avalonia 11 par SkiaSharp 3.119.4 et HarfBuzzSharp 8.3.1.5, dont les bibliothèques natives
(`libSkiaSharp.so`, `libHarfBuzzSharp.so`) sont alignées sur 16 Ko ; elles marchent aussi sur les téléphones à pages
de 4 Ko (API 21 minimum : Android 7 reste le minimum de l'application). Le build signale par l'avertissement XA0141
toute bibliothèque qui ne le serait pas.

Pour publier :
```
packaging\android\build.cmd              .apk signé avec la clé de débogage de .NET, sans mot de passe
packaging\android\build.cmd signe        .apk signé avec la clé des publications (mot de passe demandé)
packaging\android\build.cmd aab          .apk et .aab (Google Play), signés avec cette clé
sh packaging/android/build.sh [signe|aab] (depuis Linux ou macOS)
```
Le script produit `dist/CapriceForever-<version>-android.apk`, un seul fichier pour tous les téléphones (ARM 64 bits,
et x64 pour l'émulateur Android du PC), à installer directement, plus son `LISEZMOI.txt`. Il lui faut la charge de travail android de .NET
(Visual Studio : « Développement .NET Multi-platform App UI », ou `dotnet workload install android`).
- **Signature** : sans argument, l'`.apk` est signé avec la clé de débogage que .NET crée sur chaque PC (comme les
  compilations de Visual Studio) : aucun mot de passe, pratique pour essayer ou pour soi. Avec `signe` ou `aab`, il
  l'est avec la clé des publications `packaging/android/capriceforever.keystore` : à sa première utilisation, le
  script la crée (avec `keytool`, fourni avec le JDK qu'installe Visual Studio) et demande deux fois son mot de passe ;
  ensuite, il vérifie le mot de passe avant de compiler et s'arrête s'il est faux (variable `CAPRICE_KEYSTORE_PASS` :
  le mot de passe sans le demander). Cette clé reste hors du dépôt (`.gitignore`) : il faut la sauvegarder avec son
  mot de passe. Android refuse de mettre à jour une application avec un `.apk` signé par une autre clé : une version
  signée avec la clé de débogage et une signée avec celle des publications ne se remplacent pas sur un téléphone
  (désinstaller d'abord). Pour diffuser, la clé des publications ; c'est aussi elle qu'enregistrera la vérification
  des développeurs de Google.
- **Numéro de version** : celui de l'application (`ApplicationDisplayVersion` du projet, 1.3), d'où le script
  tire le code de version d'Android, qui doit augmenter d'une publication à l'autre : 1.3 donne 10300, 1.3.2 donne
  10302. Il suffit donc de changer la version dans `CapriceForever.Android.csproj`.

Il n'y a pas de copie du code : le projet compile les fichiers de `CapriceForever.Desktop` avec le symbole
`MOBILE`, sauf ce qui n'existe que sur PC (`Program.cs`, `LinuxX11.cs`, le son OpenAL). Le son passe par
`AudioTrack` (`AndroidAudioOutput.cs`). Sur un téléphone il n'y a qu'une vue, pas de fenêtres : `Window` y désigne
`Mobile/MobileWindow.cs` (`GlobalUsings.cs`), qui garde les membres utilisés (`Title`, `Show`, `ShowDialog`,
`Close`, `Closing`...), si bien que les fenêtres de l'émulateur n'ont pas changé.

Particularités :
- **Plein écran** : au démarrage, l'écran du CPC occupe tout l'écran du téléphone (sans barre d'état ni de
  navigation, qui reviennent un instant en glissant depuis le bord).
- **Touche Retour** : affiche le menu et le clavier visuel du CPC ; un nouvel appui les cache. Deux
  appuis en moins d'une seconde quittent l'émulateur (avec la même proposition d'enregistrer une disquette
  modifiée que sur PC). Les touches ◀ et ▶ (*Machine > Afficher raccourcis pour voir le menu et le clavier*) font
  la même chose au doigt.
- **Barre d'état** : juste sous l'image du CPC (qui rapetisse en gardant ses proportions, l'ensemble centré), menu
  affiché ou non ; *Affichage > Voir la barre d'état* l'affiche ou la cache (le CPC reprend alors toute la place).
- **Fenêtres** (Débogueur Z80, Réglages, messages...) : elles s'ouvrent dans des onglets sous l'écran du CPC en
  portrait, à sa droite en paysage, à la place du clavier ; le clavier est le premier onglet, chaque fenêtre a son
  ✕ pour la fermer. Les fenêtres rouvertes au démarrage ne sortent pas du plein écran ; un message ou un point
  d'arrêt affiche le menu et les onglets.
- **Garder l'aspect ratio** : coché par défaut, comme sur PC. Décoché, l'écran du CPC prend toute la place,
  moins celle du menu et des onglets quand ils sont affichés.
- **Clavier visuel du CPC** : affiché par défaut (*Entrées > Afficher le clavier visuel du CPC*). En portrait aussi, le
  pavé f0 à f9 et les flèches sont sous le bloc principal (comme en paysage) : les touches sont plus grandes que si
  les trois blocs se partageaient la largeur du téléphone.
- **Clavier du téléphone** : le bouton *⌨ Clavier du téléphone*, en bas du clavier visuel, cache le clavier visuel
  (l'écran du CPC reprend sa place) et ouvre le clavier du téléphone, celui des messages. Ce que vous tapez va au CPC,
  un caractère après l'autre, dans la langue du CPC (un « é » tapé devient la bonne touche du CPC français, ou un
  « e » sur un CPC anglais) ; Retour arrière est DEL, Entrée est RETURN. Les suggestions, la correction et les
  majuscules automatiques du téléphone sont coupées. Le clavier du téléphone n'a pas les flèches, COPY, CTRL ni f0 à
  f9 : pour elles, réaffichez le clavier visuel (*Entrées > Afficher le clavier visuel du CPC*) ; il ne revient pas
  tout seul quand on ferme le clavier du téléphone.
- **Fichiers** : les boîtes d'ouverture sont celles d'Android (téléphone, carte SD, Google Drive...). L'émulateur
  travaille sur une copie dans son dossier, et ce que le CPC écrit (disquette modifiée, snapshot, enregistrement)
  est recopié dans le fichier choisi. Les disquettes insérées le sont à nouveau au démarrage suivant.
- **Mise en arrière-plan** (touche Accueil, appel) : le CPC se met en pause et reprend au retour.
- **Manettes** : celles du PC passent par SDL, absent d'Android ; le joystick tactile (*Entrées*) les remplace
  pour l'instant.
- Pas de *Plein écran* ni de *Voir le menu* dans *Affichage* (c'est la touche Retour), ni de choix de la sortie
  audio, ni d'ouverture du dossier des snapshots.

`tests/CapriceForever.MobileTest` compile le même code pour PC avec `MOBILE`, dans une fenêtre de la taille d'un
téléphone : il vérifie sans téléphone le plein écran, la touche Retour, les onglets en portrait et en paysage.
