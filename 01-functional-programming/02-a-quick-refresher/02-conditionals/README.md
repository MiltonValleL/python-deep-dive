[← Repaso de fundamentos](../README.md) · [Parte 1](../../README.md) · [Índice general](../../../README.md)

# 02 · Condicionales

*Conditionals*

**Parte 1 · Sección 02 · Clase 9**

**Estado:** Lección en estudio · Cuaderno disponible en español

**[Abrir el Jupyter Notebook de la lección →](02-conditionals.ipynb)** · [Cuaderno original de Fred Baptiste](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/02%20-%20Conditionals.ipynb)

<br>

## ¿Cómo decide un programa qué instrucciones ejecutar?

No siempre queremos que todas las instrucciones se ejecuten en el mismo orden. Las sentencias condicionales permiten que un programa elija entre distintos caminos según el valor de una condición.

En esta lección aprenderás a clasificar valores por intervalos y seleccionar resultados de manera clara, prestando especial atención a los casos que coinciden exactamente con un límite.

<br>

## ¿Qué aprenderás?

- Utilizar las sentencias `if`, `elif` y `else` para controlar la ejecución.
- Comprender los condicionales anidados y la importancia de la sangría.
- Diferenciar varias sentencias `if` independientes de una cadena `if–elif–else`.
- Establecer condiciones ordenadas y comprobar los casos en los límites de un intervalo.
- Emplear la expresión condicional (*operador ternario*) para seleccionar un valor.
- Distinguir una lectura de cero de un dato ausente representado mediante `None`.

<br>

## Del conocimiento a la práctica

El cuaderno reúne la adaptación en español de la lección, los ocho ejemplos de código originales, las aclaraciones de la explicación del instructor y dos actividades de aprendizaje:

- **Laboratorio de práctica:** corrige el orden de unas condiciones de clasificación y transforma una sentencia `if–else` en una expresión condicional.
- **Aplicación práctica:** clasifica una medición simulada y construye un informe, conservando el dato cero y comprobando los límites exactos. Recupera el uso de cadenas multilínea y los nombres descriptivos de las clases 7 y 8.

**Práctica adicional:** aproximadamente 10–15 minutos. No se necesitan funciones propias, ciclos ni bibliotecas externas.

<br>

## Ponte a prueba

¿Qué salida producirá este código?

```python
value = 10

if value < 5:
    print("Menor que 5")
elif value < 10:
    print("Entre 5 y 10")
else:
    print("Mayor o igual a 10")
```

Predice la salida antes de ejecutarlo. ¿Qué ocurriría si sustituyes el segundo operador `<` por `<=`? ¿Cómo debería cambiar la etiqueta de esa rama para describir correctamente el intervalo?

**[Estudia la lección, resuelve los ejercicios y comprueba las soluciones en el notebook.](02-conditionals.ipynb)**

<br>

---

[← Clase 8 · Nombres de variables](../01a-variable-names/README.md) · [Volver a las clases 5–14](../README.md) · [Licencia del proyecto](../../../LICENSE)

Cuaderno original: Dr. Fred Baptiste · [Licencia GPL v3 del material original](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/LICENSE).
