# Enchantly

Calculadora gratuita de encantamientos para **Minecraft Java Edition**.

Selecciona un objeto y sus libros, y Enchantly busca un orden de combinaciones que minimice el costo del yunque, respetando el máximo de **39 niveles por operación** en supervivencia.

## Qué incluye

- Interfaz responsive en español e inglés.
- Espada, herramientas, armaduras, arco, ballesta, tridente, maza, élitros y caña.
- Encantamientos compatibles por objeto y selección de nivel.
- Detección de encantamientos incompatibles.
- Optimización exacta mediante programación dinámica de subconjuntos para los libros individuales seleccionados, considerando los dos lados del yunque y el historial de trabajo.
- Optimización por suma de niveles o suma de puntos de XP estimados.
- Pasos explicados y botón para copiarlos.
- No requiere cuenta, servidor ni almacenar archivos.

## Cómo usar

Abre `index.html` en el navegador, o publica el repositorio con GitHub Pages. No requiere instalación.

## Alcance del modelo

El cálculo presupone libros individuales nuevos que **ya tienen su nivel final**, sin encantamientos extra ni penalizaciones previas. El objeto puede tener usos previos (configurables). No incluye: libros que haya que fusionar para subir de nivel, reparación, cambio de nombre, objetos ya encantados, transferencia de encantamientos entre dos objetos equipables ni modos creativos. Los costos se basan en las reglas del yunque de Java; los datos y reglas deben revisarse tras parches de Minecraft.

Fuentes de mecánicas: [Minecraft Wiki: Anvil mechanics](https://minecraft.wiki/w/Anvil_mechanics).

Herramienta independiente, no afiliada a Mojang ni Microsoft.

## Licencia
MIT.
