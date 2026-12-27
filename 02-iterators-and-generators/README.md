[← Parte 1](../01-functional-programming/README.md) · [Índice general](../README.md) · [Parte 3 →](../03-dictionaries-sets-and-json/README.md)

# Parte 2 · Iteradores y generadores

**Planificada** · Las adaptaciones en español están pendientes de publicación. Puedes consultar los originales en la tabla.

## ¿Cómo procesar un archivo registro por registro?

Imagina que necesitas calcular el promedio de millones de lecturas. Un generador permite consumirlas una a una. Antes de diseñar el cálculo, averigua qué ocurre cuando recorres dos veces el mismo iterador.

Practica primero con una lista, después con `iter()` y finalmente con una función que use `yield`. Aplica lo aprendido al procesamiento por lotes y al cierre de archivos con `with`.

## Mapa de secciones

Los títulos enlazan las secciones originales del Dr. Fred Baptiste y conservan su numeración. Cada lección con material fuente reúne la traducción y el laboratorio en un solo cuaderno. Las ampliaciones y aplicaciones se incorporan cuando ayudan a resolver el problema.

| N.º | Fuente del instructor | Material en español |
| --- | --- | --- |
| 02 | [Secuencias](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2002%20-%20Sequences) | Pendiente |
| 03 | [Proyecto 1](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2003%20-%20Project%201) | Pendiente |
| 04 | [Iterables e iteradores](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2004%20-%20Iterables%20and%20Iterators) | Pendiente |
| 05 | [Proyecto 2](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2005%20-%20Project%202) | Pendiente |
| 06 | [Generadores](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2006%20-%20Generators) | Pendiente |
| 07 | [Proyecto 3](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2007%20-%20Project%203) | Pendiente |
| 08 | [Herramientas de iteración](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2008%20-%20Iteration%20Tools) | Pendiente |
| 09 | [Proyecto 4](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2009%20-%20Project%204) | Pendiente |
| 10 | [Gestores de contexto](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2010%20-%20Context%20Managers) | Pendiente |
| 11 | [Proyecto 5](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2011%20-%20Project%205) | Pendiente |
| 12 | [Corrutinas basadas en generadores](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2012%20-%20Generator%20Based%20Coroutines) | Pendiente |
| 13 | [Proyecto 6](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2013%20-%20Project%206) | Pendiente |
| 14 | [Actualizaciones de Python](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%202/Section%2014%20-%20Python%20Updates) | Pendiente |

## Reto de repaso

Calcula la suma y la cantidad de lecturas en una sola pasada por `iter([220, 0, 218])`. Debes obtener `438` y `3`. Intenta recorrer de nuevo el mismo iterador y explica cómo cambiarías tu diseño si necesitaras una segunda pasada.

[Cómo estudiar y ejecutar los cuadernos](../README.md) · [Licencia](../LICENSE)
