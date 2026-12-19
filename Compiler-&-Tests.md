Prérequis : SDK .NET 8.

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
