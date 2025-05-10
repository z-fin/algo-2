# Correctitud de un Programa

Decimos que un programa, con una precondición $P$ y una postcondición $Q$, es correcto si y solo si, iniciando en un estado $P$ finaliza su ejecucion y alcanza un estado final que satisface $Q$. Si llamamos $S$ al programa, lo notamos $\{P\} S \{Q\}$ donde $PSQ$ se denomina la tripla de Hoare.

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
- $Q^x_E$ se lee como reemplaza en el predicado $Q$, todas las apariciones libres de la variable $x$ por la expresion $E$

## Weakest Precondition

Llamamos precondición mas debil a la precondición menos restrictiva, es decir, lo minimo que podemos pedir para que el programa concluya con la postcondición $Q$. Lo notamos como $wp(S, P)$

### Axiomas
Para transformar las instrucciones de smallLang a predicados logicos, que finalmente es lo que son las precondiciones

1. $wp(x := E, Q) ≡ def (E) ∧_L  Q^x_E$
2. $wp(skip, Q) ≡ Q$
3. $wp(S1; S2, Q) ≡ wp(S1, wp(S2, Q))$
4. Si $S ≡ if \ B \ then \ S1 \ else \ S2 \ endif$, entonces,
$$wp(S, Q) ≡ def (B) ∧L ((B ∧ wp(S1, Q)) ∨ (¬B ∧ wp(S2, Q)))$$

Utilizando estas reglas podemos ir reconstruyendo las precondiciones apartir de las postcondiciones, y de
hecho, vamos a llegar a la mas debil, siempre. Una vez llegados a la precondición mas debil, lo que nos interesa
chequear es si nuestra precondición inicial era en efecto buena. En particular, nos interesa ver que:
$$P \implies wp(S, Q)$$

### Invariante y Correctitud de Ciclos
para demostrar la correctitud de un ciclo hay que probar que se cumplen dos cosas: primero, que dada la precondición $P$, si corremos el programa con algun ciclo $S$, llegamos a satisfacer la postcondición $Q$; y segundo, que el ciclo termina. 

**teorema del invariante**
Queremos demostrar que el programa, dada la precondición, va a cumplir la postcondición. Llamamos $I$ al invariante de un programa $S$. El invariante seria un predicado tal que $I$ vale antes de comenzar el ciclo, y que, si vale $I$ y $B$ en cualquier iteración del ciclo, entonces $I$ seguira valiendo al finalizar esa iteración.

Dado el invariante $I$, el teorema del invariante dice que el programa es parcialmente correcto, si se cumple que:

1. $P \longrightarrow I$
2. $\{I ∧ B\} S \{I\}$
3. $(I ∧ ¬B) \longrightarrow Q$

es $parcialmente correcto$ porque todavia no sabemos si termina o no.

**teorema de terminación**
Nos ayuda a determinar si un programa finaliza su ejecucion o no utilizando una funcion variante $f_V$. Es como un indicador de cuanto falta para que el programa termine su ejecución. Formalmente, lo definimos como:
Sea V el producto cartesiano de los dominios de las variables del programa, llamamos función variable o $f_V $, a la funcion $f_V : V \rightarrow Z$.
El teorema de terminación dice que, si existe una función $f_V$ , un invariante $I$ y $v_0$ un valor de $f_V$ , tales
que:
1. $\{I ∧ B ∧ fV = v_0\} S \{f_V < v_0\}$
2. $(I ∧ f_V \leq 0) \rightarrow ¬B$
Entonces el programa en algun momento termina.