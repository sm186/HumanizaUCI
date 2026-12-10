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

## Recorridos de la sustentación

1. **Visita:** el familiar agenda, enfermería aprueba (o no, con motivo) y el familiar ve el estado y el aviso en la campana.
2. **Diario:** enfermería publica una entrada y el familiar la ve marcada como «Nuevo» y en la campana.
3. **Chat y tableta:** el familiar escribe y la tableta responde. En «Escenarios» de la tableta: sin conexión, reposo nocturno y videollamada simulada. La pausa de mensajes está en Enfermería › Tabletas.
4. **Aprender:** buscar «ventilador», escucharlo, abrir «Ver todo» y después el video.

### Arreglos (revisión del 2026-12-10)

Hechos:
- Después del «Reposo nocturno» de la tableta, toda la demo, también el perfil familiar, se quedaba en modo oscuro. Ahora vuelve a la apariencia que tenía.
- «No aprobada» y «Cancelada» se veían con el color de lo aprobado. Ahora tienen su propio color.
- En el Diario del familiar, las entradas nuevas no llevaban «Nuevo». Ahora lo llevan la primera vez que se abre.
- Las acciones (enviar, aprobar, publicar…) solo se anunciaban al lector de pantalla. Ahora también se ven en un aviso breve en la parte de abajo.
- En el celular, el día elegido («✓ Mañana») y las etiquetas de estado se partían en dos líneas.

- A 360 px, el encabezado no cabía: «Ana Rodríguez» se partía en dos líneas y los botones perdían el margen derecho. Ahora el logo es un poco más pequeño en celulares y enfermería muestra solo «Hospital del Río».
- La tableta en horizontal dejaba el chat pegado a la izquierda. Ahora va centrado.
- Márgenes seguros del iPhone (`viewport-fit=cover` y `env(safe-area-inset-*)`) y altura `100dvh`, con respaldo en `100vh`.

Pendientes:
- La barra de la demo oculta la palabra «Perfil» en pantallas angostas, para que quepa todo.

### Dispositivos

Probado en el navegador del computador, simulando el tamaño: 360 px y 375 px de ancho, la tableta a 1024×768 y el proyector a 1366×768. No hay desplazamiento horizontal y los cuatro recorridos se completan.

Falta probar en equipos reales:
- **Android**, en Chrome e instalada: la instalación, el modo sin conexión y «Escuchar».
- **iPhone**, en Safari y agregada a la pantalla de inicio: la muesca, la barra inferior, la barra de estado, «Escuchar» y que los datos se guarden en la app instalada.
- **El equipo de la sustentación**, si se puede.

## Archivos

- `index.html`: toda la app (HTML, CSS, JavaScript y fuentes incrustadas).
- `manifest.webmanifest` e `icons/`: lo que permite instalarla.
- `sw.js`: la caché para funcionar sin conexión.
