Une application iOS (iPhone, iPad, iOS 15 ou plus récent) ne se compile que sur un Mac, avec Xcode : c'est GitHub
qui la fait, sur ses Mac, avec `.github/workflows/ios.yml` (comme la version macOS). *Actions > iOS > Run
workflow* : le fichier `CapriceForever-ios-<version>-nonsignee.ipa` est dans les *Artifacts* de l'exécution ; un tag
`v*` le met aussi dans la *Release* du même nom. Sur un Mac : `packaging/ios/build.sh` (SDK .NET 11, Xcode,
`dotnet workload install ios`).

Apple n'installe que des applications signées. Sans compte développeur payant, le `.ipa` est signé à son
installation, depuis un PC Windows, par Sideloadly (ou AltStore) avec un identifiant Apple : l'application dure
alors 7 jours, puis se réinstalle (réglages gardés). Avec un compte payant (un an), GitHub peut la signer lui-même :
secrets `IOS_CERTIFICATE_P12`, `IOS_CERTIFICATE_PASSWORD`, `IOS_PROVISIONING_PROFILE`. Le détail est dans
`packaging/ios/LISEZMOI.txt`.

Comme pour Android, le projet `src/CapriceForever.iOS` compile les fichiers de `CapriceForever.Desktop` avec
`MOBILE` (vue unique, fenêtres en onglets). Ce qui lui est propre :
- **Code natif** : iOS interdit le code fabriqué à l'exécution (pas de JIT) ; l'application est compilée en code
  natif (NativeAOT), l'émulation tourne à pleine vitesse. Les fichiers JSON (réglages, clavier) sont donc lus par
  du code écrit à la compilation (`AppJson.cs`, `CoreJson.cs`), sur toutes les plateformes (mêmes fichiers).
- **Son** : une file audio d'iOS (`IOSAudioOutput.cs`), entendue même avec le bouton silencieux.
- **Pas de touche Retour** : les touches ◀ et ▶ sont toujours là ; *Affichage > Voir le menu* (ou F1 au clavier
  d'un iPad) cache ou affiche aussi le menu et le clavier. Pas de *Fichier > Quitter* (une application iOS ne se
  quitte pas elle-même) : le CPC se met en pause quand l'application n'est plus au premier plan.
- **Écran** : sans barre d'état, l'écran du CPC tenu hors de l'encoche et des coins arrondis.
- **Fichiers** : ouverture par le sélecteur de l'app Fichiers (copie de travail comme sur Android). Ce que
  l'émulateur enregistre va dans le dossier Documents de l'application, visible dans l'app Fichiers (*Sur mon
  iPhone > Caprice Forever*) : la boîte « Enregistrer » d'iOS n'exporte qu'une copie, que l'émulateur ne pourrait
  plus écrire. Un `.dsk`, `.cdt`, `.sna`, `.cpr`... touché dans l'app Fichiers s'ouvre dans l'émulateur.
- **Manettes** : pas de SDL sur iOS ; le joystick tactile les remplace. Les touches d'un clavier branché sur un iPad
  sont celles du CPC.
