# Mixing entropies

On p. 57, Thompkins shows that the moist static energy mixies linearly. Show that that is also roughly true for $\theta_e$ by doing the following:

1.  Recall that, if we neglect the increase in entropy due to irreversible mixing, that the entropies of two components will sum to give the entropy of the mixture:

    $$
    s_{mix} = f s_{env}  + (1-f) s_{cld}
    $$ (eq:taylor-mix-entrop)

    where $f$ and $(1-f)$ are the mass fractions of the environment and cloudy air and $s_{env}$ and $s_{cld}$ are the specific entropies of each component in J/kg/K.

    We also know that, if we neglect the effect of liquid and vapor on the heat capacities:

    $$
    s = c_p \log \theta_e
    $$ (eq:taylor-mix-s2)

    so we can rewrite {eq}`eq:taylor-mix-entrop` as

    $$
    \log \theta_{mix} \approx f \log \theta_{env} + (1 - f) \log \theta_{cld}
    $$ (eq:taylor-mix-s3)

    or equivalently, taking $\exp$ of each side:

    $$
    \theta_{emix} = \theta_{eenv}^f \theta_{ecld}^{1-f}
    $$ (eq:taylor-mix-s4)

    Use a Taylor series expansion to show that if $(\theta_{ecld} - \theta_{eenv})/\theta_{eenv} = \delta \ll 1$ then {eq}`eq:taylor-mix-s4` is approximately equivalent to:

    $$
    \theta_{emix} \approx f \theta_{eenv} + (1 -f) \theta_{ecld}
    $$ (eq:taylor-mix-s5)

Hint: you can rewrite $\theta_{ecld}/\theta_{env}$ as $(\theta_{eenv} + (\theta_{ecld} - \theta_{env}))/\theta_{env}$ and show by expanding in a Taylor series that:

$$
(1 + \delta)^f \approx 1 + f \delta
$$ (eq:taylor-mix-taylor)

and

$$
f + (1-f) = 1
$$ (eq:taylor-mix-taylor2)
