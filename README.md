# Minitarea 1: las órbitas del Sistema Solar vistas desde el baricentro

Minitarea 1 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Los planetas no giran alrededor del Sol sino alrededor del baricentro del Sistema Solar. Este notebook grafica en 2D las órbitas de los ocho planetas, Plutón, el Sol y el cometa Halley respecto a ese punto, y deja ver cómo el Sol "se bambolea" a su alrededor.

## Qué hace

1. Calcula el periodo de cada cuerpo con la tercera ley de Kepler, a partir de su semieje mayor consultado a JPL Horizons.
2. Genera una fecha por día para completar una órbita de cada cuerpo, desde el 4 de agosto de 2026.
3. Consulta las posiciones respecto al baricentro: a SPICE para los planetas y el Sol, y a JPL Horizons para el Halley, que no está en SPICE.
4. Grafica las órbitas con plotly, con zoom libre.

## Contenido

| Archivo | Qué es |
|---|---|
| `Las orbitas del Sistema Solar vistas desde el baricentro.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel`. Necesita conexión a internet para consultar Horizons. Las demás librerías (NumPy y plotly) ya vienen en Colab.

## Fuentes

- **pymcel**, la librería del curso, para las constantes y las consultas a SPICE y a Horizons.
- **JPL Horizons** (NASA/JPL), para los semiejes mayores y la órbita del Halley.
- **SPICE** (NASA/NAIF), kernels que carga pymcel, para las posiciones de planetas y Sol.

## Uso de IA

Se usó Claude (Anthropic) como asistente para la gráfica, el cálculo de los periodos y la redacción de las celdas de texto. El código fue revisado y el profesor lo evaluó como parte del curso.

## Licencia

MIT, © 2026 Mateo Chavarria Gonzalez. Ver [`LICENSE`](LICENSE).
