# Rompecabezas y lógica · Guía de estudio · ARA 3384

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica una rutina leve de estudio de desafíos de lógica: sesiones, ejercicios, repaso y meta de racha.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica una rutina leve de estudio de desafíos de lógica: sesiones, ejercicios, repaso y meta de racha. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Las sesiones cortas repetidas vencen a las heroicas que se saltan.
- En el repaso se construye de verdad la memoria.
- Cuenta ejercicios hechos, no horas estimadas.
- Termina cada sesión escribiendo el primer ejercicio de mañana.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33840> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Sesiones por semana** = `4.0`
- **Minutos por sesión** = `30.0`
- **Ejercicios por sesión** = `8.0`
- **Parte de repaso (%)** = `25.0`

Salidas:

- **Horas por semana**: `2.0`
- **Ejercicios por semana**: `32.0`
- **Repaso (min/semana)**: `30.0`
- **Meta de 4 semanas (sesiones)**: `16.0`

```console
$ ./bin/ara3384 demo
Puzzles & Logic Study Coach
{"agent": "ara3384", "name": "Puzzles & Logic Study Coach", "inputs": [4.0, 30.0, 8.0, 25.0], "result": [2.0, 32.0, 30.0, 16.0]}
$ ./bin/ara3384 calculate 4.0 30.0 8.0 25.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3384","port":33840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
