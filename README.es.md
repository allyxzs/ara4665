# Planificador de Herramientas de Banco · ARA 4665

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4665/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4665/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Herramientas de Banco logo">

**Planificador local de herramientas de banco con metas, tareas, plazos y recordatorios en el dispositivo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador local de herramientas de banco con metas, tareas, plazos y recordatorios en el dispositivo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Un plan con plazo se vuelve un número semanal: lo que falta dividido por las semanas restantes. Ajusta el ritmo, no la seguridad.
- El banco es un sistema: luz que puedes apuntar, energía que apagas rápido y herramientas de vuelta a su contorno antes del próximo proyecto.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la revisión de seguridad va antes que la prisa en el banco.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus proyectos o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:46650> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Montajes de banco planificadas** = `26.0`
- **Ya hecho** = `6.5`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `9.0`

Salidas:

- **Falta hacer**: `19.5`
- **Necesario por semana**: `2.17`
- **Proyección al plazo**: `15.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4665 demo
Bench Tools Planner
{"agent": "ara4665", "name": "Bench Tools Planner", "inputs": [26.0, 6.5, 1.0, 9.0], "result": [19.5, 2.17, 15.5, 25.0]}
$ ./bin/ara4665 calculate 26.0 6.5 1.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4665","port":46650}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos maker nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: electrónica solo de bajo voltaje (batería y USB), sin cuentas y sin rastreo. Nunca trabajes en la red eléctrica del hogar: eso es trabajo de un profesional habilitado, y volar drones sigue las reglas locales. El banco es un sistema: luz que puedes apuntar, energía que apagas rápido y herramientas de vuelta a su contorno antes del próximo proyecto.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (46xx · Robótica, Electrónica y Cultura Maker).
