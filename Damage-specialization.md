## 1. Basic expected damage

You have a damage rating $a_i$ in each of $n$ possible damage types. The target is weak to a damage type chosen uniformly at random; you deal $m$ times as much damage if you pick the corresponding damage type. The marginal expected damage contribution of $a_i$ is then

$$
\begin{cases}
0 & \text{if } a_i < A / m \\
\frac{m}{n} & \text{if } A / m < a_i < A \\
\frac{m}{n} + \frac{n - B}{n} & \text{if } A = a_i
\end{cases}
$$

where $A = \max_i a_i$, i.e. the damage of your strongest type, and $B$ is the number of damage types for which you deal more than $A / m$ damage.

Suppose you have a cost structure where the total cost is $C = \sum_i a_i^p$ for some parameter $p$.

* A full specialist has expected damage $C^{1/p} \left(1 + \frac{m - 1}{n} \right)$.
* A full generalist has expected damage $m \left( \frac{C}{n} \right)^{1/p}$.

Equating the two, we have

$$
1 + \frac{m - 1}{n} = \frac{m}{n^{1/p}}
$$

Some integer-ish solutions:

| $p$ | $m$ ultiplier | $n$ umber of damage types|
|-----|-----|-----|
| 2 | 3 | 4 |
| 2 | 4 | 9 |
| 2 | 5 | 16 |
| 3 | 2 | 4.2 |
| 3 | 3 | 20.4 |
| 4 | 2 | 11.4 |
