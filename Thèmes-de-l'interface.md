Thème de l'interface (*Fichier > Préférences*, ajout par rapport à l'original) : quatre couleurs, le fond des
fenêtres, les menus et boutons (avec la barre d'état), le texte, et l'accent (cases à cocher, boutons radio,
sélections). Chaque couleur a sa case *Couleur accent* : elle prend la couleur d'accent de l'utilisateur (celle de
Windows ou du système, suivie quand elle change ; vide dans le fichier). Un clic sur une couleur ouvre
un choix : les 27 couleurs du CPC, rouge / vert / bleu ou `#RRGGBB`. Les couleurs changent tout de suite dans
toutes les fenêtres (Annuler revient aux précédentes) ; l'écran du CPC garde toujours ses propres couleurs.
Les thèmes sont les fichiers `.ini` du dossier `Themes` à côté de l'exe (dans le dossier des réglages sur
Android et iOS) : *Enregistrer sous* y ajoute le thème, la liste permet d'en choisir un, *Recharger* relit la
liste et le fichier du thème choisi (modifié à la main par exemple). Le thème `Defaut` (les couleurs d'origine)
est toujours là et ne peut pas être remplacé. Le thème choisi et ses couleurs sont retenus dans les préférences.
Le thème a aussi les 6 couleurs du désassemblage du débogueur Z80 (*Couleurs du désassemblage*) : labels (ambre
`#FFC857`), commentaires de l'utilisateur (vert `#7EE787`), commentaires automatiques (gris bleu `#8A9BB0`),
adresses (bleu clair `#79C0FF`), octets (gris `#8B8B8B`) et instructions (blanc `#F0F0F0`) ; clés `DasmLabel`,
`DasmComment`, `DasmAuto`, `DasmAddress`, `DasmBytes`, `DasmInstruction` du fichier (absentes : ces couleurs).
Les repères du désassemblage gardent leurs couleurs : point d'arrêt ● en rouge, PC ▶ en jaune.

```ini
[Theme]
Background=#000080
Controls=#0000FF
Text=#FFFF80
Accent=
```
