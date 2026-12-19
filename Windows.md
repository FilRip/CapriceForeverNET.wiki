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
