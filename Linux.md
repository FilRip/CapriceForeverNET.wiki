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
