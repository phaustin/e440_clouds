# Pressure-volume Carnot cycle review

- **Review – Carnot cycle**: To examine the thermodynamic efficiency of the atmosphere it's useful to take as a reference the Carnot cycle. First review how to draw an isotherm and an adiabat on a $p, \alpha$ diagram:

  - *istotherm*: $p \alpha \propto T = constant$

  - *adiabat* (see problem set 1): $p \alpha^\gamma = constant$

  ```{figure} figures/carnot_pic.png
  :label: fig:carnot-carnot

  Carnot cycle:two adiabats, two isotherms
  ```

- As [](#fig:carnot-carnot) indicates, there are four steps:

  1.  isothermal expansion

      $du=0$, $w dt =q dt$, $(p_A,\ \alpha_A\ T_1) \rightarrow (p_B,\ \alpha_B,\ T_1)$

      work done by system:

      $$
      \Delta w = \int p d \alpha = \int \frac{T_1}{\alpha} R_d d\alpha = T_1 R_d \log \frac{\alpha_B}{\alpha_A} > 0
      $$ (eq:carnot-s1work)

      so the system is heated, expands and does work.

  2.  adiabatic expansion

      $q dt=0$, $(p_B,\ \alpha_B\ T_1) \rightarrow (p_C,\ \alpha_C,\ T_2)$

      $$
      \begin{aligned}
      q dt &= du + p d\alpha = cv dT + p d\alpha \\
      \int p d\alpha &= w dt = -du = -c_v (T_2 - T_1) > 0
      \end{aligned}
      $$ (eq:carnot-s2work)

      work is done by system

  3.  isothermal compression

      $du=0$, $w dt = q dt$, $(p_C,\ \alpha_C\ T_2) \rightarrow (p_D,\ \alpha_D,\ T_2)$

      work done by air:

      $$
      \Delta w = \int p d \alpha = \int \frac{T_2}{\alpha} R_d d\alpha = T_2 R_d \log \frac{\alpha_D}{\alpha_C} < 0
      $$ (eq:carnot-s3work)

      system is cooled and work is done on system

  4.  adiabatic compression

      $q dt =0$, $(p_D,\ \alpha_D\ T_2) \rightarrow (p_A,\ \alpha_A,\ T_1)$

      $$
      w dt = -du = -c_v (T_2 - T_1) < 0
      $$ (eq:carnot-s4work)

      work done on system.

  So heat is extracted from the reservoir at temperature $T_A$ (Congo) and returned to the reservoir at temperature $T_B$ (Nova Scotia).

- Over the cycle $\oint du$ = $u_f$ - $u_i$ =0, since $u$ is a state variable and the system returns to temperature $T_A$. But this is not true for the integrated work over the cycle.

  $$
  \oint w dt = T_1 R_d \log (\alpha_B/\alpha_A) + c_v (T_1 - T_2) - T_2 R_d \log (\alpha_C/\alpha_D) - c_v(T_1 - T_2)
  $$ (eq:carnot-work)

  Note that we also have the following relationships for the isotherms and adiabats:

  $$
  \begin{aligned}
  (isotherms):\ p_A \alpha_A &=p_B \alpha_B \\
  \ p_C \alpha_C &=p_D \alpha_D \\
  (adiabats):\ p_B \alpha_B^\gamma &=p_C \alpha_C^\gamma \\
  \ p_D \alpha_D^\gamma &=p_A \alpha_A^\gamma
  \end{aligned}
  $$ (eq:carnot-isoadia)

- Multiply these 4 equations together and divide by $p_A p_B p_C p_D$ to get:

  $$
  \alpha_A \alpha_B^\gamma \alpha_C \alpha_D^\gamma = \alpha_B \alpha_C^\gamma \alpha_D \alpha_A^\gamma
  $$ (eq:carnot-alpha)

  Next divide by $\alpha_A^\gamma \alpha_B^\gamma \alpha_C^\gamma \alpha_D^\gamma$ to get:

  $$
  \alpha_A^{(1-\gamma)} \alpha_C^{(1-\gamma)} =  \alpha_B^{(1-\gamma)} \alpha_D^{(1-\gamma)}
  $$ (eq:carnot-alpha2)

  Which reduces to

  $$
  \alpha_B/\alpha_A = \alpha_C / \alpha_D
  $$ (eq:carnot-alpha3)

- Now go back to the first law: define $\Delta q_{in}$ as heat flowing into the system at $T=T_1$ ($\Delta q_{in} > 0$) and $\Delta q_{out}$ as heat flowing out of the cylinder at $T-T_2$ ($\Delta q_{out} < 0$).

- Using $||$ to denote absolute value give:

  $$
  \left | \frac{\Delta q_{in}}{\Delta q_{out}} \right | =\left | \frac{T_1 R_d \log (\alpha_B/\alpha_A )}
  {T_2 R_d \log (\alpha_C/\alpha_D )} \right | = T_1/T_2
  $$ (eq:carnot-effic1)

- Integrating the first law around the cycle give:

  $$
  \Delta w = | \Delta q_{in} | - | \Delta q_{out} |
  $$ (eq:carnot-cycle)

- [](#fig:carnot-carnottrim) shows that the work around the cycle is just the area inside of the adiabats and isotherms on a $p\alpha$ diagram.

  ```{figure} figures/carnottrim.png
  :label: fig:carnot-carnottrim

  Work as the integrated area of the Carnot cycle
  ```

  But also from {eq}`eq:carnot-effic1` we have:

  $$
  \left |  \frac{\Delta q_{in}}{T_1} \right | = \left |  \frac{\Delta q_{out}}{T_2} \right |
  $$ (eq:carnot-cycle2-1)

- This allows us to calculate the efficiency, $\eta$=(work done)/(heat absorbed) as:

  $$
  \eta=   \frac{ |\Delta q_{in}|- |{\Delta q_{out}}|}{|\Delta q_{in}|}= 1 -\frac{T_2}{T_1}
  $$ (eq:carnot-eta)

So the greater the temperature difference between the Congo and Nova Scotia, the higher the efficiency of the heat engine. Taking $T_1$=300 K,$T_2$= 270 K gives and efficiency of about 10%.

[](#fig:carnot-carnot2) shows in cartoon form how the system works:

```{figure} figures/carnot2.png
:label: fig:carnot-carnot2

Cartoon of the Carnot cycle
```

(sec:carnot-atmosph-heat-engine)=
## The atmospheric heat engine

In the atmosphere, we don't typically have isothermal processes. Note that this equation for the heat engine:

$$
\Delta w = | \Delta q_{in} | - | \Delta q_{out} |
$$ (eq:carnot-cycle2-2)

doesn't depend on an isothermal assumption. This is where enthalpy is helpful, because from the first law can also be written as:

$$
\frac{dq}{dt} = \frac{dh}{dt} - \alpha \frac{dp}{dt}
$$ (eq:carnot-firsth)

At constant pressure then, we've got:

$$
\Delta q = \Delta h
$$ (eq:carnot-consp)

and this holds for a multiphase system (air, vapor, liquid, ice) just as well as it does for dry air.
