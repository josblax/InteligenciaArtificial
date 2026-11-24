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

### Ejercicio 10: Mutación por Intercambio (*Swap*) en Rutas de Gasoductos/Logística (Goldberg)
Inspirado en la optimización de redes de tuberías y rutas de inspección de Goldberg, un individuo representa el orden en que una cuadrilla debe revisar 5 estaciones de bombeo:
* **Ruta Padre:** `[E1, E2, E3, E4, E5]`

**Tareas:**
1. Explica por qué no podemos aplicar una mutación *Bit-Flip* ni cambiar una estación al azar por otra (por ejemplo, cambiar `E3` por `E1`).
2. Aplica una **mutación por intercambio (*Swap Mutation*)** seleccionando las posiciones 2 y 5 del cromosoma y muestra la ruta mutada resultante.
