# Motion Studio

Editor de plantillas para presentar diseños: animaciones en loop (vídeo) e imágenes estáticas, con un estilo limpio y editorial.

Arrastra tus diseños, elige una plantilla, ajusta y exporta. Todo funciona en el navegador: tus imágenes no se suben a ningún sitio.

## Usar

- **Online:** abre la web publicada en GitHub Pages y pulsa **Instalar app** (Chrome / Edge) para tenerla como aplicación de escritorio, también sin conexión.
- **En local:** abre `index.html` con doble clic en Chrome o Edge.

## Qué incluye

**Modo Motion** (exporta MP4/WebM en loop perfecto, Full HD o 4K)

- **Editorial** (cortes secos): Díptico, Cuaderno, Libreta, Bloc, Hoja de contactos, Revista, Flash, Marquesina, Índice
- **Destacar:** Foco, Cover Flow, Cover Flow vertical, Baraja, Prisma, Destacado
- **Carrusel y flujo:** Tira, Columnas, Rejilla 3D, Isométrico, Escalera, Rodillo
- **3D y perspectiva:** Anillo, Tótem, Órbita, Espiral, Esfera, Vórtice, Túnel, Vuelo
- **Rejilla y ritmo:** Revelado, Volteo, Caída, Abanico, Rueda

**Modo Reel IG / GIF X** (exporta MP4 con música para Instagram y GIF para X)

- Sube una canción y tus diseños: detecta los golpes y cambia de diseño en cada uno. Cortes editables en la línea de tiempo.
- «Con música»: cortes automáticos en los golpes. «Sin música»: eliges el número de cortes y los añades, quitas o mueves a mano. Son dos montajes aparte.
- En GIF se ve cuánto pesará antes de descargarlo.
- 20 opciones de animación 2D: pantalla completa (Directo, Barrido, Persiana, Apertura, Mosaico, Detalle, Zoom lento, Mezcla), tarjetas (Pila, Tira, Carrusel, Abanico, Marcos, Collage) y rejillas (Mitades, Franjas, Rejilla, Selección, Columnas, Acordeón). Se combinan con los efectos de golpe.
- **Bucle: termina como empieza:** el último diseño enlaza con el primero con la misma animación y el vídeo acaba en un golpe. Activado por defecto para X.

**Modo Imagen** (exporta PNG o JPG)

- **Todos en una imagen:** Cuadrícula (piezas iguales) y Mosaico (distintos tamaños, sin recortar). La hoja se ajusta sola, las piezas se cambian arrastrando y sale en JPG de menos de 5 MB para X.
- **Muros y mockups:** Muro de chinchetas

Formatos 16:9, 4:3, 1:1, 4:5, 3:4, 2:3 y 9:16. Fondo, sombras, esquinas y proporción de tarjeta ajustables.

## Notas

- La exportación de vídeo se graba en tiempo real: deja la pestaña visible hasta que termine.
- Para MP4 usa Chrome o Edge actualizados (otros navegadores exportan WebM).
- Tus ajustes se guardan en el navegador; los diseños no, hay que volver a cargarlos.

## Estructura

```
index.html             la app completa (HTML + CSS + JS, sin dependencias)
manifest.webmanifest   datos para instalarla como app
sw.js                  funcionamiento sin conexión
icons/                 iconos de la app
```

Al publicar cambios, sube `VERSION` en `sw.js` para que quien la tenga instalada reciba la versión nueva.
