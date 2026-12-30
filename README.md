# La caseta del terror

Juego arcade de terror en primera persona hecho en HTML5 y JavaScript puro (sin dependencias ni instalación). Una versión "de miedo" del clásico tiro al pato: los monstruos se asoman desde detrás de árboles, tumbas y escondites, te lanzan objetos y tú respondes con la escopeta.

![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow) ![Sin dependencias](https://img.shields.io/badge/dependencias-ninguna-green)

## Jugar

- **Online (GitHub Pages):** https://europenguin.github.io/la-caseta-del-terror/
- **En local:** abre `index.html` (o `La caseta del terror.html`, es el mismo juego) con cualquier navegador moderno. No necesita servidor.

## Contenido

- **4 fases:** Cementerio, Egipto, Parque de atracciones y el jefe final, La Muerte.
- **3 dificultades:** Fácil, Normal y Difícil (cambian vidas, velocidad, bajas necesarias y la resistencia del jefe).
- **21 tipos de monstruos** con distinto valor y resistencia: zombi (20), fantasma (30), momia (30), vampiro (50, 2 tiros), hombre lobo (70, 2 tiros), La Muerte (jefe final), etc.
- **Objetos arrojadizos** (huesos, hachas, calabazas, calaveras, fuego) que se pueden reventar en el aire antes de que te alcancen.
- **Escopeta de 6 cartuchos** con recarga automática al vaciar el cargador (1 s); mientras recarga, la escopeta se esconde. Apuntado suave, retroceso y fogonazo.
- **Habilidad: agacharse y esquivar.** Mantén pulsado para agacharte: la escopeta se esconde y todos los ataques enemigos (objetos lanzados, hachas, calaveras del jefe y bandadas de murciélagos) pasan por encima sin hacer daño. Sigues agachado hasta que sueltas; mientras estás agachado no disparas.
- **Efectos:** lluvia, rayos, niebla, murciélagos, partículas, gritos y sonido procedural con Web Audio.
- **Récords guardados** en `localStorage` por dificultad.
- **Pantalla completa** al primer toque y mensaje para girar el móvil en vertical.
- Todo (fondos, sprites, monstruos, arma) va incrustado en el HTML: **un solo archivo**, también jugable sin conexión.

## Controles

| Acción | Ratón / táctil |
| --- | --- |
| Apuntar | Mover el puntero o el dedo |
| Disparar | Clic izquierdo / toque |
| Agacharse y esquivar | Mantener pulsado (y soltar para levantarse) |

- **Disparar:** el tiro sale en el instante de pulsar. Un clic corto dispara y ya está.
- **Agacharse:** si mantienes pulsado después del disparo, el retroceso termina, la escopeta desaparece y aparece el indicador «AGACHADO · esquivando». Mientras sigas pulsado, cada ataque que llegue se marca como «¡Esquivado!» y no te quita vida. Al soltar te levantas y vuelves a poder disparar.
- **Recarga siempre automática:** al gastar los 6 cartuchos, la escopeta se esconde y se recarga sola durante 1 segundo (aparece «Recargando…» en pantalla). La recarga sigue corriendo aunque estés agachado. No hay recarga manual ni tecla para recargar.
- El clic derecho no hace nada.

En el menú se elige la fase y la dificultad antes de pulsar **Jugar**.

## Estructura

```
index.html                  Copia del juego lista para GitHub Pages
La caseta del terror.html   Archivo original del juego (idéntico)
README.md
```

## Tecnología

- Canvas 2D con `requestAnimationFrame` y `pointer` events (ratón, táctil y lápiz), con captura de puntero y multisoporte para mantener pulsado sin quedarse trabado.
- Web Audio API para todos los sonidos (sin archivos de audio).
- Imágenes incrustadas como `data:` URIs (PNG/JPEG en base64).
- Sin frameworks, sin build, sin peticiones externas salvo la fuente Creepster de Google Fonts (si no carga, se usa Georgia).

## Licencia

© Victor Fernandez. Todos los derechos reservados.
