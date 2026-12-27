[← Parte 2](../02-iterators-and-generators/README.md) · [Índice general](../README.md) · [Parte 4 →](../04-object-oriented-programming/README.md)

# Parte 3 · Diccionarios, conjuntos y JSON

**Planificada** · Las adaptaciones en español están pendientes de publicación. Puedes consultar los originales en la tabla.

## ¿Cómo detectar eventos duplicados antes de exportarlos a JSON?

Dos sensores envían registros con el mismo identificador. Antes de construir un diccionario, decide qué harás si los valores coinciden y qué harás si se contradicen. Esa decisión cambia el conjunto de datos que recibirá el modelo.

Combina diccionarios para consultar eventos por identificador y conjuntos para detectar coincidencias. Al volver a leer un archivo JSON, compara tanto los valores como sus tipos.

## Mapa de secciones

Los títulos enlazan las secciones originales del Dr. Fred Baptiste y conservan su numeración. Cada lección con material fuente reúne la traducción y el laboratorio en un solo cuaderno. Las ampliaciones y aplicaciones se incorporan cuando ayudan a resolver el problema.

| N.º | Fuente del instructor | Material en español |
| --- | --- | --- |
| 03 | [Diccionarios](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2003%20-%20Dictionaries) | Pendiente |
| 04 | [Ejercicios de programación](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2004%20-%20Coding%20Exercises) | Pendiente |
| 05 | [Conjuntos](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2005%20-%20Sets) | Pendiente |
| 06 | [Proyecto 1](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2006%20-%20Project%201) | Pendiente |
| 07 | [Serialización y deserialización](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2007%20-%20Serialization%20and%20Deserialization) | Pendiente |
| 08 | [Ejercicios de programación](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2008%20-%20Coding%20Exercises) | Pendiente |
| 09 | [Diccionarios especializados](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2009%20-%20Specialized%20Dictionaries) | Pendiente |
| 10 | [Ejercicios de programación](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2010%20-%20Coding%20Exercises) | Pendiente |
| 11 | [Actualizaciones de Python](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2011%20-%20Python%20Updates) | Pendiente |
| 12 | [Material complementario](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%203/Section%2012%20-%20Extras) | Pendiente |

## Reto de repaso

Procesa los pares `[("A", 220), ("A", 220), ("B", 0), ("A", 221)]`. Distingue una repetición exacta de un conflicto. Explica qué registro guardarías, exporta el resultado a JSON y verifica que el valor de `"B"` siga siendo cero al recuperarlo.

[Cómo estudiar y ejecutar los cuadernos](../README.md) · [Licencia](../LICENSE)
