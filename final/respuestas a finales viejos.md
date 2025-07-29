a. Como se computa la weakest precondition de un ciclo?
b. Por que es necesario introducir el invariante de ciclo para algunos casos?
c. Por que es necesario que la tripla de hoare {I&B} S {I} sea valida?
d. De un ejemplo donde se puede probar {I&B} S {I} pero no {I} S {I}

a. La weakest precondition se computa por medio del axioma 5 que establece:  
$$wp(\text{while B do S endwhile}, Q) ≡ \sum_{i \geq 0} H_i(Q)$$
donde
- $H_0(Q) ≡ def(B) \land ¬B \land Q$ 
- $H_{k + 1} ≡ def(B) \land B \land wp(S, H_k(Q))$ para $k > 0$

En otras palabras, la weakest precondition resulta de hacer $H_0(Q) \land H_1(Q) \land ... \land H_k(Q)$ donde k es la cantidad de iteraciones. Si sabemos la cantidad de iteraciones usamos este axioma y encontramos la weakes precondition. Sin embargo, puede suceder que a priori no sepamos cuantas iteraciones van a ejecutarse, con lo cual esto resulta en una formula infinitaria y no puede usarse de manera mecanica.

b. Siguiendo con el punto anterior, puede suceder que el axioma 5 resulte en una formula infinitaria (en los casos en los que no sabemos cuantas iteraciones vamos a hacer). En estos casos necesitamos otro mecanismo para poder demostrar correctitud y aqui es donde entra el invariante del ciclo que es una afirmacion (generalmente sobre las variables de control y el rango de estas) que se cumple *siempre*, tanto al entrar al ciclo como al salir en cada iteracion. El invariante por si solo no nos da ninguna informacion acerca de la correctitud del ciclo, sin embargo, si podemos probar las 3 condiciones del teorema del invariante tambien podemos afirmar que el ciclo es parcialemente correcto (parcialmente porque falta demostrar que el ciclo termina siempre)

c. Que la tripla de Hoare $\{ I \land B\} \ S \{I\}$ sea valida implica, por teorema de tripla de Hoare, que $(I \land B) \implies wp(S, I)$; o sea, que si se cumple la hipotesis $(I \land B)$ entonces al finalizar el programa $S$, el invariante se sigue cumpliendo que es, en esencia, lo que queremos demostrar en el teorema del invariante; que el invariante se mantiene.

d. No se, me mataste xddd



---

Describir o demostrar la inexistencia de alguna estructura sobre colas de prioridad con las siguientes operaciones:
   a. Agregar elemento en O(1) y sacar mínimo elem en O(n)
   b. Agregar elemento en O(n) y sacar minimo elem en O(1)
   c. Agregar elemento y sacar mínimo en O(log n)
   d. Agregar elemento y sacar mínimo en O(log log n)
La descripción tiene que incluir el invariante de representación y la función abstracción.


a. Se puede hacer con una lista enlazada normal. Agregar elemento seria hacer que el ultimo elemento apunte a mi nuevo elemento que es O(1). Luego, encontrar el minimo en O(n) se puede hacer de manera sencilla, simplemente recorriendo todos los elementos de la lista.
- InvRep: La lista puede contener cualquier orden de elementos, pero todos deben ser comparables
- Abs(L) = {multiconjunto de elementos en L}

b. Se puede hacer manteniendo una lista enlazada ordenada, o sea, cada vez que vamos a agregar un elemento recorremos toda la lista (O(n)) hasta encontrar la ubicacion del nuevo elemento. Podemos encontrar el minimo en O(1) porque la lista esta ordenada y el minimo siempre estara en el mismo lugar (el principio), a su vez, desencolar este minimo tambien es O(1) puesto que solo necesito cambiar hacia donde apunta un nodo (el nuevo minimo ahora apunta a null)
- InvRep: La lista debe estar ordenada ascendentemente en todo momento
- Abs(L)={multiconjunto de elementos en L donde Li < Li+1 para todo i < |L|}

c. Se puede hacer usando un min_heap. Agregamos un elemento al final y luego usamos heapify up que corre en log n para mantener el invariante del heap. Y para encontrar el minimo, este siempre estara en la raiz; o sea encontrarlo es O(1) pero desencolarlo cuesta log n puesto que tenemos que hacer un heapify down para mantener el invariante del heap.
- InvRep: mismo InvRep que un min_heap - para cada nodo sus hijos son mayores y cada subarbol es tambien un heap.
- Abs(L)= no se xd

d. No es posible por la cota inferior de algoritmos de sorting.


---

   a. Explicar con palabras cual es el invariante que hace un ABB un AVL
   b. Dar un algoritmo en tiempo lineal que verifique que un ABB sea un AVL
   c. Dar un ejemplo de borrado de un elemento en AVL que requiera mas de 1 rotacion

a. El AVL tiene como invariante, ademas de que es un arbol binario donde el subarbol izquierdo de cada nodo contiene elementos menores a si mismo y el derecho contiene elementos mayores, que para cada nodo el modulo de su factor de balanceo en altura no puede ser mayor a 1. El factor de balanceo es el valor que viene de calcular la diferencia de altura entre el subarbol izquierdo y el derecho.

b. El algoritmo seria: empezando por las hojas ir calculando el factor de balanceo de cada nodo en nivel creciente. Tendria que quedarme con un array de tuplas para mantener el valor de altura de subarbol derecho y altura de subarbol izquierdo para luego hacer los caculos. O sea:

```c++

bool esAvl(Tree tree) {
	//  mi clase Arbol tiene un array donde encuentro las hojas, ese proc en si es lineal porque es recorrer el arbol, por ejemplo con dfs O(n + m) 
	vector<Nodo> hojas = tree.getHojas();
	Queue<Nodo> queue;
	// O(# de hojas) <= O(n)
	for (int i = 0; i < hojas.size(); i++) {
		Nodo curr = hojas[i];
		curr.setFactorBalanceo(0);
		queue.push(curr.getPadre())
	}

	//O(n - # de hojas) <= O(n) sigue siendo lineal
	while (!nodos.empty()) {
		Nodo curr = nodos.pop();
		int cantHijos = curr.getCantHijos();
		int factorDeBalanceo = curr.getSizeSubarDer() - curr.getSizeSubarlIzq() + cantHijos;
		// si algun factor de balanceo es mayor a 1 entonces no es un AVL
		if (mod(factDeBalanceo) > 1) return false;
		curr.setFactorBalanceo(factorDeBalanceos);
		queue.push(curr.getPadre());
	}
	// si termino de visitar todos los nodos entonces es AVL
	return true;
}
```

c.  Hay 4 tipos de balancear: RR , LL, RL, LR. Los dos primeros resultan en una unica rotacion mientras que los ultimos dos son dos rotaciones ya que primero tenemos que acomodar el primer hijo y luego "transformarlo" en el padre de su anterior padre. Por ejemplo un balanceo RL seria:

```
	    30
	   /  \
	 20	   50
		  /
	     40
```
Si eliminamos el nodo de valor 20, nos queda un arbol desbalanceado puesto que el factor de balanceo de 30 es 0 - 2 = -2. Para balancearlo nuevamente necesitamos primero rotar al 40 de forma tal que quede como hijo directo del 30
```
	    30
           \
		   40
		     \
		     50
```

El arbol sigue desbalanceado, por lo que necesitamos hacer una rotacion mas y poner al 40 como la raiz y al 30 como su hijo


```
	    40
	   /  \
	 30	   50
```

Ahora el arbol esta balanceado.

---

Cómo haciamos para determinar la cota inferior para todos los algoritmo de ordenamiento que no tenga ninguna hipotesis extra sobre el arreglo de entrada?

Usamos un arbol binario de decision para representar todas las comparaciones entre dos elementos. O sea, un grafo donde los vertices son comparaciones "es a_i < a_j?", y las aristas representan si ese predicado es verdadero o falso. Luego, las hojas del grafo son los posibles ordenes del arreglo y un camino desde la raiz a la hoja representa una posible permutacion del arreglo (que puede o no estar ordenada). Hay n! permutaciones (ordenes) posibles. Como el arbol es binario la altura es $log_2(n!)$. Esto quiere decir que en el peor caso, independientemente de que algoritmo usemos, siempre vamos a hacer un minimo de $log_2(n!)$ comparaciones. Por ultimo, usamos la aproximacion de Sterling y tenemos que  $log_2(n!) = \Omega(n \ log \ n)$.

----

En un caso hipotetico en donde un programador se equivoca en la implementacion del hashing doble haciendo que una función siempre sea constante. Explicar que pasaria en el caso de que la primera funcion sea cte y que pasaria si la segunda funcion sea cte

Si la primera funcion es constante todas las claves van a colisionar en el primer intento y la eficiencia va a depender en que la segunda funcion distribuya bien las claves. Si la segunda es constante seria como tener un barrido lineal (o cuadratico depende del valor de la constante), o sea habria mas clustering.



---


Qué dificultades hay para computar la WP de un ciclo. ¿Como se soluciona en la práctica?

Esto ya lo respondi arriba.


---
¿Si probé la tripla de Hoare [P, C, Q], es cierto que [P', C, Q'] vale para P', Q' tales que P implica P' y Q implica Q'? Justificar

No. (P,C,Q) significa que P => wp(C, Q) que es lo mismo que decir partiendo de una precondicion P si corremos el programa C entonces obtenemos la postcondicion Q. P => P' no es condicion suficiente para que (P',C,Q') sea valida porque puede suceder que P' no implique P y entonces nuestra precondicion no se cumple.

Ejemplo:
P := x > 5
C := y = 2 * x
Q := y > x + 2 
esto es valido pero
P' = -inf < x < +inf
Q' = y > x
Se puede ver que P => P' puesto que el rango de P esta incluido en el rango de P' y Q => Q' por lo mismo. Sin embargo en el caso de que x sea un numero negativo, no se cumple la postcondicion.



---

Como puedo sintetizar la postcondición para implementación de un método de un TADs con una representación dada. Brinde un ejemplo (puede ser esquemático)

No entiendo la pregunta


---
¿Qué usos le dimos en la materia al invariante de representación de una estructura de datos?

No me acuerdo porque la curse hace 5 cuatris pero por las diapos diria que son para explicar que caracteriza a la estructura. Por ejemplo el invariante de un ABB es que es un arbol binario y los elementos del subarbol izq son menores al nodo y los del derecho mayores; asi nos podemos asegurar de chequear si alguna implementacion de ABB es correcta viendo si cumple esa condicion.



---
¿Qué propiedad se le podría pedir al mecanismo de gestión de colisiones elegido en el hashing abierto para garantizar que no se rechace un elemento si todavía hay lugar en el arreglo?

? que haga un buen barrido y que no tenga aglomeracion? no se



---

¿Para qué usamos una versión levemente modificada de heap en el contexto de ordenamiento en memoria secundaria?

No tengo ni la mas remota idea
