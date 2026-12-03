---
title: "P5. Construcción de mapas con láser (Laser Mapping)"
description: Programa un robot equipado con sensor láser y con autolocalización (HAL.getOdom) para que construya un mapa de ocupación probabilístico, en forma de rejilla, de la nave industrial en la que se encuentra, explorando las zonas no visitadas hasta cubrir todo el entorno.

sidebar:
  order: 5
---

## Paso 1: el mapa y el láser

El mapa es una matriz de 970×1500 (una celda por píxel, unos 4 cm). En cada celda guardo el **log-odds** de la probabilidad, así que al principio todo vale 0 (P = 0,5, desconocido).

![Mapa inicial](image-10.png)

## Paso 2: Bayes y saturación

Con log-odds, Bayes es una suma: +0,62 en la celda del impacto (P = 0,65) y −0,62 en las que atraviesa el rayo (P = 0,35). Primero actualicé solo los impactos:

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: celdas ocupadas">
  <source src="/Robotica-Movil-Practicas/vid/Actualizando_UnicamenteObstaculo.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/Actualizando_UnicamenteObstaculo.mp4">Ver vídeo: celdas ocupadas</a>
</video>

La pared se volvía negra en un segundo, porque los escaneos desde el mismo sitio no son independientes. Por eso solo actualizo cada **0,2 m** de avance. Además limito la probabilidad entre 0,1 y 0,9 (**saturación**), para que el mapa pueda corregirse. Ya con las celdas libres:

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: celdas libres y ocupadas">
  <source src="/Robotica-Movil-Practicas/vid/PrimerasActualizaciones.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/PrimerasActualizaciones.mp4">Ver vídeo: celdas libres y ocupadas</a>
</video>

## Paso 3: exploración por fronteras

Engordo los obstáculos con el radio del robot (0,4 m) y, con una **BFS** desde el robot, busco la frontera alcanzable más cercana y el camino hasta ella. Lo recalculo cada vez que actualizo el mapa, y el robot sigue el camino apuntando 7 celdas por delante.

Los huecos entre rayos lejanos creaban fronteras falsas, y los tapé con un cierre morfológico.

## Problema: atascos junto a las estanterías

Si el robot se metía en la franja engordada, la BFS no encontraba camino y se quedaba parado. Lo resolví haciendo que retroceda despacio hasta salir, y mirando 7 celdas por delante en vez de 12, porque así recorta menos las esquinas.

## Resultados: ruido en la odometría

**Ruido bajo:**

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: ruido bajo">
  <source src="/Robotica-Movil-Practicas/vid/P5_NORMAL.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/P5_NORMAL.mp4">Ver vídeo: ruido bajo</a>
</video>

**Ruido medio:**

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: ruido medio">
  <source src="/Robotica-Movil-Practicas/vid/P5_MEDIUM_NOISE.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/P5_MEDIUM_NOISE.mp4">Ver vídeo: ruido medio</a>
</video>

**Ruido alto:**

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: ruido alto">
  <source src="/Robotica-Movil-Practicas/vid/P5_HIGH_NOISE.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/P5_HIGH_NOISE.mp4">Ver vídeo: ruido alto</a>
</video>

Si bien es cierto que en el vídeo me ha funcionado con Ruido Alto, he tenido otras pruebas en las que el mapa se me acababa desplazando un montón sin llegar a acabar.

## Conclusiones

El mapa guarda log-odds para que Bayes sea una suma, se actualiza cada 0,2 m y está saturado para no tener demasiada inercia. El robot explora yendo a la frontera más cercana con una BFS. Las pruebas con ruido muestran lo mucho que depende el mapa de la precisión de la localización.