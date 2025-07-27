Ningun algortimo de ordenamiento es menor a $\Omega(n \ log \ n)$ a menos que haya ciertas hipotesis extra sobre el input. Esto se deriva de hacer un analisis sobre arbol de decisiones (arbol binario en el que cada nodo representa el estado del programa luego de realizar una cierta cantidad de comparaciones de clave).

### Selection Sort $O(n^2)$
Selecciona repetidamente el elemento **más pequeño (o más grande)** de la parte no ordenada y lo intercambia con el primer elemento no ordenado. La complejidad viene de los dos bucles anidados.
https://www-geeksforgeeks-org.translate.goog/dsa/selection-sort-algorithm-2

### Merge Sort $O(n \ log \ n)$
Usa divide-and-conquer y podemos usar el teorema maestro para demostrar su complejidad.  
1. **Divide:** Divide the list or array recursively into two halves until it can no more be divided.
2. **Conquer:** Each subarray is sorted individually using the merge sort algorithm.
3. **Merge:** The sorted subarrays are merged back together in sorted order. The process continues until all elements from both subarrays have been merged.

https://www.geeksforgeeks.org/dsa/merge-sort/

### Heap Sort $O(n \ log \ n)$
Primero convierte el array en un heap con el algoritmo de Floyd (log n) y luego extrae el min(o max) n veces.
- Rearrange array elements so that they form a Max Heap.
- Repeat the following steps until the heap contains only one element:
    - Swap the root element of the heap (which is the largest element in current heap) with the last element of the heap.
    - Remove the last element of the heap (which is now in the correct position). We mainly reduce heap size and do not remove element from the actual array.
    - Heapify the remaining elements of the heap.
https://www.geeksforgeeks.org/dsa/heap-sort/

### Quick Sort - mejor caso: $O(n \ log \ n)$, sino  $O(n^2)$
Tambien usa divide-and-conquer. Particiona el array en base a un pivote y va resolviendo mitades.
- **Choose a Pivot:** Select an element from the array as the pivot. The choice of pivot can vary (e.g., first element, last element, random element, or median).
- **Partition the Array:** Rearrange the array around the pivot. After partitioning, all elements smaller than the pivot will be on its left, and all elements greater than the pivot will be on its right. The pivot is then in its correct position, and we obtain the index of the pivot.
- **Recursively Call:** Recursively apply the same process to the two partitioned sub-arrays (left and right of the pivot).
- **Base Case:** The recursion stops when there is only one element left in the sub-array, as a single element is already sorted

https://www.geeksforgeeks.org/dsa/quick-sort-algorithm/

### Insertion Sort - mejor caso $O(n)$, sino $O(n^2)$
Iterativamente va insertando el elemento actual a su posicion correcta en la seccion ya ordenada del array.
- We start with the second element of the array as the first element is assumed to be sorted.
- Compare the second element with the first element if the second element is smaller then swap them.
- Move to the third element, compare it with the first two elements, and put it in its correct position
- Repeat until the entire array is sorted.
https://www.geeksforgeeks.org/dsa/insertion-sort-algorithm/


---
### Memoria secundaria
#todo
Metodos de ordenamiento para memoria secundaria:
 Fusión Múltiple Equilibrada
 Selección por sustitución
 Fusión Polifásica