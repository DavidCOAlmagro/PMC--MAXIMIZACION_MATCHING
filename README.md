# Emparejamiento de mentores y estudiantes

Programa en Python que hice para el Programa Mentor de la Escuela Superior de
Informática (UCLM). Propone qué mentor le toca a cada estudiante según lo que
tienen en común.

![Tabla con la puntuación de cada pareja y el mejor reparto marcado en azul](docs/emparejamiento-mentores.png)

## Cómo funciona

1. Lee dos Excel con las respuestas de los formularios, uno de mentores y otro de estudiantes.
2. Puntúa cada pareja posible. Suma puntos si coinciden en ciudad, estudios, modalidad, deporte, fútbol, anime o música.
3. Busca el reparto en el que la suma de todas las parejas es la más alta.

Al principio pensé en usar backtracking y probar todos los casos hasta encontrar
el mejor, pero crecen como O(n!). Buscando otra forma me topé con el método
húngaro, que llega al mismo resultado en O(n³). SciPy ya lo trae en
`linear_sum_assignment`. Como minimiza costes, primero resto cada puntuación a la
más alta.

## Probarlo

```sh
pip install pandas scipy openpyxl
python src/main.py
```

El programa pide los dos archivos. En `src/data` hay un ejemplo con personas
inventadas, el mismo de la imagen. Al terminar muestra la tabla de puntuaciones
y las parejas elegidas.

Los puntos de cada coincidencia se cambian en `src/include/constantes.py`.
