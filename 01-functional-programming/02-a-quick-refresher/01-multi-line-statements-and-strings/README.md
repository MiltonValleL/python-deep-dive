[← Repaso de fundamentos](../README.md) · [Parte 1](../../README.md) · [Índice general](../../../README.md)

# 01 · Sentencias y cadenas multilínea

**Parte 1 · Sección 02 · Clase 7**  
Cuaderno en español pendiente de publicación · [Consultar el original de Fred Baptiste](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/01%20-%20Multi-Line%20Statements%20and%20Strings.ipynb)

## ¿Por qué dos líneas de código pueden producir una sola línea de texto?

Antes de ejecutar este ejemplo propio, predice cuántas líneas mostrará cada llamada a `print`.

```python
label = (
    "Sensor A: "
    "220 V"
)
report = "Sensor A:\n220 V"

print(label)
print(report)
```

Comprueba tu predicción con `repr(label)` y `repr(report)`. ¿En cuál de las cadenas aparece `\n`? Prueba a quitar el espacio después de los dos puntos en el primer literal. ¿Python añade un espacio al unir los fragmentos?

## Qué incluirá el cuaderno

| Componente | Actividad |
| --- | --- |
| Traducción completa | Seguir la secuencia y los ejemplos originales sobre sentencias y cadenas que ocupan varias líneas. |
| Ampliación | Comparar literales adyacentes, saltos explícitos y cadenas con comillas triples mediante `repr()`. |
| Laboratorio | Predecir una salida, corregir un corchete que quedó dentro de un comentario y construir un texto desde una celda vacía. Las soluciones irán al final. |
| Aplicación | Generar un informe de voltajes simulados con una línea por lectura. |

Para empezar, basta con reconocer cadenas, listas y llamadas a funciones. Puedes retomar los ejemplos que definen funciones después de la clase 10.

## Reto de aplicación

Convierte `[220, 0, 218]` en el siguiente informe. Conserva el orden y el cero. La cadena debe terminar justo después de la última `V`.

```text
220 V
0 V
218 V
```

**Comprueba tu solución** con una lista vacía, que debe producir `""`, y con una sola lectura, que debe producir una línea sin salto final. Usa `repr()` para ver el final exacto de la cadena.

**Para repasar**, cambia los voltajes por corrientes en amperios. Reconstruye el informe sin mirar la solución y explica cómo controlaste los saltos de línea.

[Volver a las clases 5–14](../README.md) · [Licencia](../../../LICENSE)
