# Mi ritmo

App web para planear y registrar entrenamientos de running, triatlón (Ironman y 70.3) y Hyrox. Cada ritmo y cada carga que propone sale de un método publicado, y la app muestra de dónde viene.

Abrir la app: https://carlitosgod.github.io/mi-ritmo/

## Qué hace

- Le das tu carrera objetivo (5 km, 10 km, media maratón, maratón, Ironman 70.3, Ironman o Hyrox), la fecha y una marca reciente, y arma el plan hasta el día de la carrera, con la descarga (taper) al final.
- Calcula tus ritmos de entrenamiento con el VDOT de Jack Daniels a partir de esa marca.
- Para triatlón usa la velocidad crítica de nado (CSS), con tus tiempos de 400 m y 200 m, y el FTP en bici para las zonas de potencia.
- Vista de hoy con la sesión que toca, explicada paso a paso.
- Calendario, registro de lo que hiciste y gráficas de progreso.
- Una sección de ciencia con las referencias de cada cálculo y qué tan sólida es la evidencia detrás.

## Cómo instalarla en el celular

Es una PWA, así que se puede dejar en la pantalla de inicio.

- iPhone: abrir el enlace en Safari, tocar Compartir y luego "Agregar a pantalla de inicio".
- Android: abrir el enlace en Chrome y elegir "Instalar app" en el menú.

Los datos quedan guardados en el navegador del celular (localStorage). No hay servidor ni cuentas.

## Cómo está hecha

HTML, CSS y JavaScript en un solo archivo, sin frameworks, con service worker para usarla sin conexión. Está publicada con GitHub Pages. Parte de la misma base de [Mi gym](https://github.com/CarlitosGod/mi-gym).

```
index.html             la app completa
sw.js                  service worker (funciona sin internet)
manifest.webmanifest   nombre, colores e íconos para instalarla
icons/                 íconos de la app
```

Hecha por Carlos Urbano.
