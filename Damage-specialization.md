## 1. Basic expected damage

You have a damage rating $a_i$ in each of $n$ possible damage types. The target is weak to a damage type chosen uniformly at random; you deal $m$ times as much damage if you pick the corresponding damage type. The marginal expected damage contribution of $a_i$ is then

$$
\begin{cases}
0 & \text{if } a_i < A / m \\
\frac{m}{n} & \text{if } A / m < a_i < A \\
\frac{m}{n} + \frac{n - B}{n} & \text{if } A = a_i
\end{cases}
$$

where $A$ is $\max_i a_i$, i.e. the damage of your strongest type, and $B$ is the number of damage types for which you deal more than $A / m$ damage.