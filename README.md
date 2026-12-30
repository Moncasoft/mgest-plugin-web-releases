# mgest-plugin-web: versions publicades

Executables de [mgest-plugin-web](https://github.com/Moncasoft/mgest-plugin-web), el traductor de plugins a MGest Go.
El codi font no és aquí.

Cada versió (etiqueta `vX.Y.Z`) té:

| Fitxer | |
|---|---|
| `plugin-web.exe` | El traductor, amb node a dins |
| `SHA256SUMS.txt` | El SHA-256 de l'executable |

**PluginManager fa servir sempre la versió marcada «Latest»**: la baixa sol quan s'obre i en comprova el SHA-256. Publicar-ne una arriba a tothom.
Per tornar enrere, es marca com a «Latest» una d'anterior: `node release.js --back X.Y.Z` al repositori del codi, o la casella
«Set as the latest release» en editar-la aquí.

Les versions les crea `node release.js` al repositori del codi. No hi pugeu fitxers a mà.
