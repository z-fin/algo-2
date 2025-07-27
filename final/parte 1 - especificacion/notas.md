# Especificación Formal

## Definición
La **especificación** es el proceso mediante el cual se define formalmente:
- El problema a resolver  
- Los requisitos  
- Los parámetros  

*Importante*: **No** define la implementación, es el "que" y no el "como .

## Estructura Básica

### Sintaxis
```
proc nombre(parámetros) {
    requiere { precondiciones }
    asegura { postcondiciones }
}
```

## Componentes
|Concepto|	Descripción|
|-|-|
|Precondición|	Obligación del usuario (condiciones que deben cumplir los valores de entrada)|
|Postcondición| 	Obligación del programador (resultado garantizado)|

## Tipos de Parámetros
|Modificador|	Descripción|
|-|-|
|in|Solo lectura (no puede ser modificado)|
|out|Solo escritura (valor de salida exclusivo)|
|inout|	Entrada/Salida (valor puede ser modificado)|

## Ejemplo
```
proc incrementar(inout x: Z) {
    requiere: { True }
    asegura: { x = old(x) + 1 }
}
```

## Tipos de Datos

### Tipos Básicos
| Tipo       | Nombre              | Descripción                          | Ejemplos          |
|------------|---------------------|--------------------------------------|-------------------|
| `Z`        | Enteros             | Números enteros                      | `-3, 0, 42`       |
| `R`        | Reales              | Números con decimales                | `3.14, -0.001`    |
| `Bool`     | Booleanos           | Valores lógicos                      | `True, False`     |
| `Char`     | Caracteres          | Símbolos alfanuméricos               | `'a', '@', '9'`   |

### Tipos Compuestos
| Tipo               | Nombre              | Descripción                          | Ejemplo                     |
|--------------------|---------------------|--------------------------------------|-----------------------------|
| `enum`             | Enumerado           | Conjunto de constantes               | `enum Dirección {Norte, Sur}`|
| `T0 × T1 × ...`    | Tupla               | Agrupación ordenada de valores       | `(1, True, 'A')`            |
| `seq〈T〉`          | Secuencia           | Colección ordenada de elementos      | `[1, 2, 3]`, `"Hola"`       |

### Características Especiales
| Símbolo    | Uso                     | Ejemplo                 |
|------------|-------------------------|-------------------------|
| `old(x)`   | Valor inicial           | `old(x) + 1`            |
| `〈 〉`     | Especificación de tipo  | `seq〈Z〉`, `seq〈Char〉`|
| `mod`      | Módulo                  | `n mod 2 = 0`           |

## Funciones Auxiliares
Estructuras básicas para renombrar operaciones (sin requiere/asegura).
```
aux nombre(parámetros) : resultado = procedimiento
```

## Predicados
Expresiones lógicas que evalúan condiciones.
```
pred esPar(n: Z) {
    n mod 2 = 0
}
```

