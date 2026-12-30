---
title: Standard Model
permalink: /standard-model/
nav: Standard Model
nav_order: 0
---

# The Standard Model

Conventions: 
- metric diag$(+{-}{-}{-})$
- $g_3, g_2, g_1$ are the $SU(3), SU(2), U(1)_Y$ couplings
- Symmetries: $M(\theta)\Phi = e^{i\theta_i X_i}\Phi$, $[X_i,X_j]=if_{ijk} X_k$.

## Fields

<details markdown="1">
<summary>Definitions</summary>

Gauge group $SU(3)\times SU(2)\times U(1)_Y$. 
Representations written $(\mathbf{n}_3,\mathbf{n}_2)_Y$.

</details>

| field | name | rep |
|---|---|---|
| $G^{(a)}_\mu$ ($a=1..8$) | gluon | $(\mathbf 8,\mathbf 1)_0$ |
| $W^{(i)}_\mu$ ($i=1..3$) | weak boson | $(\mathbf 1,\mathbf 3)_0$ |
| $B_\mu$ | hypercharge boson | $(\mathbf 1,\mathbf 1)_0$ |
| $L_m=(\nu_L,e_L)_m$ | lepton doublet | $(\mathbf 1,\mathbf 2)_{-1/2}$ |
| $e_{Rm}$ | charged lepton | $(\mathbf 1,\mathbf 1)_{-1}$ |
| $Q_m=(u_L,d_L)_m$ | quark doublet | $(\mathbf 3,\mathbf 2)_{1/6}$ |
| $u_{Rm}$ | up quark | $(\mathbf 3,\mathbf 1)_{2/3}$ |
| $d_{Rm}$ | down quark | $(\mathbf 3,\mathbf 1)_{-1/3}$ |
| $\phi=(\phi^+,\phi^0)$ | Higgs | $(\mathbf 1,\mathbf 2)_{1/2}$ |

## Symmetries
Baker-Campbell-Hausdorff
$$
e^X e^Y = e^{X+Y+\tfrac12[X,Y]} + ...
$$

$$
f_{ijl}f_{klm} + f_{jkl}f_{ilm} + f_{kil}f_{jlm} = 0
$$

### SU(2) (Pauli Matrices)
$$
\vec{\sigma} = ([0,1;1,0],[0,-i;i,0],[1,0;0,-1]),
$$

$$
\sigma_i^\dagger = \sigma_i,\quad
[\sigma_i,\sigma_j] = 2i\epsilon_{ijk} \sigma_k.
$$

$$
X_{i,\text{SU(2)}} = \frac{\sigma_i}{2}
$$

### SU(3) (Gell-Mann matrices)

$$
X_{i,\text{SU(3)}} = \frac{\lambda_i}{2}
$$


## Lagrangian



$$\mathcal L_{SM}=\mathcal L_{\rm gauge}+\mathcal L_{\rm spinor}+\mathcal L_{\rm Higgs}+\mathcal L_{\rm Yukawa}+\mathcal L_\Theta$$

$$\begin{aligned}
G^{(a)}_{\mu\nu}
&=\partial_\mu G^{(a)}_\nu-\partial_\nu G^{(a)}_\mu-g_3 f^{abc}G^{(b)}_\mu G^{(c)}_\nu\\
W^{(i)}_{\mu\nu}
&=\partial_\mu W^{(i)}_\nu-\partial_\nu W^{(i)}_\mu-g_2\epsilon^{ijk}W^{(j)}_\mu W^{(k)}_\nu\\
B_{\mu\nu}&=\partial_\mu B_\nu-\partial_\nu B_\mu
\end{aligned}$$


$$D_\mu=\partial_\mu+ig_3 G^a_\mu\tfrac{\lambda^a}{2}+ig_2 W^i_\mu\tfrac{\sigma^i}{2}+ig_1 Y B_\mu,\quad
\cancel{D} = \gamma^\mu D_\mu
$$



$$\begin{aligned}
\mathcal L_{\rm gauge}&=-\tfrac14 G^a_{\mu\nu}G^{a\mu\nu}-\tfrac14 W^i_{\mu\nu}W^{i\mu\nu}-\tfrac14 B_{\mu\nu}B^{\mu\nu}\\[4pt]
\mathcal L_{\rm Higgs}&=D_\mu\Phi^\dagger D^\mu\Phi-\lambda\left(\Phi^\dagger\Phi-\tfrac{\mu^2}{2\lambda}\right)^2,
\quad \Phi = \tfrac{1}{\sqrt 2}
\begin{pmatrix}\sqrt2 \phi^+ \\ \phi^0 + ia^0 \end{pmatrix}\\
\mathcal L_{\rm spinor}&=
i\bar L_m\cancel{D} L_m+
i\bar e_{R,m}\cancel{D} e_{R,m}+
i\bar Q_m\cancel{D} Q_m +
i\bar u_{R,m}\cancel{D} u_{R,m}+
i\bar d_{R,m}\cancel{D} d_{R,m}\\
\mathcal L_{\rm Yukawa}&=
-Y^\ell_{mn}\bar L_m e_{Rn}\Phi
-Y^d_{mn}\bar{Q}_m d_{Rn}\Phi
-Y^u_{mn}\bar{Q}_m u_{Rn}\tilde\Phi+\text{h.c.}\\
&\tilde{\Phi} = i\sigma_2 \Phi^*
\end{aligned}$$


## Electroweak symmetry breaking


$$
\Phi_a \to \exp \left(i\vec{\beta}\cdot \tfrac{\vec{\sigma}}{2}\right)_a{}^b \Phi_b,\quad
\Phi_a \to \exp \left(i\tfrac{\rho}{2}\right)\Phi_a
$$

$$
\Phi_0 = \frac{1}{\sqrt 2} \begin{pmatrix}0 \\ v \end{pmatrix},\quad
v = \frac{\mu}{\sqrt{\lambda}}
$$

$$
\begin{aligned}
\delta \Phi_0 = 0 
&\Rightarrow
\begin{pmatrix}
\rho + \beta^3 & \beta^1 - i\beta^2 \\
\beta^1 + i \beta^2 & \rho - \beta^3
\end{pmatrix}
\begin{pmatrix}
0 \\ v
\end{pmatrix} = 0\\
&\Rightarrow
\beta^1=\beta^2=0, \beta^3 = \rho
\end{aligned}
$$

$$
e^{i(T^3 + Y)\rho} \subset U(1)_{EM} \text{ is residual symmetry}
$$

coset space = $G/H$ = $\mathcal{M}$ = $\frac{SU(2)\times  U(1)}{U(1)_{EM}}$

### Unitary gauge

Broken generators: 
$\vec{k} = \left(\tfrac12 \sigma^1,
\tfrac12 \sigma^2,
\tfrac12 \sigma^3 - Y\right).$


$$
\begin{aligned}
\text{broken generator coords}
& = \text{unitary gauge compensations}\\
& = \text{would-be Goldstones}
\end{aligned}
$$

$$
\Phi_{\rm uni} \equiv \frac{1}{\sqrt 2} \begin{pmatrix}0 \\ v + H(x) \end{pmatrix}
$$

$$
\Phi(x) = \exp (i \xi^i(x) k^i) \Phi_{\rm uni}
$$

### Higgs, W, Z mass

$$
\begin{aligned}
D_\mu\Phi_{\rm uni} &= \frac{1}{\sqrt 2}\begin{pmatrix}0 \\ \partial_\mu H\end{pmatrix}\\
&+\frac{i}{2}
\begin{pmatrix}
g_1B_\mu+g_2W^3_\mu & g_2W^1_\mu-ig_2W^2_\mu\\
g_2W^1_\mu+ig_2W^2_\mu & g_1B_\mu-g_2W^3_\mu
\end{pmatrix}
\Phi_{\rm uni}
\end{aligned}
$$

$$
\begin{aligned}
|D_\mu\Phi_{\rm uni}|^2-V(\Phi_{\rm uni})
&= \tfrac12\partial_\mu H\partial^\mu H\\
&+\tfrac18(v+H)^2 g_2^2 |W^1_\mu+i W^2_\mu|^2\\
&+\tfrac18(v+H)^2\left(g_1B_\mu-g_2W^3_\mu\right)^2\\
&-\lambda v^2 H^2 + O(H^3)
\end{aligned}
$$

$$
\begin{aligned}
\tan\theta_W &\equiv g_1/g_2\\
W^\pm_\mu &= (W^1_\mu \mp i W^2_\mu)/\sqrt 2\\
A_\mu &= B_\mu\cos\theta_W + W^3_\mu\sin\theta_W\\
Z_\mu &= -B_\mu\sin\theta_W + W^3_\mu\cos\theta_W
\end{aligned}
$$

$$
\begin{aligned}
  m_H^2 &= 2\lambda v ^2 = 2 \mu^2 \\
  m_\pm^2 &= m_1^2 = m_2^2 = g_2^2 v^2 /4 \\
  m_Z^2 &= (g_1^2 + g_2^2) v^2 /4 \\
\end{aligned}
$$


## Fermion currents


## Measured values

### Quarks (mass)

|  | $$Q$$ | $$T_3$$ (L) | value |
|---|---|---|---|
| $$u$$ | $$+2/3$$ | $$+1/2$$ | 2.16 ± 0.07 $$\mathrm{MeV}$$ |
| $$d$$ | $$-1/3$$ | $$-1/2$$ | 4.70 ± 0.07 $$\mathrm{MeV}$$ |
| $$s$$ | $$-1/3$$ | $$-1/2$$ | 93.5 ± 0.8 $$\mathrm{MeV}$$ |
| $$c$$ | $$+2/3$$ | $$+1/2$$ | 1.2730 ± 0.0046 $$\mathrm{GeV}$$ |
| $$b$$ | $$-1/3$$ | $$-1/2$$ | 4.183 ± 0.007 $$\mathrm{GeV}$$ |
| $$t$$ | $$+2/3$$ | $$+1/2$$ | 172.56 ± 0.31 $$\mathrm{GeV}$$ |

Source: [PDG 2025](https://pdg.lbl.gov). $$\overline{\mathrm{MS}}$$ masses: $$m_{u,d,s}$$ at 2 GeV, $$m_c(m_c)$$, $$m_b(m_b)$$; $$m_t$$ from direct measurement.

### Leptons (mass)

|  | $$Q$$ | $$T_3$$ (L) | value |
|---|---|---|---|
| $$e$$ | $$-1$$ | $$-1/2$$ | 0.51099895 $$\mathrm{MeV}$$ |
| $$\mu$$ | $$-1$$ | $$-1/2$$ | 105.6583755 ± 0.0000023 $$\mathrm{MeV}$$ |
| $$\tau$$ | $$-1$$ | $$-1/2$$ | 1776.93 ± 0.09 $$\mathrm{MeV}$$ |
| $$m_\beta$$ | $$0$$ | $$+1/2$$ | < 0.8 $$\mathrm{eV}$$ |

Source: [PDG 2025](https://pdg.lbl.gov); $$m_\beta$$ from [PDG 2024](https://pdg.lbl.gov), 90% CL upper limit on the effective mass $$\sqrt{\sum_i |U_{ei}|^2 m_i^2}$$ (flavour states have no definite mass).

### Bosons (mass)

|  | spin | value |
|---|---|---|
| $$\gamma$$ | 1 | 0 |
| $$g$$ | 1 | 0 |
| $$W^\pm$$ | 1 | 80.3692 ± 0.0133 $$\mathrm{GeV}$$ |
| $$Z$$ | 1 | 91.1880 ± 0.0020 $$\mathrm{GeV}$$ |
| $$H$$ | 0 | 125.20 ± 0.11 $$\mathrm{GeV}$$ |

Source: [PDG 2025](https://pdg.lbl.gov).

### Constants

|  | value |
|---|---|
| $$\alpha^{-1}(0)$$ | 137.035999177 ± 0.000000021 |
| $$\alpha_s(M_Z)$$ | 0.1180 ± 0.0009 |
| $$\sin^2\theta_W$$ | 0.23129 ± 0.00004 |
| $$G_F$$ | 1.1663788 ± 0.0000006 $$\mathrm{\times10^{-5}\ GeV^{-2}}$$ |
| $$v$$ | 246.22 $$\mathrm{GeV}$$ |

Sources: $$\alpha^{-1}$$ from [CODATA 2022](https://physics.nist.gov/cuu/Constants/); the rest from [PDG 2024](https://pdg.lbl.gov). $$\sin^2\theta_W$$ is $$\overline{\mathrm{MS}}$$ at $$M_Z$$; $$v$$ is derived from $$G_F$$.
