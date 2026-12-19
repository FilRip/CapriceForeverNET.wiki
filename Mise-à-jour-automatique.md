## Mises à jour

*Aide > Vérifier les mises à jour* (Windows et Linux ; sur macOS l'application est un paquet signé, et Android et
iOS passeront par leurs magasins) regarde la dernière release de GitHub (son tag `vX.Y`, par l'API de GitHub, ou à
défaut par la redirection de `releases/latest`) et la compare à la version en cours. Si elle est plus récente, il
propose de l'installer : le paquet de ce système est celui dont le nom contient `win` ou `linux` et `x64` ou `arm`
(`.zip` pour Windows, `.tar.gz` pour Linux, comme les donnent `packaging/windows` et `packaging/linux` : à garder
pour les releases). Il est téléchargé, décompressé, et ses fichiers remplacent ceux du dossier de l'émulateur : un
fichier en cours d'utilisation ne peut pas être écrasé mais peut être renommé, chaque ancien fichier devient donc
`nom.old-update` (effacé au démarrage suivant), et en cas d'erreur tout est remis comme avant. Les autres fichiers
du dossier (`Snap`, thèmes ajoutés...) restent. L'émulateur se ferme ensuite comme par *Fichier > Quitter*
(disquettes modifiées, réglages) et redémarre tout seul. Si le dossier ne peut pas être modifié (`C:\Program Files`
sans droits d'administrateur), un message le dit et donne la page de la release pour une installation à la main.
