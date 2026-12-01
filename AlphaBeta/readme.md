# ✂️ Autopráctica · Poda alfa-beta

**Inteligencia Artificial · Clase 5 · Juegos con adversarios**

En esta práctica vas a resolver árboles de **2, 3 y 4 niveles** con poda alfa-beta. Primero los resuelves a lápiz y después compruebas tu respuesta con Python.

**Archivos que necesitas (en la misma carpeta):**

- `alfabeta.py`, el código del algoritmo.
- Las imágenes `ej*.png`, que son los dibujos de este documento.

**Cómo se trabaja**

1. Mira el árbol **sin resolver** y responde a lápiz.
2. Abre **"Ver respuesta"** para revisarte.
3. Comprueba con Python y lee la **traza paso a paso** para entender cada corte.

---

## 0 · Recordatorio rápido

| Símbolo | Qué significa | Quién lo cambia | Empieza en |
|---|---|---|---|
| **α** | Lo mejor que **MAX** ya tiene garantizado en el camino actual | Solo los nodos MAX (sube) | −∞ |
| **β** | Lo mejor que **MIN** ya tiene garantizado en el camino actual | Solo los nodos MIN (baja) | +∞ |

**Las dos reglas de poda:**

- **Corte alfa (en un nodo MIN):** si el valor del nodo baja a **≤ α**, se dejan de revisar sus demás hijos, porque MAX ya tiene algo mejor en otra rama.
- **Corte beta (en un nodo MAX):** si el valor del nodo sube a **≥ β**, se dejan de revisar sus demás hijos, porque MIN nunca dejará llegar ahí.

**Cómo se recorre el árbol:**

- Se avanza en profundidad y de **izquierda a derecha**.
- α y β **bajan** del padre a cada hijo.
- El **valor** del nodo **sube** del hijo al padre.

**Cómo leer los dibujos:**

| Símbolo | Significado |
|---|---|
| ▲ ámbar | Nodo MAX |
| ▼ verde | Nodo MIN |
| Rojo punteado | Podado (nunca se revisa) |
| Línea morada | Jugada óptima |
| `≥8` en un MAX | Hubo corte beta: el nodo vale *al menos* 8, y no hace falta saber cuánto exactamente |
| `≤3` en un MIN | Hubo corte alfa: el nodo vale *a lo más* 3 |

---

## 1 · Cómo usar el código

```python
from alfabeta import *

arbol = [[3, 12, 8], [2, 4, 6], [14, 5, 2]]   # listas anidadas: los números son las hojas

practicar(arbol, "Mi ejercicio")              # dibuja el árbol SIN resolver
revisar(arbol, valor=3, podadas=[5, 6])       # revisa tu respuesta (hojas h5 y h6)
resolver(arbol, "Mi ejercicio")               # traza paso a paso + árbol resuelto
```

- La **raíz siempre es MAX** y los niveles se alternan MAX, MIN, MAX, MIN.
- Se permiten **hasta 4 niveles** de decisión, más las hojas.
- Las hojas se numeran **h1, h2, h3…** de izquierda a derecha. En `revisar` puedes escribirlas como `[5, 6]` o como `["h5", "h6"]`.

---

## 2 · Preguntas de concepto

**Pregunta 1.** ¿Qué tipo de nodo puede cambiar el valor de α?

<details><summary>Ver respuesta</summary>

Solo los nodos **MAX**, y siempre hacia arriba. α es "lo mejor que MAX ya tiene asegurado".

</details>

**Pregunta 2.** Estás en un nodo **MIN** con α = 5. Su primer hijo regresa 3. ¿Qué haces con los demás hijos?

<details><summary>Ver respuesta</summary>

**Se podan (corte alfa).** El nodo MIN ya vale ≤ 3, y 3 ≤ α = 5. MAX tiene 5 asegurado en otra rama, así que nunca elegirá esta.

</details>

**Pregunta 3.** ¿La poda alfa-beta puede cambiar la jugada que elige la computadora?

<details><summary>Ver respuesta</summary>

**No.** Alfa-beta da **el mismo valor y la misma decisión** que minimax en la raíz. Solo evita revisar ramas que no pueden cambiar el resultado.

</details>

**Pregunta 4.** ¿Por qué en un nodo con corte se escribe `≥8` o `≤3` en lugar de un número exacto?

<details><summary>Ver respuesta</summary>

Porque no revisamos todos sus hijos, así que solo conocemos una **cota**. Esa cota basta para saber que el padre no elegirá ese nodo.

</details>

---

## 3 · Ejercicio 1 · Árbol de 2 niveles

```python
EJ1 = [[3, 12, 8], [2, 4, 6], [14, 5, 2]]
practicar(EJ1, "Ejercicio 1")
```

![Ejercicio 1 sin resolver](ej1_sin.png)

**Pregunta 5.** ¿Cuál es el valor de la raíz y qué jugada hace MAX?

**Pregunta 6.** ¿Qué hojas se podan? ¿En qué nodo ocurre el corte y de qué tipo es?

```python
revisar(EJ1, valor=..., podadas=[...])
```

<details><summary>Ver respuesta</summary>

- **Valor de la raíz: 3.** MAX va a B.
- **Hojas podadas: h5 y h6.** Hay un **corte alfa en C**: su primera hoja vale 2, y 2 ≤ α = 3.
- Se evalúan **7 de 9 hojas**.

![Ejercicio 1 resuelto](ej1_sol.png)

Traza que imprime `resolver(EJ1)`:

```
▶ Entro a A (MAX) con α = −∞, β = ∞
    ▶ Entro a B (MIN) con α = −∞, β = ∞
        • Evalúo hoja h1 = 3
      B: β baja a 3
        • Evalúo hoja h2 = 12
        • Evalúo hoja h3 = 8
    ◀ B regresa 3
  A: α sube a 3
    ▶ Entro a C (MIN) con α = 3, β = ∞
        • Evalúo hoja h4 = 2
      ✂ CORTE ALFA en C: v = 2 ≤ α = 3 → se podan h5, h6
    ◀ C regresa 2
    ▶ Entro a D (MIN) con α = 3, β = ∞
        • Evalúo hoja h7 = 14
      D: β baja a 14
        • Evalúo hoja h8 = 5
      D: β baja a 5
        • Evalúo hoja h9 = 2
    ◀ D regresa 2
◀ A regresa 3
```

Fíjate en D: el 2 aparece hasta la última hoja, así que no se pudo podar nada.

</details>

---

## 4 · Ejercicio 2 · Árbol de 3 niveles

Aquí aparecen **los dos tipos de corte**.

```python
EJ2 = [[[5, 6], [7, 4]], [[1, 2], [9, 3]]]
practicar(EJ2, "Ejercicio 2")
```

![Ejercicio 2 sin resolver](ej2_sin.png)

**Pregunta 7.** ¿Cuál es el valor de la raíz?

**Pregunta 8.** ¿Qué hojas se podan?

**Pregunta 9.** ¿Dónde hay un corte beta y dónde un corte alfa?

```python
revisar(EJ2, valor=..., podadas=[...])
```

<details><summary>Ver respuesta</summary>

- **Valor de la raíz: 6.** MAX va a B.
- **Hojas podadas: h4, h7 y h8.** Se evalúan 5 de 8.
- **Corte beta en E.** B (MIN) ya tiene 6 gracias a D, así que E recibe β = 6. La primera hoja de E vale 7, y como E es MAX, ya vale ≥ 7 ≥ β. MIN nunca dejará llegar a E, por lo que **h4 se poda**.
- **Corte alfa en C.** La raíz ya tiene α = 6. F regresa 2, así que C (MIN) vale ≤ 2 ≤ α. MAX nunca irá a C, y **todo G (h7 y h8) se poda**.

![Ejercicio 2 resuelto](ej2_sol.png)

</details>

---

## 5 · Ejercicio 3 · Árbol de 4 niveles (MAX-MIN-MAX-MIN)

Este es el más completo. Anota α y β al lado de cada nodo mientras avanzas.

```python
EJ3 = [[[[8, 7], [3, 9]], [[9, 8], [2, 4]]],
       [[[1, 8], [8, 9]], [[9, 9], [3, 4]]]]
practicar(EJ3, "Ejercicio 3")
```

![Ejercicio 3 sin resolver](ej3_sin.png)

**Pregunta 10.** ¿Cuál es el valor de la raíz y a qué rama va MAX, B o C?

**Pregunta 11.** ¿Cuántas hojas se podan y cuáles son?

**Pregunta 12.** ¿Cuántos cortes alfa y cuántos cortes beta hay? ¿En qué nodos?

**Pregunta 13.** Si no hubiera poda, ¿qué valor tendría la raíz?

```python
revisar(EJ3, valor=..., podadas=[...])
```

<details><summary>Ver respuesta</summary>

- **Valor de la raíz: 8.** MAX va a **C**.
- **Se podan 6 hojas:** h4, h7, h8, h10, h15 y h16. Se evalúan 10 de 16.
- **2 cortes alfa** (en nodos MIN):
  - **I:** su hoja vale 3 ≤ α = 7, así que se poda h4.
  - **L:** su hoja vale 1 ≤ α = 7, así que se poda h10.
- **2 cortes beta** (en nodos MAX):
  - **E:** J regresa 8 ≥ β = 7, así que se poda todo K (h7 y h8).
  - **G:** N regresa 9 ≥ β = 8, así que se poda todo O (h15 y h16).
- **Sin poda la raíz también vale 8.** La poda nunca cambia el resultado.

![Ejercicio 3 resuelto](ej3_sol.png)

**Momento clave:** al entrar a G, la ventana es α = 7, β = 8. Eso quiere decir que solo importan valores entre 7 y 8. En cuanto G encuentra un 9, ya no hay nada que revisar.

Corre `resolver(EJ3)` para ver la traza completa, con cada α y β.

</details>

---

## 6 · Ejercicio 4 · El orden importa

Estos dos árboles tienen **las mismas ramas**, solo en distinto orden:

```python
EJ4_A = [[2, 1, 3], [6, 5, 8], [4, 9, 7]]   # la mejor rama está en medio
EJ4_B = [[6, 5, 8], [4, 9, 7], [2, 1, 3]]   # la mejor rama va primero
```

![Ejercicio 4, orden A, sin resolver](ej4a_sin.png)

**Pregunta 14.** ¿Cuál es el valor de la raíz en cada caso?

**Pregunta 15.** ¿Cuántas hojas evalúa alfa-beta en el orden A y cuántas en el orden B? ¿Por qué hay diferencia?

```python
comparar_orden(EJ4_A, EJ4_B)
```

<details><summary>Ver respuesta</summary>

- En ambos casos **la raíz vale 5**, porque el orden no cambia el resultado.
- **Orden A:** se evalúan **7 de 9** hojas y se podan h8 y h9. α empieza en solo 1, así que la segunda rama no se puede podar.
- **Orden B:** se evalúan **5 de 9** hojas y se podan h5, h6, h8 y h9. Como la mejor rama va primero, α vale 5 desde el principio y las otras dos ramas se cortan con su primera hoja.

| Orden A | Orden B |
|---|---|
| ![Orden A resuelto](ej4a_sol.png) | ![Orden B resuelto](ej4b_sol.png) |

**Conclusión:** si las mejores jugadas se revisan primero, alfa-beta poda mucho más. Con un orden perfecto, el costo baja de O(bᵐ) a O(b^(m/2)), lo que equivale a buscar el **doble de profundidad** en el mismo tiempo.

</details>

---

## 7 · Reto: crea tu propio árbol

1. Inventa un árbol de **3 o 4 niveles**. Recuerda que el máximo es 4.
2. Intercámbialo con un compañero. Cada quien lo resuelve a lápiz.
3. Comprueben con `revisar(...)` y después vean `resolver(...)`.

```python
mi_arbol = [[[4, 6], [7, 2]], [[3, 8], [5, 1]], [[6, 9], [2, 7]]]
practicar(mi_arbol, "Mi árbol")
# revisar(mi_arbol, valor=..., podadas=[...])
# resolver(mi_arbol, "Mi árbol")
```

**Retos extra:**

- **a)** Diseña un árbol de 3 niveles donde **no se pode ninguna hoja**.
- **b)** Diseña uno donde se pode **la mitad o más** de las hojas.
- **c)** Toma tu árbol y reordena las ramas para que se pode lo más posible. Comprueba con `comparar_orden(original, reordenado)`.

<details><summary>Pistas para los retos</summary>

- **a)** Ordena las ramas de **peor a mejor** para MAX: así α sube poco a poco y casi nunca alcanza para cortar.
- **b)** Pon la mejor rama **primero** y haz que la primera hoja de cada rama restante sea muy baja.
- **c)** En los nodos MAX, pon primero el hijo de valor más alto; en los nodos MIN, el de valor más bajo.

</details>

---

## 8 · Reflexión (responde por escrito)

1. Explica con tus palabras por qué una hoja podada **nunca** podría cambiar la decisión de MAX.
2. ¿Qué tienen en común todos los cortes alfa que encontraste? ¿Y los cortes beta?
3. Los programas de ajedrez revisan primero las capturas y los jaques. ¿Qué relación tiene esto con el ejercicio 4?
4. En el gato, minimax revisa 549,946 nodos y alfa-beta unos 18,297. ¿Por qué crees que la diferencia es tan grande?
