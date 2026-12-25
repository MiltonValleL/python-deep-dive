# Python Deep Dive

![Python Deep Dive — Milton Valle Lora](assets/python-deep-dive.png)

**[Milton Valle Lora](https://github.com/MiltonValleL)** · Python 3 · Jupyter · [GPL v3](LICENSE)

**En desarrollo** · [Empezar por el repaso](01-functional-programming/02-a-quick-refresher/README.md) · [Abrir el primer laboratorio](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/README.md)

¿Por qué dos líneas de código pueden producir una sola línea de texto? El primer laboratorio explora esa pregunta con un informe de voltajes simulados. El reto consiste en conservar las lecturas de cero y evitar una línea vacía al final.

## Recorrido por la serie

| Parte | Pregunta central | Estado |
|---|---|---|
| [01 · Programación funcional](01-functional-programming/README.md) | ¿Cómo generar un informe sin cambiar los datos de entrada? | En desarrollo |
| [02 · Iteradores y generadores](02-iterators-and-generators/README.md) | ¿Cómo leer un archivo registro por registro? | Planificada |
| [03 · Diccionarios, conjuntos y JSON](03-dictionaries-sets-and-json/README.md) | ¿Cómo detectar eventos duplicados y exportarlos a JSON? | Planificada |
| [04 · Programación orientada a objetos](04-object-oriented-programming/README.md) | ¿Qué comportamiento debe tener un objeto que representa una medición? | Planificada |

Los README en español identifican contenidos pendientes o en revisión. Las secciones validadas pasan al inglés. Los cuadernos de aprendizaje permanecen en español.

## Cómo trabajar con el primer laboratorio

| Cuaderno | Actividad |
|---|---|
| [01 · Traducción](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/01-multi-line-es.ipynb) | Predice el resultado de un ejemplo antes de ejecutarlo. |
| [02 · Profundización](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/02-multi-line-extended.ipynb) | Usa `repr` para distinguir un salto de línea de un cambio de formato en el editor. |
| [03 · Práctica](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/03-multi-line-practice.ipynb) | Resuelve tres retos antes de abrir las soluciones. |
| [04 · Aplicación](01-functional-programming/02-a-quick-refresher/01-multi-line-statements-and-strings/04-multi-line-applications.ipynb) | Genera el informe y verifica el resultado con una entrada vacía. |

## Ejecución local

Clona [el repositorio](https://github.com/MiltonValleL/python-deep-dive) y abre la carpeta del proyecto. Selecciona un entorno de Python 3 en VS Code con la extensión Jupyter o ejecuta estos comandos desde la raíz para abrir JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Elige el kernel del entorno y ejecuta las celdas en orden. Cada cuaderno funciona de forma independiente y utiliza datos simulados.

## Fuentes y licencia

Este proyecto independiente sigue la [serie de Fred Baptiste](https://github.com/fbaptiste/python-deepdive). El primer cuaderno adapta [el original de la clase 7](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/01%20-%20Multi-Line%20Statements%20and%20Strings.ipynb) y detalla los cambios realizados. Los otros tres contienen ejemplos propios. Consulta las [fuentes de las siete lecciones con cuaderno](01-functional-programming/02-a-quick-refresher/README.md) y la [licencia GPL v3](LICENSE).

El proyecto es independiente de Udemy y del instructor. No incluye los videos del curso.
