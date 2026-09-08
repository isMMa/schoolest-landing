# Schoolest — landing page

Landing bilingüe (ES/EN) para **Schoolest: Educational Quiz**, optimizada para
SEO, lista para GitHub Pages con dominio propio `schoolest.devcodelight.com`.

## Estructura

```
/
├── index.html          → versión en español (raíz, idioma por defecto)
├── en/
│   └── index.html      → versión en inglés
├── assets/
│   ├── style.css
│   ├── script.js
│   └── img/
│       ├── logo.png              → logotipo "Schoolest" (nav + favicon base)
│       ├── logo-characters.png   → logo con los dos personajes (sin usar en el diseño final, disponible)
│       ├── player-good.png       → tu personaje
│       ├── player-rival.png      → personaje rival (1v1)
│       ├── icon-cap.png          → icono birrete (favicon y feature "temario real")
│       ├── icon-cheatsheet.png   → icono chuleta (feature "repasa a tu ritmo")
│       └── icon-coins.png        → icono monedas (feature "progreso y recompensas")
├── sitemap.xml
├── robots.txt
└── CNAME
```

## Publicar en GitHub Pages

1. Crea un repositorio nuevo (público), p. ej. `schoolest-landing`.
2. Sube todo el contenido de esta carpeta a la raíz del repo (rama `main`).
   El archivo `CNAME` ya incluye `schoolest.devcodelight.com`, no lo borres.
3. En GitHub → **Settings → Pages**: Source = `Deploy from a branch`,
   branch `main`, carpeta `/ (root)`.
4. En el DNS de `devcodelight.com`, añade un registro **CNAME**:
   - Host: `schoolest`
   - Valor: `usuario.github.io`
5. En **Settings → Pages**, confirma el dominio personalizado y activa
   **Enforce HTTPS** cuando esté disponible.

## Notas de contenido

- Usé tus propios assets del juego (logo, personajes, iconos de birrete/chuleta/monedas)
  alojados directamente en `/assets/img/`, sin depender de terceros.
- `logo-characters.png` (el logo con los dos personajes) no lo usé en el diseño
  final — usé `logo.png` (el logotipo limpio) en la barra de navegación, y los
  personajes por separado en la "match card" del héroe y en la sección de
  rivales, para poder controlar tamaño y composición. El archivo sigue
  disponible en `/assets/img/` por si prefieres usarlo en algún punto.
- El tráiler real de la app está embebido en la sección "Míralo en acción",
  servido desde el CDN de Google (`play-games.googleusercontent.com`).
- La "match card" del héroe (marcador en directo con ambos personajes) es una
  maqueta ilustrativa de una partida, no una captura real.
- La FAQ sobre datos recopilados se basa literalmente en la sección "Data
  safety" de Play Store (recopila información personal, datos de rendimiento
  e identificadores; los comparte con terceros; permite solicitar borrado).
  Actualízala si cambia la declaración de privacidad de la app.
- No se muestra badge de valoración: la ficha de Play Store todavía no tiene
  una puntuación con estrellas visible (50+ descargas).

## Notas técnicas

- Sin frameworks ni build step.
- Tipografías: Baloo 2 (titulares, redondeada y moderna) + Manrope (cuerpo),
  vía Google Fonts.
- Identidad visual propia para este proyecto: una "arena de partida" en
  índigo oscuro con acentos turquesa/rosa/dorado tomados de tus propios
  iconos, distinta de las landings anteriores (pizarra de El Mejor del
  Instituto, mapa de Fuentes de Agua, tablero de City-Escape Room, huellas de
  DogPark).
- Accesible: foco visible, `prefers-reduced-motion` respetado, skip-link, alt
  text descriptivo.
