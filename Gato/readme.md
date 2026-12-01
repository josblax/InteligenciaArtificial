# Autopráctica · Minimax en el gato

**Inteligencia Artificial · Clase 5 · Juegos con adversarios**

En esta práctica vas a repasar con el gato (tic-tac-toe) todos los conceptos de la clase:

| Parte | Concepto |
|---|---|
| 1 | Estado y espacio de estados |
| 2 | Jugador, acciones y resultado |
| 3 | Estado terminal y función de utilidad |
| 4 | Árbol de juego y su tamaño |
| 5 | Función de evaluación |
| 6 | Minimax a mano y con código |
| 7 | Reflexión |

**Cómo se trabaja**

1. Responde cada pregunta **primero a lápiz**.
2. Después abre **"Ver respuesta"** para revisarte.
3. Cuando haya código, córrelo con el archivo `minimax_gato.py` para comprobar tus respuestas.

**Convenciones:** **X = computadora (MAX)** · **O = oponente (MIN)**. Las casillas se numeran así:

```
 0 | 1 | 2
 3 | 4 | 5
 6 | 7 | 8
```

Para usar el código en Python o Colab, pon `minimax_gato.py` en la misma carpeta y escribe:

```python
from minimax_gato import *
```

---

## Parte 1 · Estado y espacio de estados

Un **estado** es una "foto" de todo lo que necesitas saber del juego en un momento dado. El **espacio de estados** es el conjunto de todos los estados posibles.

En el código, un estado es una lista de 9 casillas:

```python
ejemplo = ["X", "O", " ",
           " ", "X", " ",
           " ", " ", "O"]
imprimir_tablero(ejemplo)
print(a_texto(ejemplo))   # XO_|_X_|__O
```

### Pregunta 1
En el gato, ¿qué es un estado?

- a) La última jugada que se hizo
- b) La configuración completa del tablero (qué hay en cada casilla)
- c) El número de X que hay en el tablero
- d) La lista de jugadas que faltan por hacer

<details><summary>Ver respuesta</summary>

**b)** El estado es la configuración completa del tablero. Con ella se sabe todo, incluso a quién le toca, porque basta contar las X y las O.

</details>

### Pregunta 2
Cada casilla puede estar vacía, tener X o tener O. Sin pensar en las reglas, ¿cuántas configuraciones del tablero existen como máximo?

<details><summary>Ver respuesta</summary>

**3⁹ = 19,683.** Cada una de las 9 casillas tiene 3 opciones.

</details>

### Pregunta 3
Si recorres el juego respetando las reglas, solo se pueden alcanzar **5,478** estados, mucho menos que 19,683. ¿Por qué?

- a) Porque los jugadores se alternan (no puede haber, por ejemplo, 5 X y 1 O) y el juego se detiene cuando alguien gana
- b) Porque la computadora no puede guardar tantos tableros
- c) Porque las casillas de las esquinas valen lo mismo
- d) Porque minimax elimina los estados malos

<details><summary>Ver respuesta</summary>

**a)** Muchos tableros son imposibles: siempre hay tantas X como O, o una X más, y después de un tres en línea ya no se juega.

</details>

**Compruébalo con código:**

```python
def explorar(t, turno, vistos):
    vistos.add(tuple(t))
    if terminal(t):
        return
    otro = "O" if turno == "X" else "X"
    for a in acciones(t):
        explorar(resultado(t, a, turno), otro, vistos)

alcanzables = set()
explorar([" "] * 9, "X", alcanzables)
print(len(alcanzables))                                       # 5478
print(sum(1 for s in alcanzables if terminal(list(s))))       # 958 terminales
```

---

## Parte 2 · Jugador, acciones y resultado

- **JUGADOR(s):** a quién le toca en el estado *s*.
- **ACCIONES(s):** las jugadas legales en *s*.
- **RESULTADO(s, a):** el nuevo estado después de hacer la acción *a*.

Usa este tablero:

```
 X | O |
   | X |
   |   | O
```

### Pregunta 4a
¿A quién le toca?

<details><summary>Ver respuesta</summary>

**A X.** Hay 2 X y 2 O, y como X siempre empieza, con cantidades iguales le toca a X.

</details>

### Pregunta 4b
¿Cuántas acciones legales hay y cuáles son?

<details><summary>Ver respuesta</summary>

**5 acciones:** las casillas vacías 2, 3, 5, 6 y 7.

</details>

### Pregunta 4c
¿Qué tablero da RESULTADO(s, 6) si juega X? ¿Hay alguna casilla con la que X amenace ganar en dos líneas a la vez?

<details><summary>Ver respuesta</summary>

```
 X | O |
   | X |
 X |   | O
```

Con la casilla 6, X amenaza la columna 0-3-6 y la diagonal 2-4-6 al mismo tiempo. O solo puede tapar una de las dos, así que X gana. La casilla 3 también funciona, porque amenaza la columna 0-3-6 y la fila 3-4-5.

</details>

```python
s = ["X", "O", " ",
     " ", "X", " ",
     " ", " ", "O"]
print(turno_de(s))           # X
print(acciones(s))           # [2, 3, 5, 6, 7]
imprimir_tablero(resultado(s, 6, "X"))
```

---

## Parte 3 · Estado terminal y función de utilidad

Un **estado terminal** es aquel en el que el juego ya terminó: alguien hizo tres en línea o el tablero se llenó.

La **función de utilidad** le pone un número a cada estado terminal: **+1** si gana X, **0** si es empate y **−1** si gana O.

### Pregunta 5
Escribe la utilidad de estos tres tableros terminales.

```
   A              B              C
 X | O | O      X | O | X      X | O | X
 O | X |        X | O | O        | O | X
   |   | X      O | X | X        | O |
```

<details><summary>Ver respuesta</summary>

| Tablero | Qué pasó | Utilidad |
|---|---|---|
| A | X tiene la diagonal 0-4-8 | **+1** |
| B | Tablero lleno, sin tres en línea | **0** |
| C | O tiene la columna 1-4-7 | **−1** |

</details>

```python
A = ["X","O","O", "O","X"," ", " "," ","X"]
B = ["X","O","X", "X","O","O", "O","X","X"]
C = ["X","O","X", " ","O","X", " ","O"," "]
for t in (A, B, C):
    print(terminal(t), utilidad(t))
```

### Pregunta 6
En la búsqueda heurística (A*, greedy) los valores eran distancias y siempre valían 0 o más. ¿Por qué aquí la utilidad puede ser negativa?

- a) Por un error de redondeo
- b) Porque el gato tiene 9 casillas
- c) Porque es un juego de suma cero: el signo indica qué jugador lleva ventaja
- d) Porque los nodos MIN restan 1 al valor

<details><summary>Ver respuesta</summary>

**c)** Lo que gana uno lo pierde el otro. Un número positivo favorece a MAX y uno negativo favorece a MIN.

</details>

---

## Parte 4 · El árbol de juego y su tamaño

Cada nodo del árbol es un estado y cada arista es una acción. Los niveles se alternan: MAX, MIN, MAX…

### Pregunta 7
Si nadie ganara antes y siempre se llenara el tablero, ¿cuántas secuencias distintas de 9 jugadas habría?

<details><summary>Ver respuesta</summary>

**9! = 362,880.** La primera jugada tiene 9 opciones, la segunda 8, la tercera 7, y así sucesivamente.

</details>

### Pregunta 8
En realidad solo hay **255,168** partidas posibles. ¿Por qué son menos?

- a) Porque minimax poda las partidas malas
- b) Porque muchas partidas terminan antes de llenar el tablero (alguien hace tres en línea)
- c) Porque X siempre gana
- d) Porque las partidas simétricas se cuentan una sola vez

<details><summary>Ver respuesta</summary>

**b)** Cuando alguien hace tres en línea, esa rama del árbol se termina antes de llegar a la jugada 9.

| Resultado | Partidas |
|---|---|
| Gana X | 131,184 |
| Gana O | 77,904 |
| Empate | 46,080 |
| **Total** | **255,168** |

</details>

```python
resultados = {"X": 0, "O": 0, "empate": 0}

def contar_partidas(t, turno):
    if terminal(t):
        resultados[ganador(t) or "empate"] += 1
        return
    otro = "O" if turno == "X" else "X"
    for a in acciones(t):
        contar_partidas(resultado(t, a, turno), otro)

contar_partidas([" "] * 9, "X")
print(resultados)
```

---

## Parte 5 · Función de evaluación

Cuando no se puede llegar al final del juego, se usa una **función de evaluación** que *estima* qué tan bueno es un tablero:

> **E(n) = M(n) − O(n)**
> - **M(n):** número de líneas (filas, columnas y diagonales) en las que **X todavía puede ganar**, es decir, que no tienen O.
> - **O(n):** número de líneas en las que **O todavía puede ganar**, es decir, que no tienen X.

### Pregunta 9a
Calcula E para este tablero:

```
   |   |
   | X |
   |   |
```

<details><summary>Ver respuesta</summary>

- M = 8, porque ninguna línea tiene O.
- O = 4, porque el centro está en 4 líneas (su fila, su columna y las 2 diagonales) y quedan 4 líneas sin X.
- **E = 8 − 4 = 4**

</details>

### Pregunta 9b
Calcula E para este tablero:

```
 X |   |
   | O |
   |   |
```

<details><summary>Ver respuesta</summary>

- M = 2 filas + 2 columnas + 0 diagonales = 4
- O = 2 filas + 2 columnas + 1 diagonal = 5
- **E = 4 − 5 = −1.** O ocupó el centro y con eso bloquea más líneas de X.

</details>

### Reto de código
Programa la función `evaluar(t)` y comprueba tus dos respuestas.

```python
def evaluar(t):
    M = 0
    O = 0
    # Recorre LINEAS: si en la línea no hay "O", suma 1 a M;
    #                 si en la línea no hay "X", suma 1 a O.
    return M - O

print(evaluar([" "," "," ", " ","X"," ", " "," "," "]))   # debe dar 4
print(evaluar(["X"," "," ", " ","O"," ", " "," "," "]))   # debe dar -1
```

<details><summary>Ver solución</summary>

```python
def evaluar(t):
    M = sum(1 for l in LINEAS if all(t[i] != "O" for i in l))
    O = sum(1 for l in LINEAS if all(t[i] != "X" for i in l))
    return M - O
```

</details>

---

## Parte 6 · Minimax

La regla:

- En las **hojas** se usa la utilidad.
- Un nodo **MIN** toma el **menor** valor de sus hijos.
- Un nodo **MAX** toma el **mayor** valor de sus hijos.

### Ejercicio A · Le toca a X y O amenaza la diagonal 2-4-6

```
 X | X | O
 O |   | X
 O |   |
```

X puede jugar en 4, 7 u 8.

#### Pregunta 10a
Dibuja el árbol a lápiz. ¿Cuál es el valor minimax de cada jugada de X?

<details><summary>Ver respuesta</summary>

| Jugada de X | Mejor respuesta de O | Valor |
|---|---|---|
| 4 | O tapa el 7 o el 8, y X gana en la otra | **+1** |
| 7 | O juega 4 y gana la diagonal | **−1** |
| 8 | O juega 4 y gana la diagonal | **−1** |

</details>

#### Pregunta 10b
¿En qué casilla debe jugar X? ¿Cuál es el valor de la raíz?

<details><summary>Ver respuesta</summary>

**En la casilla 4, y la raíz vale +1.** Con esa jugada X bloquea la diagonal de O y además crea dos amenazas a la vez (casillas 7 y 8). A esto se le llama un *fork*.

![Árbol del ejercicio A](ejercicio1.png)

En el dibujo, ámbar es el turno de X (MAX), verde el turno de O (MIN), gris son las hojas y morado son las jugadas óptimas.

</details>

```python
eA = ["X", "X", "O",
      "O", " ", "X",
      "O", " ", " "]
analizar(eA, "Ejercicio A")
```

### Ejercicio B · Ahora le toca a O (MIN)

```
 X |   | X
   | O |
 O |   | X
```

#### Pregunta 11
¿Puede O evitar perder si X juega perfecto?

- a) Sí, jugando en la casilla 1
- b) No: X tiene dos amenazas a la vez (casillas 1 y 5) y O solo puede tapar una
- c) Sí, jugando en la casilla 5
- d) Depende de la suerte

<details><summary>Ver respuesta</summary>

**b)** Todas las jugadas de O valen +1, así que la raíz MIN vale +1. Haga lo que haga O, X gana.

![Árbol del ejercicio B](ejercicio2.png)

</details>

```python
eB = ["X", " ", "X",
      " ", "O", " ",
      "O", " ", "X"]
analizar(eB, "Ejercicio B")
```

### Ejercicio C · El tablero vacío

#### Pregunta 12
Si X y O juegan perfecto desde el tablero vacío, ¿cuál es el valor minimax: +1, 0 o −1?

<details><summary>Ver respuesta</summary>

**0.** Con juego perfecto de los dos, el gato siempre termina en empate.

</details>

```python
analizar([" "] * 9, "Tablero vacío", dibujar=False, prof_texto=1)
# Nodos visitados por minimax: 549,946 · Valor: +0
```

#### Pregunta 13
Minimax revisa unos 550 mil nodos en el gato. ¿Por qué no se puede hacer lo mismo en ajedrez?

- a) Porque el ajedrez no es un juego de suma cero
- b) Porque en ajedrez no hay estados terminales
- c) Porque su árbol tiene del orden de 10¹²⁰ partidas: hay que limitar la profundidad, usar una función de evaluación y podar
- d) Porque minimax solo funciona con tableros de 3×3

<details><summary>Ver respuesta</summary>

**c)** El ajedrez tiene un factor de ramificación de alrededor de 35 y unas 80 jugadas por partida. Recorrer el árbol completo es imposible.

</details>

### Experimenta

1. Inventa un tablero con **4 casillas vacías o menos**. **Predice su valor** y después compruébalo con `analizar(mi_tablero, "Mi tablero")`.
2. Juega contra la computadora con `jugar()`. ¿Puedes ganarle?

---

## Parte 7 · Reflexión (responde por escrito)

1. Explica con tus palabras la diferencia entre **función de utilidad** y **función de evaluación**.
2. En el ejercicio A, ¿una estrategia *greedy* que solo mira un paso adelante habría elegido bien? ¿Por qué?
3. Minimax supone que el oponente juega perfecto. ¿Qué pasa si el oponente se equivoca? ¿A MAX le va peor o mejor?
4. **Reto:** escribe una versión de minimax con **poda alfa-beta**, agrégale un contador de nodos y compáralo con los 549,946 nodos que revisa minimax en el tablero vacío.

<details><summary>Ideas para revisar tus respuestas</summary>

1. La **utilidad** da el resultado real y solo se calcula en estados terminales. La **evaluación** es una estimación que se usa en cualquier estado cuando no se puede llegar al final.
2. **No necesariamente.** Mirando un solo paso, ninguna jugada gana de inmediato, así que greedy no distingue entre 4, 7 y 8. Solo al considerar la respuesta de O se ve que 7 y 8 pierden.
3. **Le va igual o mejor.** Minimax garantiza el valor calculado contra el peor caso, así que un error del rival solo puede ayudar a MAX.
4. Con alfa-beta, revisando las casillas en orden 0, 1, …, 8, se visitan **18,297 nodos** en lugar de 549,946, unas 30 veces menos. El valor de la raíz sigue siendo 0.

</details>
