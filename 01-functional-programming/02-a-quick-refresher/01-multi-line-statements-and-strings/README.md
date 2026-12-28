[← Repaso de fundamentos](../README.md) · [Parte 1](../../README.md) · [Índice general](../../../README.md)

# 01 · Sentencias y cadenas multilínea

*Multi-Line Statements and Strings*

**Parte 1 · Sección 02 · Clase 7**  
**Estado:** Lección concluida · Cuaderno disponible en español

[**Abrir el Jupyter Notebook de la lección →**](./01-multi-line-statements-and-strings.ipynb) · [Cuaderno original de Fred Baptiste](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/01%20-%20Multi-Line%20Statements%20and%20Strings.ipynb)

## ¿Por qué varias líneas de código no siempre generan varias líneas de texto?

Escribir código legible y construir cadenas de texto con el formato correcto son habilidades fundamentales en Python. En esta lección aprenderás a distribuir instrucciones en varios renglones sin alterar su significado y a controlar los espacios y saltos de línea de un texto.

## ¿Qué aprenderás?

- Distinguir entre líneas físicas y líneas lógicas de código.
- Utilizar la continuación implícita con `()`, `[]` y `{}`, y la continuación explícita con una barra invertida (`\`).
- Construir cadenas multilínea y controlar los saltos de línea (`\n`) y la sangría.
- Diferenciar los comentarios de las cadenas de documentación (*docstrings*).
- Comprender la diferencia entre organizar el código y modificar el contenido de una cadena mediante `print()` y `repr()`.

## Del conocimiento a la práctica

El cuaderno reúne la lección en español, una breve ampliación y dos actividades de aprendizaje:

- **Laboratorio de práctica:** predice la salida de una cadena y corrige errores de sintaxis en una lista con comentarios.
- **Aplicación práctica:** construye un informe de voltajes simulados, conservando todas las lecturas y controlando el formato del texto. Refuerza tu aprendizaje adaptándolo a un informe de corrientes.

Estas habilidades son útiles para preparar mensajes, documentar código y presentar resultados de análisis de datos sin recurrir todavía a herramientas más avanzadas.

**Práctica adicional:** aproximadamente 10–15 minutos.

## Ponte a prueba

¿Qué mostrará cada una de estas llamadas a `print()`?

```python
label = (
    "Sensor A: "
    "220 V"
)

report = "Sensor A:\n220 V"

print(label)
print(report)
```

Intenta predecir la salida antes de ejecutar el código. ¿Python añade un salto de línea al separar los literales en distintos renglones?

[**Estudia la lección, resuelve los ejercicios y comprueba tus respuestas en el notebook.**](./01-multi-line-statements-and-strings.ipynb)

---

[Volver a las clases 5–14](../README.md) · [Licencia](../../../LICENSE)
