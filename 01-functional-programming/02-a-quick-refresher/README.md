[← Parte 1](../README.md) · [Índice general](../../README.md)

# Sección 02 · Repaso de fundamentos

**En desarrollo** · Clases 5 a 14 · 7 cuadernos originales

¿Qué diferencia hay entre una lectura de cero y un dato ausente? A lo largo de esta sección, usarás esa pregunta para practicar tipos, condiciones, funciones y ciclos.

**[Ir a la guía de la clase 7](01-multi-line-statements-and-strings/README.md)** · Primer cuaderno en español pendiente de publicación.

## Clases y ejercicios

La primera columna sigue la numeración de los videos. Los números enlazados corresponden a los cuadernos originales de Fred Baptiste. En las clases 5, 6 y 8 puedes trabajar directamente con la pregunta de la última columna.

| Clase | Tema | Original | Para practicar |
| --- | --- | --- | --- |
| 5 | Introducción | — | Elige una operación de Python que puedas explicar con un ejemplo propio. |
| 6 | Jerarquía de tipos | — | Compara `True`, `1` y `1.0`. ¿Pueden ser iguales y tener tipos distintos? |
| 7 | [Sentencias y cadenas multilínea](01-multi-line-statements-and-strings/README.md) | [01](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/01%20-%20Multi-Line%20Statements%20and%20Strings.ipynb) | Distingue un cambio de línea en el código de un salto de línea en el texto. |
| 8 | Nombres de variables | — | Compara `v`, `voltage` y `voltage_v`. ¿Dónde indicarías la unidad? |
| 9 | Condicionales | [02](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/02%20-%20Conditionals.ipynb) | Decide qué ocurre cuando la lectura coincide exactamente con el umbral. |
| 10 | Funciones | [03](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/03%20-%20Functions.ipynb) | Distingue lo que muestra `print` de lo que devuelve `return`. |
| 11 | Ciclo `while` | [04](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/04%20-%20The%20While%20Loop.ipynb) | Identifica qué condición garantiza que el ciclo termine. |
| 12 | `break`, `continue` y `try` | [05](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/05%20-%20Break%2C%20Continue%20and%20the%20Try%20Statement.ipynb) | Decide qué errores permiten omitir una lectura y cuáles justifican detener el proceso. |
| 13 | Ciclo `for` | [06](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/06%20-%20The%20For%20Loop.ipynb) | Recorre las mediciones sin modificar la lista original. |
| 14 | Clases | [07](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/07%20-%20Classes.ipynb) | Crea dos instancias y verifica que sus estados sean independientes. |

## Cómo practicar

Para cada lección con cuaderno, la traducción completa y el laboratorio comparten un único archivo. Las ampliaciones y aplicaciones se añaden cuando aportan una perspectiva útil. Intenta resolver el ejercicio antes de consultar la solución.

Para empezar, predice los resultados de `type(True)`, `isinstance(True, int)` y `True == 1`. Ejecútalos y explica qué comprueba cada expresión.

## Reto de cierre

Crea una clase `Measurement` y una función que recorra mediciones, descarte entradas inválidas y devuelva tanto las lecturas válidas como el número de descartes. Define primero qué considerarás inválido. Prueba una lista vacía, una medición de cero y dos instancias distintas. Explica por qué elegiste `for` o `while`.

[Volver al mapa de la parte 1](../README.md) · [Licencia](../../LICENSE)
