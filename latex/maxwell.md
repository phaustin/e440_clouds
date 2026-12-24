# Maxwell's relations and phase equilibrium

## Maxwell's relations – why does $g_l = g_v$ for phase change

Here's my review of the relationship between the internal energy U, the enthalpy H, the Gibbs free energy G and the entropy $\Phi$. This is also covered in Lohmann Chapter 2, using $S$ instead of $\Phi$ for the entropy and (very briefly) by Thompkins on p. 26. The end goal is to show that for liquid water and water vapor to be in equilibrium, their Gibbs free energies must be the same.

## Maxwell's relations – first law

Start with the basic first law using $u$ and $\alpha$:

Physics – first law, reversible:

$$
Tds = du  + p d \alpha
$$ (eq:maxwell-firsta)

Math – total differential of two variables:

$$
d\phi = \left ( \frac{\partial \phi }{\partial u}   \right )_\alpha du +
\left (  \frac{ \partial \phi}{ \partial \alpha}  \right )_u d\alpha
$$ (eq:maxwell-matha)

line up the terms: for {eq}`eq:maxwell-firsta` and {eq}`eq:maxwell-matha`

$$
\left ( \frac{\partial \phi }{\partial u}   \right )_\alpha = \frac{ 1}{T}
$$ (eq:maxwell-temp)

$$
\left (  \frac{ \partial \phi}{ \partial \alpha}  \right )_u = \frac{p }{T}
$$ (eq:maxwell-press-1)

## Thermal contact means equal temperatures

Now use them: consider two containers in thermal contact which allows them to exchange internal energy $u$ but not volume $\alpha$:

For the total system a + b, $u_{T} = u_a + u_b$ is a constant and

$$
d\phi_{T} = \left ( \frac{\partial \phi_T }{\partial u_A}   \right ) du_a
+ \left ( \frac{\partial \phi_T }{\partial u_b} \right ) du_b
$$

We know that energy is conserved, so $du_a = -du_b$. We also know that at equilibrium the total entropy is maximum, so $d\phi_T = 0$ and:

$$
\left ( \frac{\partial \phi_T }{\partial u_A} \right )
= \left ( \frac{\partial \phi_T }{\partial u_b} \right )
$$

or using {eq}`eq:maxwell-temp`:

$$
\frac{ 1}{T_a}  = \frac{ 1}{T_b}
$$ (eq:maxwell-thetemp)

***So two systems in thermal contact have the same temperature***

## Mechanical contact means equal pressures

Now flip this: consider two containers in mechanical contact at the same temperature so they can exchange volume $\alpha$:

For the total system a + b, $\alpha_{T} = \alpha_a + \alpha_b$ is a constant and

$$
d\phi_{T} = \left ( \frac{\partial \phi_T }{\partial \alpha_A}   \right ) d\alpha_a
+ \left ( \frac{\partial \phi_T }{\partial \alpha_b} \right ) d\alpha_b
$$

We know that volume is conserved, so $d\alpha_a = -d\alpha_b$. We also know that at equilibrium the total entropy is maximum, so $d\phi_T = 0$ and:

$$
\left ( \frac{\partial \phi_T }{\partial \alpha_A} \right )
= \left ( \frac{\partial \phi_T }{\partial \alpha_b} \right )
$$

or using {eq}`eq:maxwell-press-1`:

$$
\frac{ p_a}{T}  = \frac{ p_b}{T}
$$ (eq:maxwell-press-2)

***So two systems in mechanical contact have the same pressure***

## Diffusive contact means equal (specific) Gibbs free energies/kg

- But what if your systems are simultaneously exchanging volume and energy? This isn't a problem, because $s$ is a state variable and path independent. So take system through two steps: one changing energy at constant volume, and one change volume at constant energy.

- What if we are exchanging molecules as well? Now we need to add the variation of number of water molecules to the differential. First, take a look at the first law if we are adding $dN$ molecules, each with energy $\mu$:

  $$
  dU = T d\Phi - PdV + \mu dN
  $$ (eq:maxwell-chem)

  $\mu$ is called the "chemical potential". Note the capital letters, from here on we need to track extensive variables because we are tracking movement of molecules.

## Diffusive equilibrium II

If there are several different types of molecule, each with a different $\mu_i$, then

$$
dU = T d\Phi - PdV + \sum \mu_i dN_i
$$ (eq:maxwell-chem2)

Rearranging {eq}`eq:maxwell-chem2`:

physics:

$$
d\Phi = \frac{1 }{T} dU + \frac{ P}{T} dV - \frac{ \mu}{T} dN
$$

Math:

$$
d\Phi = \left ( \frac{\partial \Phi }{\partial U} \right ) dU +
\left ( \frac{\partial \Phi }{\partial V} \right ) dV +
\left ( \frac{\partial \Phi }{\partial N} \right ) dN
$$

## Diffusive equilibrium III

As before, line up the terms and read off:

$$
\begin{gathered}
\left ( \frac{\partial \Phi }{\partial U}   \right )_{V,N} = \frac{ 1}{T} \\
\left (  \frac{ \partial \Phi}{ \partial V}  \right )_{U,N} = \frac{p }{T} \\
\left (  \frac{ \partial \Phi}{ \partial N}  \right )_{U,V} = -\frac{\mu }{T}
\end{gathered}
$$ (eq:maxwell-diff3)

Using the same approach as with thermal and mechanical contact, we can show that vapor and liquid separated by an interface at constant U and V will maximize entropy when $\mu_v = \mu_l$.

## Change to Gibbs free energy for constant T and P

physics:

$$
G = H - T\Phi\  \text{(definition)}
$$ (eq:maxwell-one)

math:

$$
dG = dH - T d\Phi - \Phi dT \text{ (differential of G)}
$$ (eq:maxwell-two)

physics:

$$
T d\Phi = dH - V dP - \mu dN \text{ (first law (reversible))}
$$ (eq:maxwell-three)

math:

$$
dG = V dP - \Phi dT + \mu dN
$$

(substituting {eq}`eq:maxwell-three` into {eq}`eq:maxwell-two`)

Math:

$$
dG = \left ( \frac{\partial G }{\partial P} \right ) dP +
\left ( \frac{\partial G }{\partial T} \right ) dT +
\left ( \frac{\partial G }{\partial N} \right ) dN
$$

As before, line up the terms and read off:

$$
\begin{gathered}
\left ( \frac{\partial G }{\partial P}   \right )_{T,N} = V \\
\left (  \frac{ \partial G}{ \partial T}  \right )_{P,N} = -\Phi \\
\left (  \frac{ \partial G}{ \partial N}  \right )_{T,P} = \mu
\end{gathered}
$$ (eq:maxwell-gibbsn)

## Diffusive equilibrium and Gibbs free energy

- Note that {eq}`eq:maxwell-gibbsn` says that the chemical potential $\mu$ for a single species is the Gibbs free energy per molecule.

- Finally, look at two compartments separated by a membrane that allows thermal, mechanical and diffusive contact. From the results above, we know that to maximize the entropy the systems will adjust to the same temperate and pressure. At constant temperature and pressure, we have as before:

  $$
  \begin{gathered}
  d\Phi_T = \text{0 at maximum so: } \\
  0 =  \left ( \frac{\partial \Phi_A }{\partial N_A} \right ) dN_A +
  \left ( \frac{\partial \Phi_B }{\partial N_B} \right ) dN_B
  \end{gathered}
  $$

  or using {eq}`eq:maxwell-diff3`: and $dN_A = -dN_B$

  $$
  -\frac{\mu_A }{T}  = - \frac{\mu_B }{T}
  $$ (eq:maxwell-mufinal)

## Diffusive equilibrium and Gibbs free energy II

Now put this all together:

- From {eq}`eq:maxwell-press-2`, {eq}`eq:maxwell-thetemp`, and {eq}`eq:maxwell-mufinal` we know that across the liquid/gas interface T, p, and $\mu$ are all equal in vapor and liquid

- Since $\mu$ is the Gibbs free energy per molecule, if

  $$
  \mu_v = \mu_l
  $$

  then multiply by the $N_A M_w$, where $N_A$ is Avogadro's number

  and $M_w$ is the molecular weight of water to get

  $$
  g_l = g_v
  $$

- ***So two systems in diffusive, mechanical and thermal contact have the same Gibbs free energy/kg***

## Summary

- Liquid and vapor are at the same temperature because otherwise the system could increase its entropy by moving energy from the hotter to colder component.

- Liquid and vapor are at the same pressure because otherwise the system could increase its entropy by expanding the component at higher pressure and shrinking the component at lower pressure

- Liquid and vapor are at the same g because otherwise the system could increase its entropy by moving mass from the higher g to the lower g component

- This last point means that $g_v = g_l$ in equilibrium. Since $g_v$ and $g_l$ are both only functions of temperature and pressure, the volume of the container doesn't enter into the problem, as long as there is enough water to maintain the equilibrium vapor pressure.
