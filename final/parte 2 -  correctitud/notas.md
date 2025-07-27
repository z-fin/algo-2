# Correctitud de un Programa

Decimos que un programa, con una precondición $P$ y una postcondición $Q$, es correcto si y solo si, iniciando en un estado $P$ finaliza su ejecucion y alcanza un estado final que satisface $Q$. Si llamamos $S$ al programa, lo notamos $\{P\} S \{Q\}$ donde $\{P\} S \{Q\}$ se denomina la **tripla de Hoare**.

---
## SmallLang

Lenguaje imperativo minimo y sencillo con dos instrucciones basicas:

## Instrucciones Basicas
| Instrucción | Símbolo | Descripción                     | Ejemplo      |
|-------------|---------|---------------------------------|-------------|
| **No-op**   | `skip`  | No realiza ninguna operación    | `skip`      |
| **Asignación** | `:=` | Asigna un valor a una variable | `x := 42`   |

## Estructuras de Control Comparativas

| Estructura      | Sintaxis                          | Componentes                     | Ejemplo                          | Diagrama de Flujo       |
|-----------------|-----------------------------------|----------------------------------|----------------------------------|-------------------------|
| **Secuencia**   | `S1; S2`                          | - `S1`: Primer programa<br>- `S2`: Segundo programa | `x := 1; y := x+1`               | `[S1] → [S2]`           |
| **Condicional** | `if B then S1 else S2 endif`      | - `B`: Expresión booleana<br>- `S1`: Rama verdadera<br>- `S2`: Rama falsa | `if x>0 then y:=1 else y:=0 endif` | `B → [S1]` o `[S2]`     |
| **Ciclo**       | `while B do S endwhile`           | - `B`: Condición de continuación<br>- `S`: Cuerpo del bucle | `while n>0 do n:=n-1 endwhile`   | `[B] → [S] → [B] → ...` |

## Predicados Nuevos: $def(E)$ y $Q^x_E$
- $def (E)$ son las condiciones necesarias para que $E$ este definida
- $Q^x_E$ se lee como: reemplaza en el predicado $Q$, todas las apariciones libres de la variable $x$ por la expresion $E$

## Weakest Precondition

Llamamos precondición mas debil a la precondición menos restrictiva, es decir, lo minimo que podemos pedir para que el programa $S$ concluya con la postcondición $Q$. Lo notamos como $wp(S, P)$.

### Propiedades

1. *Monotonia*: si $Q \implies R$ entonces $wp(S, Q) \implies wp(S, R)$
2. *Distributividad*:
	- $wp(S, Q) \land wp(S, R) \implies wp(S, Q \land R)$
	- $wp(S, Q) \lor wp(S, R) \implies wp(S, Q \lor R)$
3. *"Excluded Miracle"*: $wp(S, false) ≡ false$
### Axiomas

$\rightarrow$ Para transformar las instrucciones de smallLang a predicados logicos que, finalmente, es lo que son las precondiciones

1. $wp(x := E, Q) ≡ def (E) ∧_L  Q^x_E$
2. $wp(skip, Q) ≡ Q$
3. $wp(S1; S2, Q) ≡ wp(S1, wp(S2, Q))$
4. Si $S ≡ if \ B \ then \ S1 \ else \ S2 \ endif$, entonces,
$$wp(S, Q) ≡ def (B) ∧L ((B ∧ wp(S1, Q)) ∨ (¬B ∧ wp(S2, Q)))$$

Utilizando estas reglas podemos ir reconstruyendo las precondiciones a partir de las postcondiciones y, de hecho, vamos a llegar a la mas debil, siempre. Una vez llegados a la precondición mas debil, lo que nos interesa chequear es si nuestra precondición inicial era, en efecto, buena. En particular, nos interesa ver que:
$$P \implies wp(S, Q)$$

**Teorema** una tripla de Hoare es valida si y solo si $P \implies wp(S, Q)$


Hay un quinto axioma que describe la weakest precondition de un ciclo. Sin embargo, no puede usarse mecanicamente porque resulta en una formula infinitaria. Por esta razon vamos a usar dos teoremas para la demostracion de correctitud de ciclos.

---
### Correctitud de Ciclos

Para demostrar la correctitud de un ciclo hay que probar que se cumplen dos cosas: primero, que dada la precondición $P$, si corremos el programa con algun ciclo $S$, llegamos a satisfacer la postcondición $Q$; y segundo, que el ciclo termina. 

**Teorema del Invariante** si existe un predicado $I$ tal que:
1. $P \longrightarrow I$
2. $\{I ∧ B\} S \{I\}$
3. $(I ∧ ¬B) \longrightarrow Q$
Entoncess, el ciclo $\text{while(B) do S endwhile}$ es *parcialmente* correcto respecto de la especificacion $(P_c, Q_c)$. 

Caracteristicas utiles para encontrar un buen invariante:
1. Refleja la hipotesis inductiva del ciclo.
2. Deberia incluir el rango de las variables de control del ciclo.
3. Deberia incluir alguna afirmacion sobre el acumulador.

Ahora bien, no es suficiente con demostrar que existe tal invariante para demostrar que el ciclo es correcto puesto que podria suceder que el ciclo no termine. Por lo tanto, necesitamos un mecanismo para verificar que el ciclo termina.

**Teorema de Terminación de Ciclo** sea $V$ el producto cartesiano de los dominios de las variables del programa $S$ y sea $I$ un invariante del ciclo $\text{while B do S endwhile}$. Si existe una funcion $f_v: V \rightarrow Z$ tal que:
1. $\{I ∧ B ∧ fV = v_0\} S \{f_V < v_0\}$
2. $(I ∧ f_V \leq 0) \rightarrow ¬B$
Entonces, la ejecucion del ciclo siempre termina.

**Teorema** sean un predicado $I$ y una funcion $f_v: V \rightarrow Z$ (donde $V$ es el producto cartesiano de los dominios de las variables del programa), supongamos que $I \implies def(B)$ si se cumple el Teorema del Invariante y el Teorema de Terminacion de Ciclo, entonces la siguiente tripla de Hoare es valida:
$$\{P_c\} \text{while B do S endwhile} \{Q_c\}$$

En particular, si esa tripla de Hoare es valida, por definicion podemos afirmar que existe la precondicion mas debil $wp(\text{while B do S endwhile}, Q_c)$. Concluimos que el ciclo es correcto.

**Importante!** Demostrar que se cumplen los dos teoremas no es lo mismo que encontrar la precondicion mas debil del ciclo. Solo estamos demostrando que esa precondicion existe.


---

