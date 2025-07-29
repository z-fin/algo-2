### ABB - Arbol Binario de Busqueda
Para todo nodo los valores de los elementos en su subarbol izquierdo son menores que el valor del nodo y los valores de los elementos en su subarbol derecho son mayores. Ademas, cada nodo tiene un maximo de 2 hijos.

Invariante de representacion:
Para todo nodo `N`:
- Todos los nodos en el **subárbol izquierdo** de `N` tienen valores **menores** que `N.valor`.
- Todos los nodos en el **subárbol derecho** de `N` tienen valores **mayores** que `N.valor`.
- No hay nodos duplicados.


| Operacion       | Caso     | Complejidad | Nota                                                      |
| --------------- | -------- | ----------- | --------------------------------------------------------- |
| Insercion       | Peor     | O(n)        | Árbol degenerado (ej: inserciones ordenadas).             |
| Insercion       | Promedio | O(log n)    | Asume inserción aleatoria (árbol balanceado en promedio). |
| Borrar nodo     | Peor     | O(n)        | Incluye encontrar el nodo (árbol degenerado).             |
| Borrar nodo     | Promedio | O(log n)    | Asume árbol balanceado.                                   |
| Encontrar valor | Peor     | O(n)        | Árbol degenerado                                          |
| Encontrar valor | Promedio | O(log n)    | Asume árbol balanceado.                                   |

---
### AVL
Es igual a un ABB pero esta balanceado en altura, es decir, las alturas de los subárboles izquierdo y derecho de cada nodo difieren en a lo sumo una unidad. Recordar factor de balanceo.

Invariante de representacion:
- Cumple el invariante de un ABB.
- Para todo nodo `N`, la diferencia de alturas entre sus subárboles izquierdo y derecho es **≤ 1** 
			`|altura(subárbol_izq) - altura(subárbol_der)| ≤ 1`

Para agregar un elemento puede ser necesario realizar rotaciones:
- RR: inserción en el subárbol derecho de un hijo derecho (del nodo que se desbalancea)
- LR: inserción en el subárbol izquierdo de un hijo derecho (del nodo que se desbalancea)
- RL: inserción en el subárbol derecho de un hijo izquierdo (del nodo que se desbalancea)
- LL: inserción en el subárbol izquierdo de un hijo izquierdo (del nodo que se desbalancea)
Idem para borrar un elemento.



| Operacion       | Caso            | Complejidad |
| --------------- | --------------- | ----------- |
| Insercion       | Peor y promedio | O(log n)    |
| Borrar hoja     | Peor y promedio | O(log n)    |
| Encontrar valor | Peor y promedio | O(log n)    |


---
**Arboles de Fibonacci**
Son una variante de los árboles AVL que permiten un balanceo menos estricto para reducir el número de rotaciones en inserciones y eliminaciones, a cambio de una altura ligeramente mayor pero aún acotada. - En lugar de exigir ∣FB∣≤1∣FB∣≤1, permite que la diferencia de alturas entre subárboles sea **proporcional al logaritmo del tamaño del árbol**.
Formalmente, para un nodo $v$, la altura $h(v)$ cumple:$$h(v) \leq c⋅log⁡_2(n_v)$$ donde $n_v$​ es el numero de nodos en el subarbol de $v$. Mantiene una altura de $log(n)$, evitando algunas rotaciones.

Invariante de representacion: #todo

| Operacion       | Caso            | Complejidad |
| --------------- | --------------- | ----------- |
| Insercion       | Peor y promedio | O(log n)    |
| Borrar hoja     | Peor y promedio | O(log n)    |
| Encontrar valor | Peor y promedio | O(log n)    |

---
**Colas de Prioridad - Heaps**
	Optimo para acceso de minimo, maximo. Heap es la implementacion mas eficiente de una cola de prioridad. Cumple:
- Arbol binario perfectamente balanceado
- La clave (prioridad) de cada nodo es mayor o igual que las de sus hijos (No es un ABB!!!)
- Todo subarbol es tambien un heap
- Suele ser izquierdista, es decir, que se empieza llenando desde la derecha
Nota: esto describe un max heap pero tambien puede haber un min heap.

Heapify up/down: algoritmo para mantener la condicion de heap.

Invariante de representacion: #todo

| Operación               | Complejidad (Peor) | Complejidad (Promedio) | Explicación                             |
| ----------------------- | ------------------ | ---------------------- | --------------------------------------- |
| **Insertar**            | `O(log n)`         | `O(1)` (amortizado)    | Rebalanceo con "heapify up".            |
| **Extraer raíz**        | `O(log n)`         | `O(log n)`             | Rebalanceo con "heapify down".          |
| **Obtener mínimo/máx**  | `O(1)`             | `O(1)`                 | Siempre es la raíz.                     |
| **Buscar un elemento**  | `O(n)`             | `O(n)`                 | No hay orden total (solo parcial).      |
| **Heapify** (construir) | `O(n)`             | `O(n)`                 | Más eficiente que insertar uno por uno. |
**Representacion con array**
Se puede utilizar un array para representar un heap cumpliendo el siguiente invariante:

Para un nodo en la posición `i`:
- Posicion hijo izquierdo: `2i + 1`
- Posicion hijo derecho: `2i + 2`.
- Posicion padre: `⌊(i−1)/2⌋`.

Esta representacion no es eficiente para busqueda (O(n)) pero si para acceder a la raiz (O(log n)). Se puede utilizar ademas de para colas de prioridad para el heapsort.

**Algoritmo de Floyd** - "heapificar" un arreglo
Este algoritmo nos va a permitir construir un heap en base a un arreglo cualquiera en tiempo lineal O(n).

---
**Tries**
Arboles k-arios que se usan para guardar strings y poder buscarlos de forma eficiente. Cada nodo representa un caracter y las aristas conectan caracteres secuenciales, el nodo final marca el final de la palabra.

Invariante de representacion: #todo

| Operación               | Complejidad | Explicación                                        |
| ----------------------- | ----------- | -------------------------------------------------- |
| **Inserción**           | `O(m)`      | `m` = longitud de la palabra insertada.            |
| **Búsqueda (exacta)**   | `O(m)`      | `m` = longitud de la palabra buscada.              |
| **Búsqueda (prefijos)** | `O(m)`      | Encontrar todas las palabras con un prefijo dado.  |
| **Eliminación**         | `O(m)`      | `m` = longitud de la palabra a eliminar.           |
| **Espacio**             | `O(n * m)`  | `n` = número de palabras, `m` = longitud promedio. |

---
**PATRICIA trie - Practical Algorithm To Retrieve Information Coded in Alphanumerical**
Es una optimización del Trie que comprime nodos con un único hijo. Solo se crean nodos internos cuando hay múltiples prefijos divergentes. Ejemplo: En un Trie estándar, la ruta `c → a → t` para `"cat"` se puede comprimir en una sola arista `"cat"`

Invariante de representacion: #todo

| Operación              | Complejidad | Explicación                                                  |
| ---------------------- | ----------- | ------------------------------------------------------------ |
| **Inserción**          | `O(m)`      | `m` = longitud de la palabra (peor caso).                    |
| **Búsqueda (exacta)**  | `O(m)`      | Comparación carácter por carácter.                           |
| **Búsqueda (prefijo)** | `O(m)`      | Eficiente gracias a la compresión.                           |
| **Eliminación**        | `O(m)`      | Similar a la inserción.                                      |
| **Espacio**            | `O(n)`      | `n` = número de palabras (mucho mejor que un Trie estándar). |

---
**Tablas de Hash**
Es una estructura que asocia claves con valores mediante una funcion de hash. Permite operaciones en O(1), si no hay colisiones.
Una buena funcion de hashing es aquella que satisface la propiedad de uniformidad simple: distribuye las claves de forma uniforme e independiente entre valores de 0 y m−1. Es dificil determinar esto porque no conocemos la distribucion probabilistica de las claves por ende en la practica se usan heuristicas para crear funciones de hash "buenas".


Invariante de representacion: #todo

Resolucion de colisiones:
-  **Direccionamiento cerrado (concatenacion)**: Si dos claves colisionan, se almacenan en la misma posición usando una lista u otra estructura.
-  **Direccionamiento abierto:** todos los elementos se guardan en la tabla. empezamos desde una posicion inicial en la tabla, determinada por la clave, y vamos barriendo sobre la tabla computando la secuencia de entradas a visitar, hasta que encontremos al elemento o hasta que tengamos la certeza de que el elemento no esta presente en la tabla. Como todos los elementos se almacenan en la tabla, es posible que la tabla se llene, por lo que debemos tener algun mecanismo de redimensionamiento (rehashing): elegir un nuevo tama˜no para la tabla, una nueva funcion de hash y reubicar todos los elementos de la tabla

Como recorremos la tabla en direccionamiento abierto:
- Hashing doble: Técnica de direccionamiento abierto que usa una segunda función de hash para calcular el paso de sondeo, reduciendo aglomeración.
-  Barrido lineal: sufre de aglomeracion primaria - Primary clustering is the tendency for a collision resolution scheme such as linear probing to create long runs of filled slots near the hash position of keys
- Barrido cuadratico:  sufre de aglomeracion secundaria - Secondary clustering is the tendency for a collision resolution scheme such as quadratic probing to create long runs of filled slots away from the hash position of keys.

| Operación       | Complejidad (Promedio) | Complejidad (Peor Caso) | Condiciones                                                              |
| --------------- | ---------------------- | ----------------------- | ------------------------------------------------------------------------ |
| **Inserción**   | `O(1)`                 | `O(n)`                  | Colisiones excesivas (hash degenerado).                                  |
| **Búsqueda**    | `O(1)`                 | `O(n)`                  | Todas las claves en un mismo bucket en caso de direccionamiento directo. |
| **Eliminación** | `O(1)`                 | `O(n)`                  | Mismo que búsqueda.                                                      |
| **Espacio**     | `O(n)`                 | `O(n)`                  | `n` = número de elementos.                                               |
