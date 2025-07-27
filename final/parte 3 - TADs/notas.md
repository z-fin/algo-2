# TADs - Tipos Abstractos de Datos

$\rightarrow$ *"Tipos de datos"* porque definen conjunto de valores y las operaciones que se pueden realizar sobre ellos.
$\rightarrow$ *"Abstractos* porque, para utilizarlos, no se necesita conocer los detalles de la representacion interna ni como estan implementadas las operaciones.

Definen el "que" y no el "como" y son una forma de modularizacion a nivel de datos.

**Caracteristicas**
1. Instancias: descriptas a traves de **observadores**.
2. Operaciones: indican que se puede hacer con una instancia del TAD.

Los observadores se caracterizan por ser *completos.* A partir de ellos se debe poder distinguir si dos instancias son distintas entre si. Ademas, todas las operaciones tienen que poder ser descriptas a traves de los observadores.

---

### Diseno de TADs

Se basa en:
- Elegir una estructura de representacion con tipos de datos
- Escribir algoritmos para todas las operaciones que respeten la especificacion del TAD
Puede haber muchos disenos para un mismo TAD (think like arquitectura vs organizacion de una computadora). Mientras respeten la especificacion, quien haga uso del TAD podra elegir un diseno u otro sin cambiar su programa.

**Def** Invariante de Representacion $InvRep$: es un predicado que nos indica que conjuntos de valores son instancias validas de la implementacion. Se tiene que cumplir siempre al entrar y salir de cada operacion. Es decir, para cualquier operacion del modulo, se tiene que cumplir la siguiente tripla de Hoare:
$$\{InvRep(P')\} \ Op(P', ..) \ \{InvRep(P') \}$$

**Def** Funcion de Abstraccion: nos indica, dada una *instancia de implementacion*, a que *instancia del TAD* corresponde. O sea, que instancia del TAD es su *abstraccion*. Hace referencia a las variables de estado de la implementacion y a los observadores del TAD (vincula unos con otros).
- No es siempre inyectiva: puede validar dos instancias a la misma representacion.
- No es siempre sobreyectiva: puede haber instancias que no sean imagen.

---
### Verificacion de Correctitud
Para demostrar que la implementacion de un TAD es correcta respecto de una especficacion hay que demostrar para cada operacion:
1. La operacion conserva el invariante de representacion.
2. El algoritmo respeta la precondicion y postcondicion del TAD.

---
### Memoria dinamica vs estatica

- Stack: se usa para la memoria estatica - cada vez que se ejecuta una rutina, se arma un frame con memoria estatica que pide el procedimiento. Aca se almacenan los parametros primitivos (bool, int, etc) que se pasan por valor y la asignacion se hace por copia. Cuando finaliza la ejecucion, el mismo frame se desapila y esa memoria se libera automaticamente.
- Heap: se usa para memoria dinamica - es un espacio de memoria para almacenar objetos a los que se accede por medio de referencias (punteros). Voy a necesitar una funcion para hacer una copia (y explicitar que es por copia); en la asignacion se hace *aliasing*. Para liberar memoria dinamica se procede segun 3 paradigmas:
	1. Gestionada por programador (e.g. malloc(), free())
	2. Gestionada por garbage collector
	3. Mecanismo de ownership