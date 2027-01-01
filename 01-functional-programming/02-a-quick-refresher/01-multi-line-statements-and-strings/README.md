[← Repaso de fundamentos](../README.md) · [Parte 1](../../README.md) · [Índice general](../../../README.md)

# 01 · Sentencias y cadenas multilínea

*Multi-Line Statements and Strings*

**Parte 1 · Sección 02 · Clase 7**  
**Estado** · Lección concluida · Cuaderno disponible en español

[Abrir el Jupyter Notebook de la lección →](01-multi-line-statements-and-strings.ipynb) · [Cuaderno original de Fred Baptiste](https://github.com/fbaptiste/python-deepdive/blob/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher/01%20-%20Multi-Line%20Statements%20and%20Strings.ipynb)

## ¿Por qué varias líneas de código no siempre generan varias líneas de texto?

Imagina que necesitas mostrar la lectura de un sensor. Antes de ejecutar el código, predice cuántos renglones ocupará cada mensaje.

```python
label = (
    "Sensor A: "
    "220 V"
)

report = "Sensor A:\n220 V"

print(label)
print(report)
```

La primera asignación ocupa cuatro líneas de código. La segunda ocupa una. Para predecir la salida, fíjate en **dónde está el salto de línea**. ¿Separa partes de una expresión o forma parte del texto que guardas?

[Comprueba tu predicción](#ponte-a-prueba) al terminar la lectura.

## ¿Qué aprenderás?

- Distinguir una línea física de una línea lógica y reconocer dónde termina la cabecera de un `if`.
- Escribir la misma condición con continuación explícita e implícita.
- Identificar tokens y comprobar la diferencia entre `NL` y `NEWLINE`.
- Controlar los espacios, los saltos de línea y la sangría de una cadena con ayuda de `print()` y `repr()`.
- Distinguir un comentario de una cadena de documentación (*docstring*).

## 1. Líneas físicas y líneas lógicas

Una **línea física** (*physical line*) es un renglón del archivo de código fuente. Si el editor ajusta visualmente una línea larga al ancho de la ventana, el archivo sigue teniendo la misma cantidad de líneas físicas.

Una **línea lógica** (*logical line*) puede abarcar una o varias líneas físicas. Python aplica las reglas de **unión de líneas** (*line joining*) para saber qué renglones pertenecen a la misma línea lógica.

```python
total = (
    10
    + 20
)
print(total)
```

| Fragmento | Líneas físicas | Líneas lógicas | ¿Qué ocurre? |
|---|---:|---:|---|
| Asignación a `total` | 4 | 1 | El paréntesis abierto permite continuar la expresión. |
| `print(total)` | 1 | 1 | La llamada completa ocupa un solo renglón. |

Python evalúa la suma y muestra `30`. Escribir `total = 10 + 20` produce el mismo resultado. La equivalencia nos ayuda a leer el código, aunque Python conserva información sobre la posición original de sus componentes.

## 2. Dos formas de continuar una condición

### Ejemplo 1 · Continuación explícita con `\`

```python
a = 10
b = 20
c = 30

if a > 5 \
        and b > 10 \
        and c > 20:
    print("yes!!")
```

**Salida**

```text
yes!!
```

- La barra invertida (*backslash*) indica que la línea lógica continúa en el siguiente renglón. Python elimina la barra y el salto de línea que la sigue al unir las líneas.
- La barra debe quedar **inmediatamente antes del salto de línea**. Un espacio o un comentario después de ella provoca un `SyntaxError`.
- Las tres comparaciones son verdaderas. La última se cumple porque `30 > 20`.

### Ejemplo 2 · De la continuación explícita a la implícita con `()`

```python
a, b, c = 10, 20, 20

if (
    a > 5
    and b > 10
    and c > 20  # El límite queda excluido.
):
    print("yes!!")
else:
    print("No se cumplen las tres condiciones.")
```

**Salida**

```text
No se cumplen las tres condiciones.
```

- Mientras el paréntesis permanece abierto, Python permite continuar la condición en otro renglón. Por eso podemos quitar las barras invertidas y añadir un comentario junto a la última comparación.
- La cabecera comprende desde `if (` hasta `):`. El `print()` que le sigue ya pertenece a otra línea lógica, dentro del bloque.
- El resultado cambia porque ahora `c` vale `20`. La expresión `20 > 20` es falsa.

> **Prueba a cambiar una sola cosa.** En el segundo ejemplo, sustituye el valor de `c` por `30` y conserva los paréntesis. Volverás a obtener `yes!!`. Así puedes separar el efecto de cambiar los datos del efecto de distribuir la condición en varias líneas.

La continuación implícita también funciona con corchetes y llaves. En estos ejemplos, las comas separan los elementos y los saltos de línea facilitan la lectura.

```python
voltages = [
    220,  # Primera lectura
    218,  # Segunda lectura
]

units = {
    "voltage": "V",
    "current": "A",
}
```

La [guía de estilo PEP 8](https://peps.python.org/pep-0008/#maximum-line-length) recomienda preferir la continuación implícita cuando sea posible. Permite añadir comentarios y líneas en blanco dentro de los delimitadores sin tener que mantener una barra al final de cada renglón.

## 3. Ampliación · ¿Cómo reconoce Python el final de una línea lógica?

Durante el **análisis léxico** (*lexical analysis*), Python lee el código fuente y genera una secuencia de **tokens** o unidades léxicas. El analizador sintáctico (*parser*) utiliza esa secuencia para comprobar cómo encajan las piezas según la gramática de Python.

Hay dos preguntas distintas que conviene hacerse al leer un ejemplo.

| Pregunta | Concepto | Qué describe |
|---|---|---|
| ¿Qué renglones forman una misma línea lógica? | Unión de líneas (*line joining*) | Las reglas de continuación explícita e implícita. |
| ¿Qué unidades reconoce Python en el código? | Tokenización (*tokenization*) | La identificación de nombres, números, operadores y otras unidades, incluido el final de una línea lógica. |

### Una línea lógica puede contener muchos tokens

```python
a = 10 + 20
```

El módulo estándar `tokenize` permite observar las unidades de esta asignación. La tabla muestra los tokens hasta el final de la línea lógica.

| Texto del código | Tipo en `tokenize` | Interpretación |
|---|---|---|
| `a` | `NAME` | Nombre de la variable. |
| `=` | `OP` | Símbolo de asignación. |
| `10` | `NUMBER` | Literal numérico. |
| `+` | `OP` | Operador de suma. |
| `20` | `NUMBER` | Literal numérico. |
| Fin de la línea | `NEWLINE` | Termina la línea lógica. |

El tokenizador reconoce `10`, `+` y `20` por separado. El cálculo del resultado corresponde a otra etapa. Incluso si escribes todo en un solo renglón, Python sigue tokenizando el código.

### ¿Qué diferencia hay entre `NL` y `NEWLINE`?

- **`NL`** indica un salto de línea que deja abierta la línea lógica, como ocurre dentro de los paréntesis del segundo ejemplo. El analizador sintáctico lo ignora. También puede aparecer en líneas vacías o que solo contienen un comentario.
- **`NEWLINE`** marca el final de una línea lógica. En las dos cabeceras del `if` aparece justo después de los dos puntos.

Volvamos al segundo ejemplo. Numeramos únicamente los renglones de la cabecera para ver qué registra `tokenize`.

| Renglón | Fragmento | Tipos de token antes del salto | Salto |
|---:|---|---|---|
| 1 | `if (` | `NAME` · `OP` | `NL` |
| 2 | `a > 5` | `NAME` · `OP` · `NUMBER` | `NL` |
| 3 | `and b > 10` | `NAME` · `NAME` · `OP` · `NUMBER` | `NL` |
| 4 | `and c > 20  # El límite queda excluido.` | `NAME` · `NAME` · `OP` · `NUMBER` · `COMMENT` | `NL` |
| 5 | `):` | `OP` · `OP` | `NEWLINE` |

¿Por qué aparece `NAME` para `if` y `and`? El módulo `tokenize` agrupa bajo esa etiqueta los identificadores y las palabras clave. La gramática distingue sus funciones. El módulo también expone los comentarios como `COMMENT`, aunque estos no intervienen en la evaluación de la condición.

### Comparación de las dos cabeceras

| Forma de continuación | Líneas físicas | Líneas lógicas | `NL` | `NEWLINE` |
|---|---:|---:|---:|---:|
| Explícita con `\` | 3 | 1 | 0 | 1 |
| Implícita con `()` | 5 | 1 | 4 | 1 |

En la primera cabecera, Python elimina cada barra invertida junto con el salto que le sigue. En la segunda, `tokenize` conserva los cuatro saltos intermedios como `NL`. En ambos casos hay **un solo `NEWLINE`**. Los recuentos corresponden a estas cabeceras concretas y excluyen las asignaciones, los bloques y el `else`.

<details>
<summary><strong>Experimento opcional · Observa los tokens en Jupyter</strong></summary>

Copia este bloque en una celda nueva. Solo necesitas la biblioteca estándar de Python. Antes de ejecutarlo, predice en qué renglón aparecerá el primer `NEWLINE` de cada ejemplo.

```python
from io import StringIO
import tokenize

explicit = r"""if a > 5 \
        and b > 10 \
        and c > 20:
    print("yes!!")
"""

implicit = """if (
    a > 5
    and b > 10
    and c > 20  # El límite queda excluido.
):
    print("yes!!")
"""

for title, source in [("Explícita", explicit), ("Implícita", implicit)]:
    print(title)
    for item in tokenize.generate_tokens(StringIO(source).readline):
        if item.type in (tokenize.NL, tokenize.NEWLINE):
            print(item.start[0], tokenize.tok_name[item.type])
        if item.type == tokenize.NEWLINE:
            break
```

**Salida esperada**

```text
Explícita
3 NEWLINE
Implícita
1 NL
2 NL
3 NL
4 NL
5 NEWLINE
```

- El prefijo `r` de la primera cadena conserva las barras invertidas y los saltos de línea del código que queremos analizar.
- `StringIO(source).readline` permite leer la cadena renglón por renglón. `generate_tokens()` inspecciona el código sin ejecutar el `if`.
- `item.start[0]` indica el número de línea física donde empieza el token. `tok_name` permite consultar el nombre de su tipo.
- `break` detiene la inspección al terminar la cabecera. Si lo quitas junto con su `if`, también verás el `NEWLINE` del `print()`.

Para ver **todos** los tokens de la cabecera con paréntesis, ejecuta esta segunda celda después de la anterior. Observa cómo aparece el comentario del cuarto renglón.

```python
for item in tokenize.generate_tokens(StringIO(implicit).readline):
    print(item.start[0], tokenize.tok_name[item.type], repr(item.string))
    if item.type == tokenize.NEWLINE:
        break
```

</details>

## 4. ¿Cuándo forma parte del texto un salto de línea?

En el ejemplo del sensor, los paréntesis permiten distribuir la asignación en varios renglones. Dentro de ellos, Python **concatena los literales de cadena adyacentes**. El espacio entre el nombre del sensor y el voltaje procede del final de `"Sensor A: "`. Si lo quitas, obtendrás `"Sensor A:220 V"`.

Para incluir un salto en el valor de una cadena puedes usar la secuencia de escape `\n` o escribir un salto real dentro de comillas triples.

```python
with_escape = "Sensor A:\n220 V"
with_triple_quotes = """Sensor A:
220 V"""

print(with_escape == with_triple_quotes)
print(with_triple_quotes)
print(repr(with_triple_quotes))
```

**Salida**

```text
True
Sensor A:
220 V
'Sensor A:\n220 V'
```

- `print()` muestra el contenido de la cadena y, por defecto, añade un salto al final de la impresión.
- `repr()` devuelve una representación que permite ver caracteres como `\n`. Es útil para localizar un espacio o un salto inesperado sin modificar el valor original.
- Las comillas triples conservan los espacios escritos dentro de la cadena. Si añades cuatro espacios antes de `220 V`, la comparación dará `False`.

| Lo que observas | Dónde aparece | Qué significa |
|---|---|---|
| `NL` | En la salida de `tokenize` | Un salto físico que no termina la línea lógica. |
| `NEWLINE` | En la salida de `tokenize` | El final de una línea lógica de código. |
| `\n` | Dentro de un literal ordinario como `"A\nB"` | Una secuencia de escape que introduce un salto en el valor del texto. |

**Conexión con los tokens.** En `label`, el módulo identifica dos tokens `STRING` que se concatenan en un único valor. En `with_triple_quotes`, un solo token `STRING` abarca dos líneas físicas. El salto dentro de ese literal pertenece al texto y queda dentro del mismo token.

## 5. Comentarios y cadenas de documentación

Las comillas triples delimitan cadenas. Su posición en el código determina si una cadena sirve como *docstring*.

```python
def format_voltage(value):
    """Devuelve una lectura de voltaje con su unidad."""
    # La fuente ya entrega el valor en voltios.
    return f"{value} V"

print(format_voltage(220.5))
print(format_voltage.__doc__)
```

**Salida**

```text
220.5 V
Devuelve una lectura de voltaje con su unidad.
```

- El comentario comienza con `#` fuera de una cadena y termina al final de la línea física.
- Un literal de cadena situado como primera sentencia de una función, método, clase o módulo puede servir como *docstring*. En este ejemplo consultamos la documentación mediante `format_voltage.__doc__`.
- Si necesitas un comentario que ocupe varias líneas, utiliza `#` en cada una. Las comillas triples por sí solas no convierten el texto en un comentario.

## Del conocimiento a la práctica

El [cuaderno de la lección](01-multi-line-statements-and-strings.ipynb) reúne la explicación en español, una ampliación y dos actividades. Reserva unos **10–15 minutos** para la práctica adicional.

1. **Laboratorio de práctica.** Predice la salida de una cadena y corrige la sintaxis de una lista con comentarios. Comprueba qué separa los elementos de la lista.
2. **Aplicación práctica.** Construye un informe de voltajes simulados. Conserva el orden y las lecturas repetidas. Usa `repr()` para revisar los saltos de línea y `print()` para comprobar la presentación. Después adapta el informe a lecturas de corriente.

## Ponte a prueba

Vuelve al [ejemplo del sensor](#por-qué-varias-líneas-de-código-no-siempre-generan-varias-líneas-de-texto). Intenta responder sin ejecutar el código.

1. ¿Cuántos renglones imprime `print(label)`? ¿Y `print(report)`?
2. ¿Qué ocurre si añades una coma después de `"Sensor A: "` dentro de los paréntesis?
3. ¿Cuántos tokens `NEWLINE` corresponden a la cabecera del `if` con paréntesis? ¿Qué ocurre si cambias `c` de `20` a `30`?
4. ¿Cómo explicarías con tus palabras la diferencia entre unión de líneas y tokenización?

<details>
<summary><strong>Ver respuestas y explicación</strong></summary>

**1.** La primera llamada muestra un renglón y la segunda muestra dos. Juntas producen esta salida.

```text
Sensor A: 220 V
Sensor A:
220 V
```

Los literales adyacentes de `label` forman una sola cadena sin salto interno. En `report`, la secuencia `\n` separa el nombre del sensor y la lectura.

**2.** La coma separa dos elementos. El valor de `label` pasa a ser la tupla `("Sensor A: ", "220 V")`. Al imprimirla verás `('Sensor A: ', '220 V')`.

**3.** La cabecera tiene un único `NEWLINE` en ambos casos. Cambiar el valor de `c` modifica el resultado de la comparación, pero conserva la estructura de la cabecera.

**4.** La unión de líneas explica cómo varios renglones pueden formar una misma línea lógica. La tokenización identifica las unidades del código, entre ellas la marca que señala dónde termina esa línea lógica.

</details>

## Referencias

- [Python · Análisis léxico y estructura de línea](https://docs.python.org/es/3/reference/lexical_analysis.html#line-structure)
- [Python · Tipos de tokens](https://docs.python.org/3/library/token.html) y [módulo `tokenize`](https://docs.python.org/es/3/library/tokenize.html)
- [Python · Concatenación de literales de cadena](https://docs.python.org/3/reference/expressions.html#string-literal-concatenation)
- [PEP 8 · Continuación de líneas y legibilidad](https://peps.python.org/pep-0008/#maximum-line-length)
- [PEP 257 · Convenciones para cadenas de documentación](https://peps.python.org/pep-0257/#what-is-a-docstring)

---

[Estudia la lección y resuelve los ejercicios en el notebook →](01-multi-line-statements-and-strings.ipynb)

[Volver a las clases 5–14](../README.md) · [Licencia](../../../LICENSE)
