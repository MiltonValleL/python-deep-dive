[← Repaso de fundamentos](../README.md) · [Parte 1](../../README.md) · [Índice general](../../../README.md)

# 08 · Nombres de variables

*Variable Names*

**Parte 1 · Sección 02 · Clase 8**  
**Estado:** Lección concluida · Desarrollo teórico y práctica disponibles en español

**Curso:** Python 3: Deep Dive — Part 1 (Functional)  
**Instructor:** Dr. Fred Baptiste  
**Proyecto de estudio:** Milton Valle Lora · Data Science by Doing

[Material original de la sección](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher) · [PEP 8 — Guía de estilo de Python](https://peps.python.org/pep-0008/#naming-conventions)

> Esta clase no dispone de un Jupyter Notebook original. Por ello, el presente documento constituye la lección completa en español: desarrolla los conceptos del video, aporta ejemplos de código y reúne una breve práctica con soluciones. La numeración del título corresponde a la clase del curso, no a un cuaderno original.

## ¿Por qué importa cómo nombramos nuestras variables?

Un programa puede funcionar correctamente y, aun así, resultar difícil de entender. Elegir nombres apropiados permite comunicar qué representa cada dato, qué hace una función o qué tipo de elemento estamos utilizando, incluso antes de leer su implementación.

Por ejemplo, considera estas dos maneras de expresar una misma idea:

```python
v = 220
```

```python
voltage_v = 220
```

Ambas asignaciones son válidas, pero la segunda comunica que el valor corresponde a un voltaje expresado en voltios. En un proyecto de Data Science o Machine Learning, esta precisión ayuda a interpretar los datos, revisar código y evitar confusiones entre magnitudes, métricas o unidades.

### ¿Qué aprenderás?

- Distinguir entre un **identificador válido** y un **nombre bien elegido**.
- Comprender por qué Python distingue entre letras mayúsculas y minúsculas.
- Aplicar las reglas sintácticas para crear identificadores y reconocer las palabras reservadas.
- Interpretar las convenciones relacionadas con los guiones bajos: `_name`, `__name` y `__name__`.
- Aplicar las recomendaciones de PEP 8 al nombrar paquetes, módulos, clases, funciones, variables y constantes.
- Elegir nombres descriptivos y coherentes en pequeños programas.

<br><br>

---

## 1. Identificadores y sensibilidad a mayúsculas y minúsculas

Un **identificador** (*identifier*) es un nombre utilizado para referirse a un elemento dentro del código. Las variables son un caso particular: también se utilizan identificadores para nombrar funciones, clases, módulos y otros elementos.

Al escribir `my_var = 10`, el nombre `my_var` queda asociado al objeto que representa el entero `10`.

Python es un lenguaje **sensible a mayúsculas y minúsculas** (*case-sensitive*). Por tanto, cambiar la capitalización de un nombre puede producir un identificador diferente, aunque todas las letras sean las mismas.

<br>

### Ejemplo: identificadores diferentes

```python
myvar = 10
myVar = 20

ham = "a"
Ham = "b"

print(myvar, myVar)
print(ham, Ham)
```

**Salida:**

```text
10 20
a b
```

**Explicación:**

- `myvar` y `myVar` son identificadores diferentes.
- `ham` y `Ham` también son diferentes.
- Cada nombre puede asociarse a un valor independiente; asignar uno no modifica automáticamente el otro.

Aunque Python permite que coexistan, **no suele ser recomendable distinguir variables únicamente mediante la capitalización**. La diferencia puede resultar difícil de detectar cuando otra persona lee el programa.

Hay situaciones en las que la capitalización aporta información: por ejemplo, un nombre como `Account` puede designar una clase y `account` una variable que hace referencia a una instancia. Veremos las clases más adelante.

<br><br>

---

## 2. Reglas obligatorias para nombrar identificadores

Python impone reglas que determinan si un identificador puede utilizarse en el código. No deben confundirse con las convenciones de estilo, que son recomendaciones para mejorar la legibilidad.

<br>

### 2.1. Caracteres permitidos

Si nos limitamos al conjunto habitual de caracteres ASCII, un identificador:

1. Debe comenzar con una letra (`a`–`z` o `A`–`Z`) o con un guion bajo (`_`).
2. Puede continuar con letras, guiones bajos y dígitos (`0`–`9`).
3. No puede comenzar con un dígito ni contener espacios, guiones medios u otros símbolos no permitidos.

| Identificador | ¿Válido? | Motivo |
| --- | :---: | --- |
| `var` | Sí | Comienza con una letra. |
| `my_var` | Sí | Utiliza un guion bajo entre palabras. |
| `index1` | Sí | El dígito aparece después de una letra. |
| `index_1` | Sí | Combina letras, un guion bajo y un dígito. |
| `_var` | Sí | Puede comenzar con un guion bajo. |
| `__var` | Sí | Puede comenzar con dos guiones bajos. |
| `__var__` | Sí | Puede comenzar y terminar con dos guiones bajos. |
| `1index` | No | Comienza con un dígito. |
| `my var` | No | Contiene un espacio. |
| `my-var` | No | El guion medio se interpreta como operador de resta. |
| `price$` | No | Contiene un símbolo no permitido. |

Los nombres `_var`, `__var` y `__var__` son sintácticamente válidos, pero tienen implicaciones específicas que estudiaremos en la sección 3.

**Ejemplo de asignaciones válidas:**

```python
var = 10
my_var = 20
index1 = 1
index_1 = 2

print(var, my_var, index1, index_1)
```

**Salida:**

```text
10 20 1 2
```

**Ejemplos deliberadamente incorrectos (no ejecutar junto al resto del código):**

```text
1index = 10
my var = 20
my-var = 30
```

Las asignaciones anteriores producen un `SyntaxError`. El problema está en la escritura de los identificadores o de las expresiones que intentan usarse como destino de la asignación, no en los valores asignados.

<br>

### 2.2. Identificadores Unicode

La regla basada en letras ASCII es una simplificación útil. Python 3 también admite determinados caracteres Unicode en los identificadores, entre ellos muchas letras con acentos y caracteres de otros alfabetos.

```python
tensión = 220
π = 3.14159

print(tensión)
print(π)
```

**Salida:**

```text
220
3.14159
```

Estos nombres son válidos. Sin embargo, no todos los caracteres Unicode están permitidos; Python aplica reglas específicas para determinar qué caracteres pueden aparecer al comienzo o en el resto del nombre.

En proyectos colaborativos, resulta práctico utilizar identificadores en inglés y caracteres ASCII siempre que sea posible:

- Facilita la escritura con diferentes teclados.
- Reduce confusiones entre caracteres visualmente similares.
- Mantiene la coherencia con bibliotecas y documentación técnica en inglés.

> Unicode es compatible con Python. Preferir nombres ASCII en nuestros proyectos es una decisión de estilo, no una prohibición del lenguaje.

<br>

### 2.3. Palabras reservadas (*keywords*)

Algunas palabras tienen un significado específico dentro de la gramática de Python. Estas son las **palabras reservadas** y no pueden utilizarse como nombres de variables, funciones o clases.

Algunos ejemplos son:

| Grupo | Palabras reservadas |
| --- | --- |
| Literales especiales | `None`, `True`, `False` |
| Operadores lógicos | `and`, `or`, `not` |
| Condicionales | `if`, `elif`, `else` |
| Funciones | `def`, `lambda`, `return` |
| Pertenencia e identidad | `in`, `is` |
| Manejo de excepciones | `try`, `except`, `finally` |

Por ejemplo, `class` no puede utilizarse como identificador de una variable.

**Incorrecto (produce un error de sintaxis):**

```text
class = "positive"
```

**Correcto:**

```python
class_label = "positive"

print(class_label)
```

**Salida:**

```text
positive
```

El número de palabras reservadas puede evolucionar con las versiones de Python. No es necesario memorizarlas todas: la biblioteca estándar incluye el módulo `keyword`, que permite consultar las correspondientes a tu intérprete.

**Consulta opcional:**

```python
import keyword

print(keyword.kwlist)
```

La salida es la lista de palabras reservadas en la versión de Python instalada. Algunas versiones también tienen *soft keywords*: palabras con significado especial únicamente en determinados contextos sintácticos, como `match` y `case`. No son palabras reservadas en todos los contextos.

<br><br>

---

## 3. Convenciones relacionadas con los guiones bajos

La posición y cantidad de guiones bajos de un identificador pueden comunicar información importante al lector. En ciertos contextos, además, afectan el comportamiento del intérprete.

| Patrón | Significado o comportamiento habitual |
| --- | --- |
| `name` | Identificador ordinario. |
| `_name` | Nombre de uso interno o no público. |
| `__name` | Posible transformación del nombre dentro de una clase (*name mangling*). |
| `__name__` | Patrón asociado a nombres especiales definidos por Python o documentados como tales. |

<br>

### 3.1. Un guion bajo al inicio: `_name`

Un identificador que comienza con un único guion bajo indica, **por convención**, que se trata de un elemento interno de un módulo, clase o implementación, no destinado a ser utilizado directamente por quienes consumen su interfaz pública.

```python
_my_var = 100

print(_my_var)
```

**Salida:**

```text
100
```

Como se observa, Python no impide acceder a la variable. El guion bajo inicial no establece por sí mismo una restricción de acceso o un mecanismo de seguridad.

Existe, sin embargo, un comportamiento concreto al importar nombres de un módulo.

Imagina un archivo llamado `utilities.py` con el siguiente contenido:

```python
public_value = 10
_internal_value = 20
```

En otro archivo del mismo directorio:

```python
from utilities import *

print(public_value)
```

**Salida:**

```text
10
```

Por defecto, la importación con asterisco (`from utilities import *`) no incorpora los nombres que empiezan con un guion bajo. Si intentaras utilizar `_internal_value` en un proceso nuevo tras esa importación, obtendrías un `NameError`.

En cambio, es posible acceder explícitamente al nombre:

```python
import utilities

print(utilities._internal_value)
```

**Salida:**

```text
20
```

**Explicación:**

- `_internal_value` sigue existiendo dentro del módulo.
- El prefijo expresa que no forma parte de la interfaz pública prevista.
- Una importación explícita como `from utilities import _internal_value` también puede funcionar.
- Si el módulo define una lista `__all__`, esta determina qué nombres exporta la importación con asterisco; podría incluir incluso un nombre precedido por guion bajo.

> Estos fragmentos ilustran el efecto de la convención, no recomiendan usar importaciones con asterisco. Estudiaremos los módulos y las importaciones en profundidad más adelante.

<br>

### 3.2. Dos guiones bajos al inicio: `__name`

Cuando se utiliza un identificador que empieza con dos o más guiones bajos, pero no termina con dos o más, **dentro de una definición de clase**, Python puede transformar automáticamente ese nombre.

Este mecanismo se denomina ***name mangling***, o transformación de nombres.

Por ejemplo, en una clase denominada `Account`, un atributo llamado `__balance` se transforma normalmente en `_Account__balance`. Si una clase derivada utiliza también `__balance`, su nombre se transforma de acuerdo con el nombre de esa otra clase.

El objetivo principal es reducir las colisiones accidentales entre atributos de clases base y clases derivadas (herencia).

**Vista preliminar — no es necesario dominar todavía las clases:**

```python
class Account:
    __balance = 100


class SavingsAccount(Account):
    __balance = 200


print(SavingsAccount._Account__balance)
print(SavingsAccount._SavingsAccount__balance)
```

**Salida:**

```text
100
200
```

**¿Qué debemos observar?**

- Las dos clases utilizan el identificador `__balance` en sus definiciones.
- Python lo transforma utilizando el nombre de la clase correspondiente.
- En consecuencia, ambos atributos pueden coexistir sin que el de la clase derivada sustituya accidentalmente al de la clase base.

Esta transformación no hace que el atributo sea verdaderamente privado: los nombres transformados existen y, como demuestra el ejemplo, pueden consultarse directamente. Tampoco se aplica automáticamente a una variable ordinaria situada fuera de una clase.

> Retomaremos esta convención durante el estudio de clases, atributos y herencia. Por ahora, basta con reconocer su finalidad y no utilizarla arbitrariamente.

<br>

### 3.3. Dos guiones bajos al inicio y al final: `__name__`

La combinación de dos guiones bajos a cada lado recibe habitualmente el nombre de *dunder* (*double underscore*).

Python emplea este patrón en numerosos nombres especiales. Algunos aparecen automáticamente y otros son métodos que el programador puede implementar para participar en el modelo de datos del lenguaje.

| Nombre especial | Finalidad |
| --- | --- |
| `__init__` | Inicializar una instancia después de que se haya creado. |
| `__lt__` | Implementar el comportamiento de una comparación de tipo «menor que» (*less than*). |

Por ejemplo, cuando se evalúa una comparación como `x < y`, Python puede recurrir al método especial `__lt__` del primer operando, pasándole el segundo. El protocolo de comparación puede considerar también el método reflejado `__gt__` del otro objeto, según los tipos y las respuestas de los métodos.

```python
x = 3
y = 5

print(x < y)
print(x.__lt__(y))
```

**Salida:**

```text
True
True
```

En este ejemplo con enteros, la operación de comparación y la llamada explícita producen el mismo resultado. En el código cotidiano, utilizaremos preferentemente el operador `<`; el método permite entender el mecanismo subyacente.

Cuando más adelante estudiemos clases propias, veremos cómo definir `__init__` para establecer valores iniciales de una instancia y otros métodos especiales para proporcionar comportamientos reconocibles por Python.

**Recomendación importante:** no inventar nombres como `__my_custom_value__` para variables o métodos ordinarios. Aunque puedan ser sintácticamente válidos, podrían entrar en conflicto con futuras definiciones especiales del lenguaje o de una biblioteca. Utiliza los nombres especiales documentados y únicamente para su propósito previsto.

<br><br>

---

## 4. Convenciones de nomenclatura según PEP 8

[PEP 8](https://peps.python.org/pep-0008/) es una guía de estilo de referencia en el ecosistema Python. Sus recomendaciones abarcan aspectos como la indentación, la organización del código, los espacios, los comentarios y la nomenclatura.

En esta clase estudiaremos las convenciones de nombres para los principales elementos de un programa.

<br>

### 4.1. Paquetes (*packages*)

Un paquete permite organizar módulos relacionados. Para nombrarlos se recomiendan nombres breves, en minúsculas y, preferiblemente, sin guiones bajos.

**Ejemplos:**

- `utilities`
- `preprocessing`

Evitar guiones bajos es una preferencia para los nombres de paquetes, no una condición necesaria para que Python pueda importarlos.

<br>

### 4.2. Módulos (*modules*)

Un módulo puede ser, por ejemplo, un archivo Python que contiene código reutilizable. Su nombre debería ser breve, expresarse en minúsculas y puede incluir guiones bajos para facilitar la lectura.

**Ejemplos:**

- `db_utils.py`
- `dbutils.py`
- `data_cleaning.py`

Ambas variantes del primer concepto son válidas; `db_utils` puede resultar más fácil de leer. La extensión `.py` forma parte del nombre del archivo, no del identificador del módulo utilizado en una importación.

<br>

### 4.3. Clases (*classes*)

Para los nombres de clases se recomienda el estilo **CapWords** (también conocido como *PascalCase* o *UpperCamelCase*).

- Cada palabra comienza con mayúscula, incluida la primera.
- Las palabras se unen sin guiones bajos.

**Ejemplos:** `Account`, `BankAccount`, `DataValidator`.

Así, un lector familiarizado con esta convención puede reconocer que `BankAccount` probablemente representa una clase.

<br>

### 4.4. Funciones y métodos (*functions and methods*)

Las funciones y los métodos suelen nombrarse en minúsculas, separando las palabras mediante guiones bajos. Este estilo recibe el nombre de **snake_case**.

**Ejemplos:** `open_account`, `clean_data`, `calculate_mean`.

Es útil elegir nombres que expresen acciones: por ejemplo, `open_account` comunica mejor una operación que un nombre genérico como `action`. Los métodos especiales documentados, como `__init__`, siguen su propia convención.

<br>

### 4.5. Variables (*variables*)

Para las variables se aplica el mismo estilo general de las funciones: minúsculas y palabras separadas por guiones bajos.

```python
account_id = 1001
sample_count = 250
voltage_v = 220

print(account_id, sample_count, voltage_v)
```

**Salida:**

```text
1001 250 220
```

Un buen nombre debe representar el significado del dato. En `sample_count`, por ejemplo, es razonable inferir que la variable indica la cantidad de muestras.

<br>

### 4.6. Constantes (*constants*)

Los nombres de constantes suelen escribirse en mayúsculas y con guiones bajos entre palabras. Este estilo también se conoce como **UPPER_SNAKE_CASE**. PEP 8 recomienda declarar habitualmente las constantes a nivel de módulo.

```python
MIN_APR = 0.05
RANDOM_SEED = 42

print(MIN_APR, RANDOM_SEED)
```

**Salida:**

```text
0.05 42
```

Aquí, `MIN_APR` podría representar una tasa porcentual anual mínima (*minimum annual percentage rate*) expresada en forma decimal, y `RANDOM_SEED` un valor fijo de configuración. Son ejemplos ilustrativos.

Python no impide reasignar automáticamente un nombre escrito en mayúsculas:

```python
MAX_SAMPLES = 1000
MAX_SAMPLES = 2000

print(MAX_SAMPLES)
```

**Salida:**

```text
2000
```

El nombre comunica la intención de mantener ese valor constante, pero las mayúsculas no lo hacen inmutable ni impiden que el nombre se asocie a otro objeto.

<br>

### 4.7. Tabla de referencia rápida

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Paquete | Minúsculas; preferiblemente sin guiones bajos | `utilities` |
| Módulo | Minúsculas; guiones bajos si mejoran la lectura | `db_utils` |
| Clase | `PascalCase` / `CapWords` | `BankAccount` |
| Función o método ordinario | `snake_case` | `open_account` |
| Variable | `snake_case` | `account_id` |
| Constante | `UPPER_SNAKE_CASE` | `MIN_APR` |

<br><br>

---

## 5. Reglas frente a convenciones: legibilidad y consistencia

Es fundamental distinguir entre aquello que el lenguaje exige y aquello que la comunidad recomienda.

| Aspecto | Regla sintáctica | Convención de estilo |
| --- | --- | --- |
| Cumplimiento | Obligatorio | Recomendado |
| Si no se respeta | Puede impedir que el código sea interpretado | El código puede funcionar, pero perder legibilidad o coherencia |
| Ejemplo | `2samples` no puede ser un nombre de variable | `SampleCount` podría ser una variable válida, aunque se prefiera `sample_count` |

PEP 8 no es un reglamento que deba aplicarse de manera mecánica. El instructor recupera una idea de Ralph Waldo Emerson: la consistencia rígida, sin considerar el contexto, puede resultar contraproducente.

Una guía de estilo debe servir a la claridad del código. En la práctica:

- Mantén la coherencia con las convenciones del proyecto en el que trabajas.
- Adapta los nombres cuando la compatibilidad con una interfaz existente lo requiera.
- No cambies una interfaz pública simplemente para imponer un estilo si con ello rompes código que depende de ella.
- Cuando puedas elegir libremente, adopta PEP 8 como punto de partida.

> El objetivo principal no es seguir una convención por obligación, sino facilitar que las personas comprendan el código y puedan mantenerlo. Un nombre bien elegido permite anticipar el significado de un elemento sin examinar toda su implementación.

<br><br>

---

## 6. Ampliación · Nombres descriptivos en Data Science y ML Engineering

Las reglas y convenciones anteriores determinan qué nombres podemos crear y cómo escribirlos. Una tercera habilidad consiste en decidir **qué información debería comunicar el nombre**.

<br>

### 6.1. Nombrar por significado, no solo por tipo

| Nombre poco informativo | Nombre más descriptivo | Información que aporta |
| --- | --- | --- |
| `v` | `voltage_v` | Magnitud y unidad. |
| `n` | `sample_count` | Cantidad de muestras. |
| `err` | `validation_error` | Error correspondiente a la validación. |
| `val` | `accuracy_score` | Resultado de una métrica específica. |
| `limit` | `MAX_SAMPLES` | Límite de muestras previsto como constante. |

El contexto y la brevedad también importan: `x` e `y` pueden ser apropiados en una ecuación corta cuando su significado es evidente. En un programa extenso, nombres más específicos reducen ambigüedades.

<br>

### 6.2. Evitar ocultar nombres incorporados

No todos los nombres especiales del lenguaje son palabras reservadas. Identificadores como `list`, `sum` o `str` corresponden a objetos incorporados (*built-ins*). Python permite utilizarlos como nombres de variables, pero una asignación puede ocultar su significado original en el ámbito actual.

```python
# Nombre poco recomendable: oculta el nombre incorporado sum.
sum = 150
```

Si después intentas llamar a `sum([10, 20])` en ese mismo ámbito, Python tratará de llamar al entero `150`, lo que provoca un `TypeError`.

**Alternativa recomendada (en un entorno limpio):**

```python
total = 150

print(total)
print(sum([10, 20]))
```

**Salida:**

```text
150
30
```

En esta etapa basta con evitar asignar variables con nombres de funciones y tipos incorporados habituales. Estudiaremos los ámbitos de nombres con más detalle posteriormente.

<br><br>

---

## 7. Laboratorio de práctica

Resuelve los retos en un archivo temporal de Python o en una celda de Jupyter. Intenta responder antes de abrir las soluciones. No necesitas implementar clases, funciones ni bucles para completar la práctica.

**Tiempo orientativo de práctica adicional:** 10–15 minutos.

<br>

### Reto 1 · Identificadores y convenciones

**Entrada**

Los siguientes nombres propuestos para un programa:

```text
sensor_1
1sensor
SensorID
class
_reading
__value
__reading__
reading-v
MAX_VOLTAGE_V
my var
```

**Qué debes hacer**

- Clasifica cada nombre como válido o no válido para una variable ordinaria.
- Explica el motivo de los nombres que no sean válidos.
- Entre los válidos, identifica cuáles convendría modificar por estilo o reservar para un contexto especial.

**Ejemplo**

`sensor_id` es válido y apropiado para una variable ordinaria; `sensor id` no es válido porque contiene un espacio.

**Salida esperada**

Una clasificación con **6 nombres válidos y 4 no válidos**, y una recomendación de uso para los nombres especiales.

**Comprobación**

Compara tus respuestas con la solución. No confundas una recomendación de PEP 8 con una restricción sintáctica.

<br>

### Reto 2 · Sensibilidad a mayúsculas y minúsculas

**Entrada**

```python
voltage = 220
Voltage = 110
voltage = 230

print(voltage)
print(Voltage)
```

**Qué debes hacer**

Predice los valores mostrados sin ejecutar el código y explica por qué la última asignación no afecta a los dos identificadores.

**Ejemplo**

Si `sample = 1` y `Sample = 2`, los nombres son distintos y pueden contener valores diferentes.

**Salida esperada**

Dos líneas con un valor entero en cada una. Determina cuáles antes de ejecutar.

**Comprobación**

Ejecuta el fragmento en una sesión limpia y compara la salida con tu predicción.

<br><br>

---

## 8. Aplicación práctica · Informe de mediciones simuladas

Un pequeño programa para revisar mediciones eléctricas utiliza nombres difíciles de interpretar. Tu tarea será refactorizarlo: mejorar sus nombres sin alterar los datos ni el resultado. Así recuperarás también el uso de expresiones y cadenas multilínea de la clase anterior.

**Entrada**

```python
a = 220
A = 218
z = 0
n = 220

r = (
    "Sensor A: " + str(a) + " V\n"
    + "Sensor B: " + str(A) + " V\n"
    + "Sensor C: " + str(z) + " V\n"
    + "Referencia: " + str(n) + " V"
)

print(r)
```

Los tres primeros valores representan voltajes de sensores simulados; el cuarto es una referencia fija para este ejemplo didáctico. La lectura de cero es un dato que debe conservarse.

**Qué debes hacer**

1. Renombra las variables que almacenan mediciones utilizando `snake_case`, de manera que cada nombre identifique su sensor y la unidad.
2. Renombra la referencia fija siguiendo la convención de las constantes.
3. Elige un nombre descriptivo para la variable que contiene el informe.
4. Actualiza todas las referencias a los nombres originales y conserva la construcción multilínea, incluidos sus saltos `\n`.

**Ejemplo**

Para una lectura de corriente, podrías sustituir `i = 5` por `current_a = 5` para expresar su unidad en amperios.

**Salida esperada**

```text
Sensor A: 220 V
Sensor B: 218 V
Sensor C: 0 V
Referencia: 220 V
```

**Comprobación**

- El programa debe mostrar exactamente las mismas cuatro líneas que el original, incluido el cero.
- Los nombres elegidos deben ser válidos y comunicar el significado de cada dato.
- La referencia fija debe estar escrita en mayúsculas y las variables ordinarias en minúsculas.

<br><br>

---

## 9. Soluciones

<details>
<summary><strong>Reto 1 · Identificadores y convenciones</strong></summary>

<br>

| Identificador | ¿Válido? | Explicación o recomendación |
| --- | :---: | --- |
| `sensor_1` | Sí | Apropiado como variable ordinaria. |
| `1sensor` | No | Comienza con un dígito; usar `sensor_1`. |
| `SensorID` | Sí | Para una variable ordinaria se recomienda `sensor_id`. |
| `class` | No | Es una palabra reservada; usar `class_label`, por ejemplo. |
| `_reading` | Sí | Convención de uso interno; usar `reading` si es un nombre público ordinario. |
| `__value` | Sí | Puede activar *name mangling* dentro de una clase; usar `value` para una variable ordinaria. |
| `__reading__` | Sí | Patrón de nombres especiales; no inventarlo para una variable ordinaria. |
| `reading-v` | No | El guion medio actúa como operador; usar `reading_v`. |
| `MAX_VOLTAGE_V` | Sí | Adecuado si representa un límite previsto como constante. |
| `my var` | No | Contiene un espacio; usar `my_var`. |

**Resultado:** 6 identificadores válidos y 4 no válidos.

</details>

<details>
<summary><strong>Reto 2 · Sensibilidad a mayúsculas y minúsculas</strong></summary>

<br>

```text
230
110
```

`voltage` y `Voltage` son nombres diferentes. La última asignación modifica la asociación de `voltage` con un valor, mientras `Voltage` conserva el valor `110`. Aunque es válido, no es un buen modo de distinguir mediciones.

</details>

<details>
<summary><strong>Aplicación práctica · Informe de mediciones simuladas</strong></summary>

<br>

```python
voltage_sensor_a_v = 220
voltage_sensor_b_v = 218
voltage_sensor_c_v = 0
REFERENCE_VOLTAGE_V = 220

voltage_report = (
    "Sensor A: " + str(voltage_sensor_a_v) + " V\n"
    + "Sensor B: " + str(voltage_sensor_b_v) + " V\n"
    + "Sensor C: " + str(voltage_sensor_c_v) + " V\n"
    + "Referencia: " + str(REFERENCE_VOLTAGE_V) + " V"
)

print(voltage_report)
```

**Salida:**

```text
Sensor A: 220 V
Sensor B: 218 V
Sensor C: 0 V
Referencia: 220 V
```

- `voltage_sensor_a_v`, `voltage_sensor_b_v` y `voltage_sensor_c_v` identifican claramente la magnitud, el sensor y la unidad.
- `REFERENCE_VOLTAGE_V` expresa la intención de utilizar esa referencia como una constante del programa.
- `voltage_report` describe el contenido de la cadena.
- Los paréntesis permiten distribuir la expresión en varias líneas físicas; los caracteres `\n` crean los saltos de línea del informe.

La mejora afecta a los nombres, no a los valores ni al comportamiento del programa. Existen otras soluciones igualmente válidas si mantienen el significado y la coherencia.

</details>

<br><br>

---

## 10. Repaso y recursos

Antes de continuar, intenta explicar con tus propias palabras:

- ¿Por qué un nombre puede ser sintácticamente válido y, aun así, poco recomendable?
- ¿Qué diferencias existen entre `_name`, `__name` y `__name__`?
- ¿Por qué escribir `MAX_SAMPLES` no garantiza que su valor permanezca constante?
- ¿Cómo distinguirías, solo por su escritura, una clase de una variable que referencia una instancia?
- ¿Qué información aporta `voltage_v` frente a `v`?

En la próxima lección estudiaremos las **sentencias condicionales** (*Conditionals*) y aplicaremos nombres descriptivos al expresar decisiones dentro de un programa.

### Referencias

- Fred Baptiste, *Python 3: Deep Dive (Part 1 — Functional)*, sección 2, clase 8: *Variable Names*. Desarrollo didáctico en español a partir de la lección, con redacción propia y ejemplos ilustrativos.
- [Repositorio original · Sección 02](https://github.com/fbaptiste/python-deepdive/tree/6227c772705314a0c7db975a620f4416fe6d967f/Part%201/Section%2002%20-%20A%20Quick%20Refresher) (commit de referencia).
- [PEP 8 · Convenciones de nomenclatura](https://peps.python.org/pep-0008/#naming-conventions).
- [Documentación oficial de Python · Identificadores y palabras reservadas](https://docs.python.org/3/reference/lexical_analysis.html#identifiers).
- [Documentación oficial de Python · Modelo de datos](https://docs.python.org/3/reference/datamodel.html#special-method-names).
- [Documentación oficial de Python · Módulo keyword](https://docs.python.org/3/library/keyword.html).

La licencia del repositorio se encuentra en el archivo [LICENSE](../../../LICENSE). Los materiales originales del curso conservan sus atribuciones y condiciones correspondientes.

[← Clase 7 · Sentencias y cadenas multilínea](../01-multi-line-statements-and-strings/README.md) · [Volver a las clases 5–14](../README.md) · [Licencia](../../../LICENSE)
