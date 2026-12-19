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
