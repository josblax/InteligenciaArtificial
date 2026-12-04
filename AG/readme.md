# Banco de Ejercicios Prácticos: Algoritmos Genéticos (Holland y Goldberg)

Este documento contiene **10 ejercicios representativos, sencillos de entender y rápidos de resolver en clase**, basados en los conceptos fundamentales formalizados por **John H. Holland** (esquemas, codificación binaria y operadores básicos) y **David E. Goldberg** (escalamiento de aptitud, selección por torneo, cruce uniforme, problemas engañosos y optimización en ingeniería).

---

## Parte I: Enunciados de los Ejercicios

### Ejercicio 1: Selección por Ruleta (La Tómbola de Boletos — Holland/Goldberg)
En un curso de Inteligencia Artificial se desea elegir a 2 estudiantes para liderar un proyecto mediante selección proporcional a su desempeño académico (*fitness*):
* **Ana:** calificación `10`
* **Luis:** calificación `6`
* **Carlos:** calificación `3`
* **Sofía:** calificación `1`

**Tareas:**
1. Calcula la probabilidad exacta (en porcentaje) que tiene cada estudiante de ser seleccionado en un giro de la ruleta.
2. Si se generan dos números aleatorios entre $1$ y $100$ obteniendo `42` y `96`, determina qué dos estudiantes son elegidos como padres usando rangos acumulados en orden alfabético.

---

### Ejercicio 2: Selección por Torneo (Armar la Mochila de Viaje — Goldberg)
Se busca optimizar qué objetos llevar en una mochila de senderismo. Se tienen 4 mochilas candidatas en la población actual con su respectiva puntuación de utilidad (*fitness*):
* **Mochila A:** `85 pts`
* **Mochila B:** `40 pts`
* **Mochila C:** `92 pts`
* **Mochila D:** `60 pts`

**Tareas:**
1. Ejecuta una **Selección por Torneo de tamaño $k = 2$** para elegir a 2 padres, sabiendo que en la Ronda 1 compiten `(Mochila B vs. Mochila D)` y en la Ronda 2 compiten `(Mochila A vs. Mochila C)`.
2. Explica qué ocurriría si en la Ronda 1 hubieran competido `(Mochila A vs. Mochila C)` y en la Ronda 2 `(Mochila B vs. Mochila D)`.

---

### Ejercicio 3: Identificación y Aptitud de Esquemas (*Schemata* — Holland)
En la teoría de Holland, un **esquema** es una plantilla formada por `0`, `1` y el comodín `*` (que acepta cualquier valor). Dada la siguiente población de cromosomas de longitud $L = 5$ y sus aptitudes:
* $I_1 = \text{11010}$ $\rightarrow$ *Fitness* = `20`
* $I_2 = \text{10111}$ $\rightarrow$ *Fitness* = `30`
* $I_3 = \text{01011}$ $\rightarrow$ *Fitness* = `10`
* $I_4 = \text{11110}$ $\rightarrow$ *Fitness* = `40`

**Tareas:**
1. Determina qué individuos de la población coinciden (*hacen match*) con el esquema $H = \text{1**1*}$.
2. Calcula el **orden** $o(H)$ (número de posiciones fijas), la **longitud de definición** $\delta(H)$ (distancia entre el primer y último bit fijo) y la **aptitud promedio** $f(H)$ del esquema $H$.

---

### Ejercicio 4: Cruce de Un Punto y Dos Puntos (Holland)
Dados dos cromosomas padres seleccionados para reproducirse:
* **Padre A:** `1 1 0 0 1 0 1 1`
* **Padre B:** `0 0 1 1 0 1 0 0`

**Tareas:**
1. Obtén los dos hijos resultantes aplicando un **cruce de un punto** después del 3.er bit (`1 1 0 | 0 1 0 1 1`).
2. Obtén los dos hijos resultantes aplicando un **cruce de dos puntos** cortando después del 2.º bit y después del 6.º bit (`1 1 | 0 0 1 0 | 1 1`).

---

### Ejercicio 5: Cruce Uniforme con Máscara Binaria (Goldberg)
Goldberg analizó el cruce uniforme como alternativa cuando las posiciones de los genes no tienen dependencia espacial entre sí. Dados:
* **Padre A:** `1 0 1 1 0 1`
* **Padre B:** `0 1 0 0 1 0`
* **Máscara aleatoria:** `1 0 0 1 1 0` (donde `1` significa copiar del Padre A y `0` copiar del Padre B).

**Tareas:**
1. Construye paso a paso al **Hijo 1** aplicando la máscara.
2. Construye al **Hijo 2** invirtiendo la regla de la máscara (`0` copia de A, `1` copia de B).

---

### Ejercicio 6: Mutación *Bit-Flip* y Tasa de Mutación (Holland)
Se tiene el siguiente cromosoma hijo recién creado tras el cruce:
* **Cromosoma:** `1 0 0 1 1 0 1 0`

Al aplicar el operador de mutación con tasa $p_m = 0.10$, se generan 8 números aleatorios uniformes entre $0.00$ y $1.00$ (uno por cada gen):
`[0.45, 0.04, 0.88, 0.71, 0.09, 0.33, 0.92, 0.15]`

**Tareas:**
1. Determina qué bits mutan (aquellos cuyo número aleatorio sea estrictamente menor a $p_m = 0.10$) y escribe el cromosoma resultante.
2. Calcula cuántos bits en promedio mutarían por generación si tuviéramos una población de 50 individuos de longitud $L = 8$ con esta misma tasa $p_m = 0.10$.

---

### Ejercicio 7: Escalamiento Lineal de Aptitud (*Fitness Scaling* — Goldberg)
En una generación avanzada, todos los individuos de una población tienen aptitudes muy altas y casi idénticas, lo que provoca que la selección por ruleta pierda presión selectiva y elija casi al azar:
* $I_1$: `98 pts`
* $I_2$: `99 pts`
* $I_3$: `100 pts`
* $I_4$: `103 pts`

**Tareas:**
1. Calcula la probabilidad de selección en ruleta de $I_1$ e $I_4$ usando los valores originales (sin escalar).
2. Aplica el escalamiento lineal simple $f'(x) = f(x) - 97$ (restando una base cercana al mínimo) y recalcula las nuevas probabilidades de selección de $I_1$ e $I_4$.

---

### Ejercicio 8: Problema Engañoso (*Deceptive Problem* — Goldberg)
Goldberg diseñó funciones engañosas de 3 bits donde los bloques de ceros parecen mejores a simple vista, pero el óptimo global es `111`. La tabla de aptitud es:
* `000` $\rightarrow$ `28`
* `001` $\rightarrow$ `26`
* `010` $\rightarrow$ `22`
* `100` $\rightarrow$ `14`
* `011` $\rightarrow$ `0`
* `101` $\rightarrow$ `0`
* `110` $\rightarrow$ `0`
* `111` $\rightarrow$ `30` (Óptimo global)

**Tareas:**
1. Calcula la aptitud promedio de todos los individuos que empiezan con `0` ($H_0 = \text{0**}$) frente a los que empiezan con `1` ($H_1 = \text{1**}$).
2. Explica por qué un Algoritmo Genético estándar tiende a equivocarse y converger hacia `000` en lugar de `111`.

---

### Ejercicio 9: Problema de la Mochila 0/1 con Penalización (Goldberg)
Deseas llenar una mochila con capacidad máxima de **$10\text{ kg}$** eligiendo entre 4 artículos codificados en un cromosoma binario de 4 bits `[A, B, C, D]`:
* **Bit 1 (A - Laptop):** Peso = $4\text{ kg}$, Valor = `40`
* **Bit 2 (B - Cámara):** Peso = $3\text{ kg}$, Valor = `35`
* **Bit 3 (C - Libro):** Peso = $2\text{ kg}$, Valor = `15`
* **Bit 4 (D - Tienda de campaña):** Peso = $6\text{ kg}$, Valor = `50`

La función de aptitud de Goldberg con penalización lineal es:
$$\text{Fitness} = \begin{cases} \text{Valor Total} & \text{si } \text{Peso Total} \le 10 \\ \text{Valor Total} - 20 \times (\text{Peso Total} - 10) & \text{si } \text{Peso Total} > 10 \end{cases}$$

**Tareas:**
1. Evalúa la aptitud de los individuos $I_1 = \text{1110}$, $I_2 = \text{1001}$ y $I_3 = \text{1101}$.
2. Indica cuál de los tres individuos tiene mayor probabilidad de sobrevivir y por qué $I_3$ es castigado aunque sume más valor bruto.

---

# Algoritmos genéticos: soluciones de los 10 ejercicios

Inteligencia Artificial · Clase 10


| Ejercicio | Tema | Láminas |
|---|---|---|
| 9 | Mochila 0/1 con penalización | 15–16 |
| 1 | Selección por ruleta | 22–23 |
| 7 | Escalamiento lineal de aptitud | 27–28 |
| 2 | Selección por torneo | 30–31 |
| 4 | Cruce de un punto y de dos puntos | 33–34 |
| 5 | Cruce uniforme con máscara | 37–38 |
| 6 | Mutación bit-flip | 42–43 |
| 10 | Mutación por intercambio (swap) | 44–45 |
| 3 | Esquemas de Holland | 52–53 |
| 8 | Problema engañoso | 60–61 |

---

## Ejercicio 1. Selección por ruleta (la tómbola de boletos)

**Datos:** Ana 10, Luis 6, Carlos 3, Sofía 1. Números aleatorios: 42 y 96.

**1. Probabilidad de cada estudiante**

Σ = 10 + 6 + 3 + 1 = **20**

| Estudiante | Calificación | p = f / 20 |
|---|---|---|
| Ana | 10 | **50 %** |
| Luis | 6 | **30 %** |
| Carlos | 3 | **15 %** |
| Sofía | 1 | **5 %** |

**2. Rangos acumulados en orden alfabético (1 a 100)**

| Estudiante | Boletos | Rango |
|---|---|---|
| Ana | 50 | 1 – 50 |
| Carlos | 15 | 51 – 65 |
| Luis | 30 | 66 – 95 |
| Sofía | 5 | 96 – 100 |

- 42 cae en 1 – 50 → **Ana**
- 96 cae en 96 – 100 → **Sofía**

**Padres elegidos: Ana y Sofía.** Sofía solo tenía 5 % y aun así salió: la ruleta favorece a los mejores, pero no excluye a nadie.

---

## Ejercicio 2. Selección por torneo (la mochila de viaje)

**Datos:** A = 85, B = 40, C = 92, D = 60. Torneo de tamaño k = 2.

**1. Rondas originales**

- Ronda 1: B (40) vs D (60) → gana **D**
- Ronda 2: A (85) vs C (92) → gana **C**

**Padres: D y C.**

**2. Rondas intercambiadas**

- Ronda 1: A (85) vs C (92) → gana **C**
- Ronda 2: B (40) vs D (60) → gana **D**

Salen **los mismos padres (C y D)**, solo en otro orden. Los enfrentamientos son idénticos: lo que decide el resultado es **quién se enfrenta a quién**, no el orden de las rondas.

**Observaciones:**
- **A (85, la segunda mejor) queda fuera** porque le tocó enfrentarse a la mejor. Si los pares fueran (A vs B) y (C vs D), ganarían A y C.
- **B, la peor, nunca puede ganar** un torneo binario.

---

## Ejercicio 3. Identificación y aptitud de esquemas (Holland)

**Datos:** I1 = 11010 (20), I2 = 10111 (30), I3 = 01011 (10), I4 = 11110 (40). Esquema H = 1\*\*1\*.

**1. ¿Qué individuos hacen match?**

Las posiciones fijas de H son la **1** y la **4**, y las dos valen 1.

| Individuo | Cromosoma | Posición 1 | Posición 4 | ¿Match? |
|---|---|---|---|---|
| I1 | **1**10**1**0 | 1 ✓ | 1 ✓ | **Sí** |
| I2 | **1**01**1**1 | 1 ✓ | 1 ✓ | **Sí** |
| I3 | **0**10**1**1 | 0 ✗ | 1 ✓ | No |
| I4 | **1**11**1**0 | 1 ✓ | 1 ✓ | **Sí** |

Coinciden **I1, I2 e I4**.

**2. Orden, longitud de definición y aptitud**

- o(H) = número de posiciones fijas = **2**
- δ(H) = 4 − 1 = **3**
- f(H) = (20 + 30 + 40) / 3 = **30**

**Extra:** el promedio de la población es 100 / 4 = 25. Como 30 > 25, el esquema está por encima del promedio, y la selección le dará más copias.

---

## Ejercicio 4. Cruce de un punto y de dos puntos (Holland)

**Datos:** Padre A = 11001011, Padre B = 00110100.

**1. Un punto, después del 3.er bit**

- A = 110 | 01011
- B = 001 | 10100
- Hijo 1 = cabeza de A + cola de B = 110 + 10100 = **11010100**
- Hijo 2 = cabeza de B + cola de A = 001 + 01011 = **00101011**

**2. Dos puntos, después del 2.º y del 6.º bit**

- A = 11 | 0010 | 11
- B = 00 | 1101 | 00
- Hijo 1 = 11 + **1101** + 11 = **11110111**
- Hijo 2 = 00 + **0010** + 00 = **00001000**

Solo se intercambia el segmento central (bits 3 a 6).

---

## Ejercicio 5. Cruce uniforme con máscara binaria (Goldberg)

**Datos:** Padre A = 101101, Padre B = 010010, máscara = 100110.

**Reglas:**
- **Hijo 1:** máscara 1 copia de A, máscara 0 copia de B.
- **Hijo 2:** al revés, máscara 1 copia de B y máscara 0 copia de A.

| Posición | Máscara | A | B | Hijo 1 copia de | **Hijo 1** | Hijo 2 copia de | **Hijo 2** |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | A | 1 | B | 0 |
| 2 | 0 | 0 | 1 | B | 1 | A | 0 |
| 3 | 0 | 1 | 0 | B | 0 | A | 1 |
| 4 | 1 | 1 | 0 | A | 1 | B | 0 |
| 5 | 1 | 0 | 1 | A | 0 | B | 1 |
| 6 | 0 | 1 | 0 | B | 0 | A | 1 |

- **Hijo 1 = 110100**
- **Hijo 2 = 001011**

Como A y B son complementarios, el Hijo 2 es el Hijo 1 con todos los bits invertidos.

---

## Ejercicio 6. Mutación bit-flip y tasa de mutación (Holland)

**Datos:** cromosoma 10011010, pm = 0.10, aleatorios [0.45, 0.04, 0.88, 0.71, 0.09, 0.33, 0.92, 0.15].

**1. Gen por gen** (muta si r < 0.10)

| Gen | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Antes | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| r | 0.45 | **0.04** | 0.88 | 0.71 | **0.09** | 0.33 | 0.92 | 0.15 |
| ¿r < 0.10? | no | **sí** | no | no | **sí** | no | no | no |
| Después | 1 | **1** | 0 | 1 | **0** | 0 | 1 | 0 |

Mutan los genes **2 y 5**: 10011010 → **11010010**

**2. Promedio por generación**

- Bits en la población: 50 · 8 = 400
- Mutaciones esperadas: 400 · 0.10 = **40 bits por generación**
- Por individuo: 8 · 0.10 = 0.8

---

## Ejercicio 7. Escalamiento lineal de aptitud (Goldberg)

**Datos:** I1 = 98, I2 = 99, I3 = 100, I4 = 103. Escalamiento f′ = f − 97.

**1. Sin escalar**

Σ = 98 + 99 + 100 + 103 = **400**

- P(I1) = 98 / 400 = **0.245**
- P(I4) = 103 / 400 = **0.2575**

El mejor tiene apenas 1.05 veces la probabilidad del peor: la ruleta elige casi al azar.

**2. Con f′ = f − 97**

f′ = 1, 2, 3, 6 → Σ = **12**

- P′(I1) = 1 / 12 = **0.083**
- P′(I4) = 6 / 12 = **0.50**

Ahora el mejor tiene 6 veces la probabilidad del peor, y sus copias esperadas pasan de 1.03 a 2.00. El orden no cambia: solo se amplifican las diferencias.

**Cuidado con la base:**
- **Con 98,** I1 vale 0 y nunca sale.
- **Con 99,** I1 tendría una probabilidad negativa.

---

## Ejercicio 8. Problema engañoso (Goldberg)

**Datos:** 000 = 28, 001 = 26, 010 = 22, 100 = 14, 011 = 0, 101 = 0, 110 = 0, 111 = 30.

**1. Aptitud promedio**

| H0 = 0\*\* | Aptitud | H1 = 1\*\* | Aptitud |
|---|---|---|---|
| 000 | 28 | 100 | 14 |
| 001 | 26 | 101 | 0 |
| 010 | 22 | 110 | 0 |
| 011 | 0 | 111 | 30 |
| **Suma** | **76** | **Suma** | **44** |

- f(0\*\*) = 76 / 4 = **19**
- f(1\*\*) = 44 / 4 = **11**

Lo mismo pasa con otros esquemas: \*0\* (17) > \*1\* (13) y 00\* (27) > 11\* (15). El problema es **totalmente engañoso**.

**2. ¿Por qué converge a 000?**

1. **Selección:** multiplica los esquemas de orden bajo con mejor promedio, que aquí son los de ceros.
2. **Cruza:** junta esos bloques y arma 000, que vale 28: una trampa muy atractiva.
3. **Óptimo aislado:** los vecinos de 111 (011, 101 y 110) valen 0. No hay un camino de mejoras hacia él.
4. **Mutación:** pasar de 000 a 111 exige invertir 3 bits a la vez: pm³ = 10⁻⁶ con pm = 0.01.

---

## Ejercicio 9. Mochila 0/1 con penalización (Goldberg)

**Datos:** A Laptop 4 kg / 40, B Cámara 3 kg / 35, C Libro 2 kg / 15, D Tienda 6 kg / 50. Capacidad 10 kg. Penalización 20 por cada kg excedido.

**1. Aptitud**

| Ind. | Cromosoma | Artículos | Peso | Valor | Exceso | Fitness |
|---|---|---|---|---|---|---|
| I1 | 1110 | A + B + C | 9 kg | 90 | 0 | **90** |
| I2 | 1001 | A + D | 10 kg | 90 | 0 | **90** |
| I3 | 1101 | A + B + D | 13 kg | 125 | 3 kg | 125 − 20·3 = **65** |

**2. ¿Quién tiene más probabilidad de sobrevivir?**

- **I1 e I2 empatan** con fitness 90. Con ruleta: Σ = 245 → p(I1) = p(I2) = 0.367 y p(I3) = 0.265.
- **I3 es castigado** porque pesa 13 kg, 3 más de la capacidad. Aunque suma 125 de valor bruto, la penalización de 20 × 3 = 60 lo baja a 65 y lo deja como el peor.
- La penalización no lo elimina (no vale 0): conserva la información de una solución "casi buena".

---

## Ejercicio 10. Mutación por intercambio (swap) en rutas

**Datos:** ruta padre [E1, E2, E3, E4, E5].

**1. ¿Por qué no bit-flip ni reemplazo?**

- Cada gen es una **estación**, no un 0 o 1: no hay nada que "invertir".
- Una ruta es una **permutación**: cada estación debe aparecer exactamente una vez. Cambiar E3 por E1 produce [E1, E2, **E1**, E4, E5]: E1 se revisa dos veces y E3 nunca. La ruta deja de ser válida.

**2. Swap de las posiciones 2 y 5**

- Posición 2 = E2, posición 5 = E5. Se intercambian.
- Ruta mutada: **[E1, E5, E3, E4, E2]**

Sigue siendo válida: solo cambió el orden de visita.

### Ejercicio 10: Mutación por Intercambio (*Swap*) en Rutas de Gasoductos/Logística (Goldberg)
Inspirado en la optimización de redes de tuberías y rutas de inspección de Goldberg, un individuo representa el orden en que una cuadrilla debe revisar 5 estaciones de bombeo:
* **Ruta Padre:** `[E1, E2, E3, E4, E5]`

**Tareas:**
1. Explica por qué no podemos aplicar una mutación *Bit-Flip* ni cambiar una estación al azar por otra (por ejemplo, cambiar `E3` por `E1`).
2. Aplica una **mutación por intercambio (*Swap Mutation*)** seleccionando las posiciones 2 y 5 del cromosoma y muestra la ruta mutada resultante.
