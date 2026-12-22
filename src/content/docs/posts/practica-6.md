---
title: "P6. Autolocalización Montecarlo con láser (AMCL)"
description: Programa un robot equipado con láser y odometría para que se autolocalice de modo fiable en un entorno doméstico cuyo mapa se conoce, con el algoritmo de autolocalización probabilística Montecarlo adaptativo (AMCL), basado en una población dinámica de partículas, cada una con una posición, orientación y peso.

sidebar:
  order: 6
---

## Paso 1: repartir las partículas

El mapa es una imagen de 1012×1012 (más o menos 1 cm por píxel). Elijo píxeles blancos al azar, para no poner partículas dentro de las paredes, los paso a coordenadas del mundo con `WebGUI.mapToPose` y les doy una orientación aleatoria. Cada partícula es `[x, y, yaw, peso]`.

![Partículas repartidas aleatoriamente](image-12.png)

Ojo: `WebGUI.showParticles` modifica la lista que le pasas, así que siempre le paso una copia.

## Paso 2: el láser teórico

Uso 10 haces del láser y, para cada partícula, lanzo un rayo por haz sobre el mapa, píxel a píxel, hasta que choca con una pared (máximo 5 m). Para comprobarlo puse una partícula a ojo encima del robot y comparé:

![Láser teórico y real desde el mismo punto](image-13.png)

```
teorico: [0.65 0.68 3.06 2.24 1.96 1.95 4.25 5.   1.79 1.68]
real:    [0.76 0.81 3.09 2.27 1.99 1.99 4.32 5.   1.6  1.5 ]
```

## Paso 3: el peso

El peso es una gaussiana de la suma de errores al cuadrado entre el láser real y el teórico (σ = 0,3 m), normalizada para que sumen 1. Antes resto el error mínimo, porque si no la exponencial se iba a 0 en todas.

La GUI usa el peso como opacidad, así que tal cual solo se ve la mejor:

![Partícula con más probabilidad](image-14.png)

Con una opacidad mínima se ven todas, y las que más pesan salen más oscuras:

![Todas las partículas con su peso](image-15.png)

## Paso 4: la ruleta y el movimiento

Para la siguiente población uso la ruleta de baja varianza: las partículas con más peso salen más veces y las malas desaparecen. A cada copia le sumo algo de ruido y meto un 5% de partículas aleatorias.

Probándolo con el robot quieto, la nube se fue a otra habitación que "ve" lo mismo. Por eso solo peso y remuestreo cuando el robot ha avanzado 10 cm o girado 0,1 rad.

Para el movimiento uso el **incremento** de la odometría entre dos lecturas, pasado a ejes del robot (avance, lateral y giro), y se lo aplico a cada partícula con su orientación y algo de ruido. El robot navega de forma reactiva: recto y, si tiene algo delante, gira hacia donde hay más hueco.

## Paso 5: estimación y población adaptativa

La posición estimada es la media ponderada de las partículas (el yaw con seno y coseno) y la pinto en cada iteración con `WebGUI.showPosition`.

Para saber si está localizado miro el **error** de la mejor partícula y la **concentración** (porcentaje de partículas cerca de la estimación). Con eso uso **200** partículas si está localizado, **800** si duda y **1500** si está perdido. Si la nube está concentrada pero el láser no cuadra durante varias actualizaciones, la población ha degenerado y la reinicio al azar.

## Problema: no convergía

La primera versión se reiniciaba cada 3 iteraciones y nunca convergía:

- **Los muebles** no salen en el mapa, y daban errores de 2 m incluso en la posición correcta. Lo arreglé limitando el error de cada haz a 1 m y usando la mediana.
- **Reiniciaba demasiado pronto.** Ahora solo reinicia si la nube está concentrada en un sitio malo.
- **Era muy lento** en Python. Lo pasé a numpy, lanzando todos los rayos a la vez, y así puedo usar muchas más partículas.

## Resultados

![Algoritmo funcionando](image-16.png)

**Convergencia normal:**

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: convergencia normal">
  <source src="/Robotica-Movil-Practicas/vid/p6_montecarlo.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/p6_montecarlo.mp4">Ver vídeo: convergencia normal</a>
</video>

**Secuestro:**

<video controls preload="metadata" playsinline style="width: 100%;" aria-label="Vídeo: secuestro">
  <source src="/Robotica-Movil-Practicas/vid/P6_Secuestro.mp4" type="video/mp4" />
  <a href="/Robotica-Movil-Practicas/vid/P6_Secuestro.mp4">Ver vídeo: secuestro</a>
</video>

## Conclusiones

El láser decide cuánto pesa cada partícula, la ruleta se queda con las buenas y la odometría las mueve con el robot. El número de partículas cambia según lo localizado que esté y, si la población degenera, se reinicia.También he tenido que ajustar bien las partículas.![alt text](image-12.png)