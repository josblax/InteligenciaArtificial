# Autopráctica: cruza en algoritmos genéticos con f(x) = x²

**Inteligencia Artificial · Clase 10 · Algoritmos genéticos**

En esta práctica vas a programar, paso a paso, los tres operadores de cruza vistos en clase (**un punto**, **dos puntos** y **uniforme**) y a comprobar con código lo que hicimos a mano.

| | |
|---|---|
| **Objetivo** | Implementar y analizar la cruza de un punto, de dos puntos y uniforme |
| **Problema** | Maximizar f(x) = x², con x codificada en 5 bits (0 a 31) |
| **Tiempo estimado** | 60 a 90 minutos |
| **Requisitos** | Python 3 (Jupyter, Google Colab o cualquier editor). Solo se usa la librería estándar `random` |
| **Láminas de apoyo** | Cruza (21), Cruza uniforme paso a paso (22–23), Una generación completa, Ejercicios 7, 8 y 9 |

## Cómo trabajar

1. Crea un archivo `cruza_x2.py` o un notebook `cruza_x2.ipynb`.
2. Avanza parte por parte. Cada parte trae:
   - un **recordatorio** de la teoría;
   - el **código**: a veces completo y a veces con huecos marcados como `# TODO`;
   - la **salida esperada**, para que compruebes tu resultado;
   - la **solución**, oculta. Ábrela solo después de intentarlo.
3. No pases a la siguiente parte hasta que tu salida coincida con la esperada.

---

## Parte 1 · Decodificar y evaluar

Un cromosoma es una cadena de bits. Para evaluarlo se convierte a número y se calcula f(x) = x².

`01101` = 0·16 + 1·8 + 1·4 + 0·2 + 1·1 = 13 → f = 169

Copia este código tal cual:

```python
import random

L = 5

def decodificar(c):
    return int(c, 2)

def fitness(c):
    return decodificar(c) ** 2          # f(x) = x²

def info(c):
    return f"x = {decodificar(c):2d}   f = {fitness(c):4d}"

poblacion = ["01101", "11000", "01000", "10011"]
for i, c in enumerate(poblacion, start=1):
    print(f"#{i}  {c}   {info(c)}")
```

**Salida esperada**

```
#1  01101   x = 13   f =  169
#2  11000   x = 24   f =  576
#3  01000   x =  8   f =   64
#4  10011   x = 19   f =  361
```

---

## Parte 2 · Cruza de un punto

Se corta a los dos padres **después del gen `punto`** y se intercambian las colas:

- **H1** = cabeza de P1 + cola de P2
- **H2** = cabeza de P2 + cola de P1

En Python, `c[:punto]` es la cabeza y `c[punto:]` es la cola.

Completa las dos líneas marcadas:

```python
def cruza_un_punto(p1, p2, punto=None):
    if punto is None:
        punto = random.randint(1, len(p1) - 1)   # corte aleatorio entre 1 y L-1
    h1 = ...   # TODO: cabeza de p1 + cola de p2
    h2 = ...   # TODO: cabeza de p2 + cola de p1
    return h1, h2, punto

print(cruza_un_punto("01101", "11000", punto=4))
print(cruza_un_punto("11000", "10011", punto=2))
```

**Salida esperada**

```
('01100', '11001', 4)
('11011', '10000', 2)
```

<details>
<summary>Ver solución</summary>

```python
    h1 = p1[:punto] + p2[punto:]
    h2 = p2[:punto] + p1[punto:]
```

</details>

**Pregunta 1.** ¿Por qué el corte aleatorio va de 1 a L − 1 y no de 0 a L?

<details>
<summary>Ver respuesta</summary>

Un corte en 0 o en L no separa nada: los hijos saldrían idénticos a los padres.

</details>

---

## Parte 3 · Mostrar qué fila se cruza con cuál

Esta función imprime los bits alineados, con una barra `|` en el corte, e indica de qué fila viene cada padre. Cópiala tal cual:

```python
def con_corte(c, *cortes):
    """'01101', 4 -> '0 1 1 0 | 1'  (acepta uno o varios cortes)"""
    partes, inicio = [], 0
    for k in list(cortes) + [len(c)]:
        partes.append(" ".join(c[inicio:k]))
        inicio = k
    return " | ".join(partes)

def mostrar_pareja(i, j, poblacion, punto=None):
    p1, p2 = poblacion[i - 1], poblacion[j - 1]
    h1, h2, punto = cruza_un_punto(p1, p2, punto)
    W = 16
    print(f"Fila #{i} × fila #{j}   (corte después del bit {punto})")
    print("  " + "bit".ljust(W) + con_corte("".join(str(k) for k in range(1, len(p1) + 1)), punto))
    print("  " + f"P1 = fila #{i}".ljust(W) + con_corte(p1, punto) + "   " + info(p1))
    print("  " + f"P2 = fila #{j}".ljust(W) + con_corte(p2, punto) + "   " + info(p2))
    print("  " + "-" * 56)
    print("  " + "H1".ljust(W) + con_corte(h1, punto) + "   " + info(h1) + f"   ← cabeza #{i} + cola #{j}")
    print("  " + "H2".ljust(W) + con_corte(h2, punto) + "   " + info(h2) + f"   ← cabeza #{j} + cola #{i}")
    print()
    return h1, h2

nueva = mostrar_pareja(1, 2, poblacion, punto=4) + mostrar_pareja(2, 4, poblacion, punto=2)
fs = [fitness(c) for c in nueva]
print("Nueva población:", nueva)
print(f"Promedio: {sum(fs)/4}   Máximo: {max(fs)}")
```

**Salida esperada**

```
Fila #1 × fila #2   (corte después del bit 4)
  bit             1 2 3 4 | 5
  P1 = fila #1    0 1 1 0 | 1   x = 13   f =  169
  P2 = fila #2    1 1 0 0 | 0   x = 24   f =  576
  --------------------------------------------------------
  H1              0 1 1 0 | 0   x = 12   f =  144   ← cabeza #1 + cola #2
  H2              1 1 0 0 | 1   x = 25   f =  625   ← cabeza #2 + cola #1

Fila #2 × fila #4   (corte después del bit 2)
  bit             1 2 | 3 4 5
  P1 = fila #2    1 1 | 0 0 0   x = 24   f =  576
  P2 = fila #4    1 0 | 0 1 1   x = 19   f =  361
  --------------------------------------------------------
  H1              1 1 | 0 1 1   x = 27   f =  729   ← cabeza #2 + cola #4
  H2              1 0 | 0 0 0   x = 16   f =  256   ← cabeza #4 + cola #2

Nueva población: ('01100', '11001', '11011', '10000')
Promedio: 438.5   Máximo: 729
```

**Pregunta 2.** La población inicial tenía promedio 292.5 y máximo 576. ¿Cuánto mejoraron? ¿Algún hijo supera a sus dos padres?

<details>
<summary>Ver respuesta</summary>

El promedio sube de 292.5 a 438.5 y el máximo de 576 a 729. Sí: en la pareja 2, el hijo `11011` (729) supera a sus dos padres (576 y 361). En la pareja 1 también: `11001` (625) supera a `11000` (576).

</details>

---

## Parte 4 · Todos los cortes posibles

Con L = 5 hay 4 cortes posibles. Escribe un ciclo que pruebe todos e imprima los hijos de cada uno.

```python
def todos_los_cortes(p1, p2):
    print("Corte | Hijo 1   x    f   | Hijo 2   x    f")
    for punto in ...:            # TODO: recorre los cortes 1, 2, …, L-1
        h1, h2, _ = ...          # TODO: cruza con ese punto
        print(f"  {punto}   | {h1}  {decodificar(h1):2d}  {fitness(h1):4d}  | {h2}  {decodificar(h2):2d}  {fitness(h2):4d}")

todos_los_cortes("01101", "11000")
```

**Salida esperada**

```
Corte | Hijo 1   x    f   | Hijo 2   x    f
  1   | 01000   8    64  | 11101  29   841
  2   | 01000   8    64  | 11101  29   841
  3   | 01100  12   144  | 11001  25   625
  4   | 01100  12   144  | 11001  25   625
```

<details>
<summary>Ver solución</summary>

```python
    for punto in range(1, len(p1)):
        h1, h2, _ = cruza_un_punto(p1, p2, punto)
```

</details>

**Pregunta 3.** Los cortes 1 y 2 producen los mismos hijos, y también los cortes 3 y 4. ¿Por qué?

<details>
<summary>Ver respuesta</summary>

Los padres `01101` y `11000` tienen el mismo bit en la posición 2 (un 1) y en la posición 4 (un 0). Cortar justo antes o justo después de un gen que comparten no cambia a los hijos.

</details>

---

## Parte 5 · Selección: ¿por qué no se cruzan todas las filas?

Solo se cruzan los individuos que **salieron en la ruleta**. Cada individuo ocupa un intervalo de 0 a 1 según su probabilidad acumulada.

Completa el cálculo del acumulado:

```python
def limites_ruleta(poblacion):
    total = sum(fitness(c) for c in poblacion)
    acum, lim = 0, []
    for c in poblacion:
        acum += ...              # TODO: suma la probabilidad de este individuo
        lim.append(acum)
    lim[-1] = 1.0                # evita 0.9999… por redondeo
    return lim

def seleccionar_filas(poblacion, n):
    """Devuelve los números de fila seleccionados (1, 2, …)."""
    lim = limites_ruleta(poblacion)
    filas = []
    for _ in range(n):
        r = random.random()
        filas.append(next(i for i, l in enumerate(lim, start=1) if r <= l))
    return filas

print([round(l, 3) for l in limites_ruleta(poblacion)])

random.seed(4)
print("Filas seleccionadas:", seleccionar_filas(poblacion, 4))

random.seed(0)
pruebas = 10000
sin3 = sum(3 not in seleccionar_filas(poblacion, 4) for _ in range(pruebas))
print(f"La fila #3 no participa en {sin3/pruebas:.3f} de las generaciones")
```

**Salida esperada**

```
[0.144, 0.637, 0.691, 1.0]
Filas seleccionadas: [2, 1, 2, 2]
La fila #3 no participa en 0.800 de las generaciones
```

<details>
<summary>Ver solución</summary>

```python
        acum += fitness(c) / total
```

</details>

**Pregunta 4.** Calcula a mano la probabilidad de que la fila #3 (f = 64) no salga en 4 giros. ¿Coincide con la simulación?

<details>
<summary>Ver respuesta</summary>

p(#3) = 64 / 1170 ≈ 0.0547. La probabilidad de que no salga en un giro es 1 − 0.0547 = 0.9453, y en 4 giros: 0.9453⁴ ≈ **0.80**. Coincide con la simulación.

</details>

**Pregunta 5.** Con `random.seed(4)` la fila #2 sale tres veces y forma la pareja (#2, #2). ¿Qué hijos produce una fila cruzada consigo misma?

<details>
<summary>Ver respuesta</summary>

Copias exactas de sí misma, con cualquier corte, porque la cabeza y la cola vienen del mismo cromosoma.

</details>

---

## Parte 6 · Cruza de dos puntos

Solo se intercambia el **segmento central**, entre los cortes `a` y `b`:

- **H1** = cabeza de P1 + centro de P2 + cola de P1
- **H2** = cabeza de P2 + centro de P1 + cola de P2

Lo probamos con el **ejercicio 8** (riego por horas, 1 = regar en esa hora).

```python
def cruza_dos_puntos(p1, p2, a=None, b=None):
    if a is None:
        a, b = sorted(random.sample(range(1, len(p1)), 2))
    h1 = ...   # TODO
    h2 = ...   # TODO
    return h1, h2, (a, b)

P1, P2 = "10101010", "11110000"
h1, h2, (a, b) = cruza_dos_puntos(P1, P2, 2, 5)
print("P1 =", con_corte(P1, a, b))
print("P2 =", con_corte(P2, a, b))
print("H1 =", con_corte(h1, a, b), "  horas:", [i + 1 for i, x in enumerate(h1) if x == "1"])
print("H2 =", con_corte(h2, a, b), "  horas:", [i + 1 for i, x in enumerate(h2) if x == "1"])
```

**Salida esperada**

```
P1 = 1 0 | 1 0 1 | 0 1 0
P2 = 1 1 | 1 1 0 | 0 0 0
H1 = 1 0 | 1 1 0 | 0 1 0   horas: [1, 3, 4, 7]
H2 = 1 1 | 1 0 1 | 0 0 0   horas: [1, 2, 3, 5]
```

<details>
<summary>Ver solución</summary>

```python
    h1 = p1[:a] + p2[a:b] + p1[b:]
    h2 = p2[:a] + p1[a:b] + p2[b:]
```

</details>

---

## Parte 7 · Cruza uniforme gen por gen

La máscara **no es un AND**: es un **selector**. Cada bit de la máscara solo dice de qué padre se copia el gen.

| Bit de máscara | H1 copia de | H2 copia de |
|---|---|---|
| 1 | Padre 1 | Padre 2 |
| 0 | Padre 2 | Padre 1 |

Completa las dos ramas del `if`:

```python
def cruza_uniforme(p1, p2, mascara=None, mostrar=False):
    if mascara is None:
        mascara = "".join(random.choice("01") for _ in p1)   # máscara aleatoria
    h1, h2 = "", ""
    if mostrar:
        print("Pos  Máscara  P1  P2   H1 copia de   H1  H2")
    for k, (m, a, b) in enumerate(zip(mascara, p1, p2), start=1):
        if m == "1":
            ...   # TODO: H1 recibe a, H2 recibe b
            origen = "Padre 1"
        else:
            ...   # TODO: H1 recibe b, H2 recibe a
            origen = "Padre 2"
        if mostrar:
            print(f" {k}      {m}      {a}   {b}    {origen:12s}  {h1[-1]}   {h2[-1]}")
    return h1, h2, mascara

h1, h2, _ = cruza_uniforme("10110100", "01011011", "11001010", mostrar=True)
print("H1 =", h1, "  H2 =", h2)
```

**Salida esperada** (es la tabla de la lámina 23)

```
Pos  Máscara  P1  P2   H1 copia de   H1  H2
 1      1      1   0    Padre 1       1   0
 2      1      0   1    Padre 1       0   1
 3      0      1   0    Padre 2       0   1
 4      0      1   1    Padre 2       1   1
 5      1      0   1    Padre 1       0   1
 6      0      1   0    Padre 2       0   1
 7      1      0   1    Padre 1       0   1
 8      0      0   1    Padre 2       1   0
H1 = 10010001   H2 = 01111110
```

<details>
<summary>Ver solución</summary>

```python
        if m == "1":
            h1 += a; h2 += b
            origen = "Padre 1"
        else:
            h1 += b; h2 += a
            origen = "Padre 2"
```

</details>

**Pregunta 6.** En la posición 5, la máscara vale 1 y el Padre 2 tiene un 1. ¿Por qué H1 tiene 0?

<details>
<summary>Ver respuesta</summary>

Con máscara 1, H1 copia del **Padre 1**, y el Padre 1 tiene 0 en la posición 5. El 1 del Padre 2 se va a H2.

</details>

**Pregunta 7.** ¿Por qué la máscara no es un AND? Da un contraejemplo de la tabla.

<details>
<summary>Ver respuesta</summary>

En la posición 8 la máscara vale 0 y H1 tiene **1**, el que viene del Padre 2. Con un AND, 0 AND cualquier cosa daría 0. Con operaciones lógicas, la cruza uniforme sería H1 = (P1 AND M) OR (P2 AND NOT M).

</details>

---

## Parte 8 · Lo que la cruza no puede hacer

Ejecuta este código, que genera miles de hijos con los tres tipos de cruza:

```python
p1, p2 = "10110100", "01011011"
fijos = [k + 1 for k in range(len(p1)) if p1[k] == p2[k]]
print("Posiciones donde los padres coinciden:", fijos)

random.seed(0)
hijos = set()
for _ in range(5000):
    hijos.update(cruza_uniforme(p1, p2)[:2])
    hijos.update(cruza_un_punto(p1, p2)[:2])
    hijos.update(cruza_dos_puntos(p1, p2)[:2])

for k in fijos:
    print(f"Posición {k}: valores en {len(hijos)} hijos distintos → {sorted({h[k-1] for h in hijos})}")
```

**Salida esperada**

```
Posiciones donde los padres coinciden: [4]
Posición 4: valores en 128 hijos distintos → ['1']
```

**Pregunta 8.** En 128 hijos distintos, la posición 4 siempre vale 1. ¿Qué operador hace falta para que aparezca un 0 ahí?

<details>
<summary>Ver respuesta</summary>

La **mutación**. La cruza solo reparte los genes que ya tienen los padres. Si ambos tienen 1 en una posición, ningún hijo puede tener 0 ahí. La mutación es la única forma de recuperar un valor perdido.

</details>

---

## Retos

1. **Ejercicio 7.** Usa `cruza_un_punto` con P1 = `11010110`, P2 = `00111001` y corte tras el bit 3. Comprueba que el total de unos de los hijos es igual al de los padres.
2. **Ejercicio 9.** Usa `cruza_uniforme` con P1 = `11010011`, P2 = `01101100` y máscara `10110010`. Imprime los nombres de las variables que usa H1, en este orden: Edad, Ingreso, Deuda, Historial, Empleo, Vivienda, Dependientes, Ahorro.
3. **Diversidad.** ¿Cuántas máscaras distintas existen para 8 genes? ¿Por qué con los padres de la parte 8 solo aparecen 128 hijos distintos y no 256?
4. **Tu propia fitness.** Cambia la fitness por G(x) = x · (30 − x) (ejercicio 11) y repite las partes 3 y 4. ¿Algún corte produce x = 15, el óptimo?

<details>
<summary>Pistas para los retos</summary>

1. Resultado: `('11011001', '00110110', 3)`. Los padres suman 5 + 4 = 9 unos, y los hijos también.
2. H1 = `11011110` → Edad, Ingreso, Historial, Empleo, Vivienda, Dependientes.
3. Hay 2⁸ = 256 máscaras. Los padres coinciden en una posición, así que solo 7 posiciones pueden variar: 2⁷ = 128 hijos distintos.
4. Cambia solo la función `fitness`. El resto del código no se modifica.

</details>

---

## Lista de verificación

- [ ] Parte 1: la tabla de la población coincide.
- [ ] Parte 2: `cruza_un_punto` reproduce el ejemplo de Goldberg.
- [ ] Parte 3: la nueva población tiene promedio 438.5 y máximo 729.
- [ ] Parte 4: identifiqué por qué se repiten los hijos.
- [ ] Parte 5: la simulación da ≈ 0.80 y coincide con mi cálculo a mano.
- [ ] Parte 6: la cruza de dos puntos resuelve el ejercicio 8.
- [ ] Parte 7: la cruza uniforme reproduce la tabla de la lámina 23.
- [ ] Parte 8: expliqué por qué hace falta la mutación.
- [ ] Respondí las 8 preguntas y al menos 2 retos.

## Para ir más lejos

El notebook `02_cruza_x2.ipynb` contiene todo el código de esta práctica ya resuelto, con explicaciones adicionales.
