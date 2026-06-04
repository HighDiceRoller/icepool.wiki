## 1. Basic expected damage

You have a damage rating $a_i$ in each of $n$ possible damage types. The target is weak to a damage type chosen uniformly at random; you deal $m$ times as much damage if you pick the corresponding damage type (you have to pick exactly one damage type).

Suppose you purchase $a$ damage for each damage types, covering a fraction $x$ of the possible damage types, with cost $ga^p$. Then the expected damage for a unit budget is

$$
\left(\frac{1}{x}\right)^{1/p} \left(mx + 1 - x \right)
$$

Graphing this out, we can get a reasonably flat curve for $p = 2, m = 3$ or vice versa, up to about $n = 5$ damage types. These do tend to put the optimal values at the extremes (1 damage type or all damage types).

## 2. Multiple units

If you have multiple units on both sides, and each opposing unit's weakness is chosen at random, then it makes sense to have each of your units specialize in a different damage type. In a crude model where you only consider one of your units and the chance at least one of the $q$ enemy units will be weak to at least one of your damage types, the expected damage becomes

$$
\left(\frac{1}{x}\right)^{1/p} \left(m \left(1 - \left(1 - x\right)^q \right) + \left(1 - x\right)^q \right)
$$

With no other changes, this tends to favor fewer damage types since it's more likely they will get to hit a weakness anyways.

For, say, $q = 4$, some flatness can be maintained by increasing $p$ to 4 or 5. Meanwhile, increasing $m$ can produce a system where generalists are preferred against a random single target while specialists are preferred against multiple random targets. [Desmos.](https://www.desmos.com/calculator/joejrbbelk)