No tengo mucho para decir de complejidad porque me pegaron tantos golpes en algo 3 que medio que se todo de corazon.

- $T(n)$ complejidad temporal para una entrada de tamano n.
- $S(n)$ complejidad espacial para una entrada de tamano n.
Nos interesa evaluar la complejidad asintotica del peor caso, mejor caso y caso promedio.

---
### Notacion O
**Def** $f \in O(g) \implies \text{f no crece mas rapido que g}$
Propiedades:
1. $f \in O(f) \ \forall f$
2. $f \in O(g) \implies O(f) \subset O(g)$
3. $O(f) = O(g) \Leftrightarrow f \in O(g) \land g \in O(f)$
4. Si $f \in O(g) \land g \in O(h) \implies f \in O(h)$
5. Si $f \in O(g) \land f \in O(h) \implies f \in O(min(g, h))$
6. Si $f_1 \in O(g) \land f_2 \in O(h) \implies f_1 + f_2 \in O(max(g, h))$
7. Si $f_1 \in O(g) \land f_2 \in O(h) \implies f_1 \cdot f_2 \in O(g \cdot h))$
8. Si $\exists \lim_{n \to \infty} \frac{f(n)}{g(n)} = k$:
    - Si $k \neq 0 \land k < \infty \implies O(f)=O(g)$
    - Si $k = 0 \implies f \in O(g) \land g \notin O(f)$

**Funciones de complejidad comunes**
1. $O(1)$ complejidad constante
2. $O(lg \ n)$ complejidad logaritmica (base indistinta)
3. $O(n)$ complejidad lineal
4. $O(n^2)$ complejidad cuadratica
5. $O(n^3)$ complejidad cubica
6. $O(n^k)$ complejidad polinomica
7. $O(2^n)$ complejidad exponencial

---
### Notacion O
**Def** $f \in \Omega(g) \implies \text{f crece igual o mas rapido que g}$
Propiedades:
1. $f \in \Omega(f) \ \forall f$
2. $f \in\Omega(g) \implies \Omega(f) \subset \Omega(g)$
3. $\Omega(f) = \Omega(g) \Leftrightarrow f \in \Omega(g) \land g \in \Omega(f)$
4. Si $f \in \Omega(g) \land g \in \Omega(h) \implies f \in \Omega(h)$
5. Si $f \in \Omega(g) \land f \in \Omega(h) \implies f \in \Omega(max(g, h))$
6. Si $f_1 \in \Omega(g) \land f_2 \in \Omega(h) \implies f_1 + f_2 \in \Omega(max(g, h))$
7. Si $f_1 \in \Omega(g) \land f_2 \in \Omega(h) \implies f_1 \cdot f_2 \in \Omega(g \cdot h))$
8. Si $\exists \lim_{n \to \infty} \frac{f(n)}{g(n)} = k$:
    - Si $k \neq 0 \land k < \infty \implies \Omega(f)=\Omega(g)$
    - Si $k = 0 \implies g \in \Omega(f) \land f \notin \Omega(g)$
