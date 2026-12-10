# HumanizaUCI · Demo

Demo instalable (PWA) de HumanizaUCI, un espacio para que las familias acompañen a un paciente en la UCI. Tiene tres perfiles: el familiar, enfermería y la tableta del paciente. **Todos los datos son ficticios.**

- Se instala en Android, iPhone y el computador.
- Funciona sin conexión después de la primera visita.
- Recuerda lo que se hace en ella. «Reiniciar demo», en la barra superior, la deja como nueva.

## Correrla en local

El *service worker* necesita un servidor (no funciona abriendo el archivo con doble clic):

```
python -m http.server 8080
```

y abrir <http://localhost:8080>. También sirve `npx serve`.

## Publicarla

Se publica con GitHub Pages desde la rama `main`, en la raíz. Antes de cada publicación, subir la versión de la caché en `sw.js` (`humanizauci-v1` → `humanizauci-v2`…) para que los dispositivos reciban el cambio.

## Archivos

- `index.html`: toda la app (HTML, CSS, JavaScript y fuentes incrustadas).
- `manifest.webmanifest` e `icons/`: lo que permite instalarla.
- `sw.js`: la caché para funcionar sin conexión.
