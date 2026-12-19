*Fichier > Langue* : français, anglais, allemand ou espagnol, changée tout de suite (les menus, la barre d'état et
les fenêtres d'outils ouvertes, qui sont refermées et rouvertes dans la nouvelle langue) et retenue dans les
réglages. Au premier lancement, c'est la langue du système si elle existe, sinon l'anglais.

Tous les textes de l'application (menus, fenêtres, messages, et ceux du moteur : erreurs, descriptions des circuits
et des blocs de cassette...) sont dans des fichiers `languages/<code>.ini` à côté du programme, un par langue :
`fr.ini`, `en.ini`, `de.ini`, `es.ini`. Le code n'en contient plus : il les demande par leur clé,
`Lang.T("Main.File")` ou `Lang.F("Main.QuickSave", slot, nom)` pour un texte avec des valeurs ({0}, {1}...),
et `{v:Tr Menu.File}` dans le XAML. Format :

```
[Language]
Name=English                   nom montré dans Fichier > Langue
[Texts]
Menu.File=_File                clé=texte ; _ devant la lettre de l'accès clavier (Alt+F)
Main.QuickSave2=Quick save {0}: {1}
```
`\n` est un retour à la ligne ; les espaces au début et à la fin d'un texte comptent. Pour ajouter une langue :
copier `en.ini` sous un autre nom (`it.ini`, `nl.ini`...), traduire les textes et le nom ; elle apparaît dans le
menu au lancement suivant. Une clé absente d'un fichier est prise dans le français. Les fichiers sont aussi intégrés
à `CapriceForever.Core.dll` (Android, iOS, ou dossier `languages` supprimé) ; ceux du dossier les remplacent.
Les sources sont dans `src/CapriceForever.Core/Languages`, copiés à côté du programme à la compilation.
Les fichiers langues pour allemand et espagnol ont été générés par une IA. Si vous avez des suggestions, vue des erreurs, n'hésitez pas à me le signaler, merci.

`python3 tools/i18n/scan.py` liste les textes en français qui resteraient dans le code.
