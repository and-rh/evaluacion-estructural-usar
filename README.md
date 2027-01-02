# Evaluación estructural USAR

Guía de campo interactiva para ingenieros y especialistas estructurales de grupos de búsqueda y rescate urbano (USAR). Ayuda a determinar, durante un período operativo:

- qué tan estable es una estructura dañada,
- si el equipo puede entrar y con qué medidas,
- qué hay que apuntalar y con qué sistema.

> [!WARNING]
> **Borrador: no usar todavía en una emergencia real.** Falta que lo revise un ingeniero estructural con experiencia USAR. No reemplaza su criterio ni las órdenes del mando.

**Abrir la guía:** https://and-rh.github.io/evaluacion-estructural-usar/

## Cómo usarla sin señal

Ábrela una vez con internet y quedará guardada en el teléfono. Para tenerla como aplicación:

- **Android, en Chrome:** menú de tres puntos, "Agregar a la pantalla principal".
- **iPhone, en Safari:** Compartir, "Agregar a inicio".

Las evaluaciones se guardan solo en el aparato y no se envían a ninguna parte. Guarda el PDF de cada una.

## Lo que falta

- Validar las fichas de muros de hormigón, albañilería confinada y adobe, hechas con estudios de terremotos.
- Validar el factor para pino radiata (58%). Las cargas de la guía son para pino oregón N° 1, y el factor sale de comparar dos normas distintas.
- Límites de alerta y alarma por movimiento. Los manuales revisados no los dan: los fija el ingeniero.
- Cotejar con el documento original las citas de FEMA 1C, INSARAG 2026-2030, NCh 1198 y los estudios de albañilería confinada y adobe, marcadas con línea punteada.

Los niveles "Atención", "Peligro" y "No entrar" de cada respuesta son criterio de esta guía, no de un manual.

## Fuentes

- Guía de campo del especialista en estructuras, Cuerpo de Ingenieros de EE.UU. y FEMA, edición 9 (GOA 2022).
- Manuales Búsqueda y Rescate Urbano (BRU) y Rescate Urbano Pesado en Estructuras Colapsadas (RUPEC), Academia Nacional de Bomberos de Chile.
- FEMA, módulo 1C; guías INSARAG 2026-2030; FEMA 306.
- Morales Alarcón (2020), tesis de la Universidad de Chile: inspección de daño sísmico en edificios de muros de hormigón armado.
- Brzev, Astroza y Moroni (2010), albañilería confinada en el terremoto de Chile; Blondet, Villa García y Brzev (2003), adobe; NCh 1198:2014 según INFOR (2020), pino radiata.

Cada dato lleva su cita y página. La guía no es una publicación oficial de esas instituciones.

Para armar cada apuntalamiento: [Guía de campo USAR](https://and-rh.github.io/guia-campo-usar/).

## Derechos

Todos los derechos reservados sobre el contenido propio. Este repositorio **no** tiene licencia abierta: que sea público permite verlo, no reutilizarlo. El detalle, con lo que pertenece a otros, está en [LICENSE.md](LICENSE.md).

Para cambiar a nombre de quién va, edita `TITULAR` en `fuente/derechos.js` y genera la página.

## Cambiar la guía

El contenido está en `fuente/`: `datos.js` (edificios, daños y apuntalamientos), `preguntas.js` (preguntas de la evaluación) e `insarag.js` (marcaje). Con Node instalado:

```
node fuente/build.js web
```

Eso actualiza `index.html` y `sw.js` en la raíz. Al subir los cambios, la página se actualiza.
