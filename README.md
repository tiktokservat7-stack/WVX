# WVX

WVX est une app de bureau AI avec son moteur.
Elle vient avec 7 modÃ¨les gratuits, des skills et `Hacker.md`.

## Installer WVX
1. Va dans les Releases de ce dÃ©pÃ´t : https://github.com/tiktokservat7-stack/WVX
2. TÃ©lÃ©charge `WVX-Setup.exe`.
3. Double-clique sur le fichier, puis clique sur Oui.
4. Attends la fin : le setup demande Â« Lancer WVX maintenant ? Â».
5. Clique sur Oui pour ouvrir WVX, ou lance-le depuis le Bureau.

## Ce que le setup fait
Il installe `WVX.exe` et `moteur-wvx.exe` dans `%LOCALAPPDATA%\WVX`.
Il copie la config, les skills et `Hacker.md` dans `%APPDATA%\wvx-app\engine\config\wvx`.
Il garde tes fichiers de config dÃ©jÃ  prÃ©sents (il ne les Ã©crase pas).
Il crÃ©e les raccourcis WVX sur le Bureau et dans le Menu DÃ©marrer.

## ModÃ¨les gratuits
Le fournisseur `opencode` gratuit est prÃªt, sans clÃ© Ã  entrer.
7 modÃ¨les sont disponibles. Par dÃ©faut : `deepseek-v4.1-flash-free`.
Si le modÃ¨le par dÃ©faut est limitÃ©, ouvre les rÃ©glages de l'app et choisis un autre modÃ¨le gratuit.
Les 7 modÃ¨les sont listÃ©s dans `opencode.json` (dans le dossier config).

## Tes rÃ©glages
Tes rÃ©glages et tes discussions sont dans `%APPDATA%\wvx-app`.
La config, les skills et `Hacker.md` sont dans `%APPDATA%\wvx-app\engine\config\wvx`.

## Mises Ã  jour
Au lancement, WVX vÃ©rifie les versions neuves sur https://github.com/tiktokservat7-stack/WVX.
Si la vÃ©rification Ã©choue (pas de rÃ©seau, pas de release), l'app continue sans message.
L'URL GitHub est rÃ©glable.

## DÃ©sinstaller
ParamÃ¨tres Windows > Applications > WVX > DÃ©sinstaller.
La config et les donnÃ©es dans `%APPDATA%\wvx-app` sont conservÃ©es.

## Ce dÃ©pÃ´t
Ici, on publie les versions prÃªtes Ã  installer (les Releases).
On ne publie pas le code source ici.

## CrÃ©dits et licence
WVX est basÃ© sur OpenCode, sans lien avec l'Ã©quipe OpenCode.
Le code d'OpenCode est sous licence MIT : garde le fichier `LICENSE` si tu partages WVX.

RÃ©sumÃ© : tÃ©lÃ©charge `WVX-Setup.exe` dans les Releases, clique sur Oui, lance WVX depuis le Bureau.
