# El mapa de la curiositat

Mapa interactiu del coneixement humà i de les relacions entre disciplines. Cada nom i cada icona obre la finestra del seu tema, i des d'allà s'arriba a les pàgines de contingut.

**Web:** https://edu3dcat.github.io/mapa-curiositat/ (cal tenir GitHub Pages activat)

## Continguts

| Tema | Pàgina | Fitxer |
|---|---|---|
| Història | La dinastia catalana | `dinastia-catalana.html` |
| Història | Repúbliques i Restauració | `republiques-restauracio.html` |
| Història | Imperis i revolucions | `imperis-revolucions.html` |
| Història | Santa Tecla i Tarragona | `santa-tecla-tarragona.html` |
| Història del pensament | Espiritualitat oriental | `espiritualitat-oriental.html` |
| Filosofia | Hegel | `hegel.html` |
| Psicologia | Tavistock i la influència | `tavistock.html` |
| Psicoanàlisi | Freud | `freud.html` |
| Religió | Ordes, croades i heretges | `ordes-croades.html` |

Els temes amb contingut surten al mapa amb una estrella groga. El botó verd obre la biblioteca, amb la llista completa.

## Estructura

- `index.html`: el mapa, les finestres dels temes i la biblioteca.
- `*.html`: una pàgina per contingut, amb la molla de pa a dalt.
- `img/`: miniatures de les pàgines (4:3, 800 × 600).

No cal instal·lar ni compilar res. Les pàgines carreguen de fora els tipus de lletra (Google Fonts) i, per generar els pòsters en PDF, html2canvas i jsPDF (cdnjs).

## El vídeo del títol

En clicar «el mapa de la curiositat» s'obre una finestra amb un fragment de *The Big Bang Theory* (temporada 4, episodi 3, del minut 9:24 al 12:23) i una icona d'informació que l'explica. La finestra busca `video/fragment-mapa.mp4` (castellà) i `video/fragment-mapa-en.mp4` (original en anglès) i permet triar l'àudio. Els subtítols en anglès, que es poden amagar amb el botó CC, són a `video/fragment-mapa-en-sub.js`. Si en falta un, fa servir l'altre; si no n'hi ha cap, es poden triar de l'ordinador.

## Com s'afegeix una pàgina

1. Posa el fitxer HTML a l'arrel i la miniatura a `img/`.
2. Copia-hi la barra `#molla` (el bloc d'estils i el `<nav>`) d'una pàgina existent i adapta'n els enllaços.
3. Afegeix una línia a la llista `OBRES` d'`index.html`:

   ```js
   {tema:"mitologia",url:"mitologia-grega.html",img:"img/mitologia-grega.jpg",nom:"Mitologia grega",txt:"Descripció breu."}
   ```

   El valor de `tema` ha de ser un dels identificadors de la llista `T` del mateix fitxer.
4. Actualitza la taula de continguts d'aquest README.

## Activar GitHub Pages

Settings › Pages › Deploy from a branch › `main` i `/ (root)`.

## Autoria

Idea i mapa original: Adolf M. Iglesias i Estradé. Pàgines fetes amb l'ajuda de Claude.
