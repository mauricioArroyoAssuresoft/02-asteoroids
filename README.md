# Asteroids

Clon del clásico arcade **Asteroids** implementado en canvas HTML5 puro, sin dependencias ni bundler.

## Demo:

[Asteroids demo](https://klerith.github.io/claude-asteroids/)

## Descripción del juego

Nave espacial en un campo de asteroides con envolvimiento de bordes (el espacio es toroidal). Destruye asteroides para sumar puntos: los grandes se parten en medianos, los medianos en pequeños. Incluye el power-up **Disparo Triple**; próximamente más power-ups y tipos de asteroides únicos como la estrella fugaz.

## Tecnologías

- **HTML5 Canvas** — renderizado 2D
- **JavaScript (ES6+)** — lógica del juego en un solo archivo `game.js`
- Sin frameworks, sin bundler, sin dependencias

## Cómo correr

Abre `index.html` directamente en el navegador (doble clic), o usa un servidor local:

```bash
npx serve .
```

Luego visita `http://localhost:3000`.

## Controles

| Tecla     | Acción     |
| --------- | ---------- |
| `←` `→`   | Rotar nave |
| `↑`       | Propulsar  |
| `Espacio` | Disparar   |

## Puntuación

| Asteroide | Puntos |
| --------- | ------ |
| Grande    | 20     |
| Mediano   | 50     |
| Pequeño   | 100    |

## Características

- 3 vidas con invencibilidad temporal al reaparecer (parpadeo)
- Asteroides se parten en fragmentos más pequeños al ser destruidos
- Partículas de explosión al destruir asteroides
- Power-up **Disparo Triple**: al recoger el ítem, 3 balas en abanico durante 10 segundos (temporizador azul bajo el puntaje). Aparece al menos una vez por nivel
- Power-up **Escudo Temporal**: círculo de energía verde alrededor de la nave que absorbe un impacto de asteroide (destruyéndolo). Dura 5 segundos o hasta recibir un golpe (temporizador `ESCUDO` bajo el puntaje). Comparte el drop con los demás power-ups (tipo al azar)
- Power-up **Slow Motion**: los asteroides se mueven a la mitad de velocidad durante 6 segundos mientras la nave mantiene su velocidad normal (tinte morado y temporizador `SLOW-MO` bajo el puntaje)
- Power-up **Hiperpropulsión**: empuje ×2.5 y velocidad máxima de 650 px/s durante 8 segundos (triángulo amarillo, llama amarilla larga y temporizador `HYPER` bajo el puntaje). Comparte el drop con los demás power-ups
- Power-up **Bomba Nova**: ítem escaso (~20% de los drops, naranja con forma de estrella). Al recogerlo detona al instante y destruye todos los asteroides en pantalla sin dividirlos (suman puntos; si no queda ninguno, pasa de nivel) con un destello naranja
