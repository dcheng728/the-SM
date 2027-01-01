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
| $\Phi$ | Higgs | $(\mathbf 1,\mathbf 2)_{1/2}$ |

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
-Y^u_{mn}\bar{Q}_m u_{Rn}\tilde\Phi
-Y^d_{mn}\bar{Q}_m d_{Rn}\Phi+\text{h.c.}\\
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
e^{i(T^3 + Y)\rho} \in U(1)_{EM} \text{ is residual symmetry}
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

### Boson masses and Weinberg angle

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

<figure style="width: 330px; max-width: 100%">
<img src="{{ '/source/images/weinberg-angle.svg' | relative_url }}" alt="Left: the photon and Z axes are the B and W3 axes rotated by the Weinberg angle. Right: right triangle with legs g2 and g1, the Weinberg angle next to g2, and e as the height onto the hypotenuse">
</figure>

$$
\begin{aligned}
  m_H^2 &= 2\lambda v ^2 = 2 \mu^2 \\
  m_W^2 &= g_2^2 v^2 /4 \\
  m_Z^2 &= (g_1^2 + g_2^2) v^2 /4 \\
  e &= g_2\sin\theta_W = g_1\cos\theta_W\\
\end{aligned}
$$


|  | Current value [[1]](#ref-1)[[2]](#ref-2) |
|---|---|
| $$m_H$$ | 125.13 ± 0.11 $$\mathrm{GeV}$$ |
| $$m_W$$ | 80.3625 ± 0.0077 $$\mathrm{GeV}$$ |
| $$m_Z$$ | 91.1879 ± 0.0020 $$\mathrm{GeV}$$ |
| $$\theta_W\vert_{m_Z}$$ | 28.741° ± 0.004° |
| $$e\vert_{m_W}$$ | ≈ 0.313 |



### Fermion mass and Yukawa

$$
\begin{aligned}
\mathcal L_{\rm Yukawa}(\Phi_{\rm uni})
= -\tfrac{v+H}{\sqrt 2}
\Big(
&Y^\ell_{mn}\bar e_{L,m}e_{R,n}\\
+ &Y^u_{mn}\bar u_{L,m}u_{R,n}+Y^d_{mn}\bar d_{L,m}d_{R,n}
\Big)
+\text{h.c.}
\end{aligned}
$$

**Singular-value-decomposition:** 
any complex matrix $$Y$$ can be written as
$$
Y = U\Sigma W^\dagger,
$$
where $$U$$ and $$W$$ are unitary, and $$\Sigma$$ is diagonal with real, non-negative entries.




$$
\begin{aligned}
Y^\ell &= \tfrac{\sqrt 2}{v}U^\ell{\rm diag}(m_e,m_\mu,m_\tau)W^{\ell\dagger}\\
Y^u &= \tfrac{\sqrt 2}{v}U^u{\rm diag}(m_u,m_c,m_t)W^{u\dagger}\\
Y^d &= \tfrac{\sqrt 2}{v}U^d{\rm diag}(m_d,m_s,m_b)W^{d\dagger}
\end{aligned}
$$

Mass basis:

$$
\begin{aligned}
L &\to U^\ell L, & e_R &\to W^\ell e_R\\
Q &\to \begin{pmatrix}U^u u_L\\ U^d d_L\end{pmatrix}, &
\begin{matrix}u_R\\ d_R\end{matrix} &\begin{matrix}{}\to W^u u_R\\ {}\to W^d d_R\end{matrix}
\end{aligned}
$$

$$
\begin{aligned}
\mathcal L_{\rm Yukawa}(\Phi_{\rm uni})
= -\left(1+\tfrac{H}{v}\right)
\Big(
&m^\ell_n(\bar e_{L,n}e_{R,n}+\bar e_{R,n}e_{L,n})\\
+ &m^u_n(\bar u_{L,n}u_{R,n}+\bar u_{R,n}u_{L,n})\\
+ &m^d_n(\bar d_{L,n}d_{R,n}+\bar d_{R,n}d_{L,n})
\Big)
\end{aligned}
$$

| Current value [[3]](#ref-3)[[4]](#ref-4) | $$n=1$$, $$(e,u,d)$$ | $$n=2$$, $$(\mu,c,s)$$ | $$n=3$$, $$(\tau,t,b)$$ |
|---|---|---|---|
| $$m^\ell_n$$ | 0.511 $$\mathrm{MeV}$$<br>(± $$1.6\times10^{-10}$$) | 106 $$\mathrm{MeV}$$<br>(± $$2.3\times10^{-6}$$) | 1.78 $$\mathrm{GeV}$$<br>(± $$9\times10^{-5}$$) |
| $$m^u_n$$ | 2.16 $$\mathrm{MeV}$$<br>(± 0.04) | 1.27 $$\mathrm{GeV}$$<br>(± 0.0027) | 173 $$\mathrm{GeV}$$<br>(± 0.27) |
| $$m^d_n$$ | 4.70 $$\mathrm{MeV}$$<br>(± 0.04) | 92.9 $$\mathrm{MeV}$$<br>(± 0.4) | 4.19 $$\mathrm{GeV}$$<br>(± 0.004) |

Scales: $$m_{u,d,s}\vert_{2\mathrm{GeV}}$$, $$m_c\vert_{m_c}$$, $$m_b\vert_{m_b}$$.

## Fermion currents

### Charged current and CKM

$$
\begin{aligned}
\mathcal L_{\rm spinor} &\supset -\frac{g_2}{\sqrt 2}W^+_\mu J^{+\mu}+\text{h.c.}\\
\text{h.c.} &= -\frac{g_2}{\sqrt 2}W^-_\mu J^{-\mu}, \quad J^{-\mu}\equiv(J^{+\mu})^\dagger
\end{aligned}
$$

$$
\begin{aligned}
J^{+\mu} = {} &\bar\nu_{L,n}\gamma^\mu e_{L,n}+\bar u_{L,n}\gamma^\mu d_{L,n}\\
\xrightarrow{\text{mass basis}} {} &\bar\nu_{L,n}\gamma^\mu e_{L,n}+\bar u_{L,m}\gamma^\mu (V_{\rm CKM})_{mn}d_{L,n}
\end{aligned}
$$

$$
\begin{aligned}
V_{\rm CKM} &\equiv U^{u\dagger}U^d\\
&= \begin{pmatrix}V_{ud} & V_{us} & V_{ub}\\ V_{cd} & V_{cs} & V_{cb}\\ V_{td} & V_{ts} & V_{tb}\end{pmatrix}\\
&= 
\begin{pmatrix}1 & 0 & 0\\ 0 & c_{23} & s_{23}\\ 0 & -s_{23} & c_{23}\end{pmatrix}
\begin{pmatrix}c_{13} & 0 & s_{13}e^{-i\delta}\\ 0 & 1 & 0\\ -s_{13}e^{i\delta} & 0 & c_{13}\end{pmatrix}
\begin{pmatrix}c_{12} & s_{12} & 0\\ -s_{12} & c_{12} & 0\\ 0 & 0 & 1\end{pmatrix}
\end{aligned}
$$

- $$3\times3$$ unitary matrix has dim 9.
- Individual phase redefinition of 6 LH quarks is dim 6, but overall phase shift leaves $V_{\rm CKM}$ invariant, so $V_{\rm CKM}$ has dim 9-5=4.
- This can be parameterized with 3 mixing angles $$\theta_{mn}$$ ($$c_{mn}\equiv\cos\theta_{mn}$$, $$s_{mn}\equiv\sin\theta_{mn}$$) and the CP-violating KM phase $$\delta$$.

|  | Current value [[5]](#ref-5) |
|---|---|
| $$\theta_{12}$$ | 13.01° ± 0.04° |
| $$\theta_{23}$$ | $$2.40^{+0.05}_{-0.04}$$° |
| $$\theta_{13}$$ | 0.216° ± 0.005° |
| $$\delta$$ | 66.1° ± 1.4° |

<figure style="width: 330px; max-width: 100%">
<img src="{{ '/source/images/quark-mixing.svg' | relative_url }}" alt="W transitions between up-type quarks u, c, t and down-type quarks d, s, b. Within a generation the CKM element is about 1, between generations 1 and 2 about 0.2, between 2 and 3 about 0.04, between 1 and 3 below 0.01">
</figure>

### Neutral currents

$$
\begin{aligned}
\mathcal L_{\rm spinor} &\supset -eA_\mu J^\mu_{\rm EM}-\frac{g_2}{\cos\theta_W}Z_\mu J^\mu_Z\\
J^\mu_Z &\equiv J^\mu_3-\sin^2\theta_W J^\mu_{\rm EM}\\
J^\mu_3 &= \bar L_n\gamma^\mu\frac{\sigma^3}{2}L_n+\bar Q_n\gamma^\mu\frac{\sigma^3}{2}Q_n\\
J^\mu_{\rm EM} &= -(\bar e_{L,n}\gamma^\mu e_{L,n}+\bar e_{R,n}\gamma^\mu e_{R,n})\\
&+\frac23(\bar u_{L,n}\gamma^\mu u_{L,n}+\bar u_{R,n}\gamma^\mu u_{R,n})\\
&-\frac13(\bar d_{L,n}\gamma^\mu d_{L,n}+\bar d_{R,n}\gamma^\mu d_{R,n})
\end{aligned}
$$

Mass basis: unchanged, since $$U^\dagger U=W^\dagger W=1$$. No flavor change at tree level.

### Fermi theory [[6]](#ref-6) {#fermi-theory}

$$
\begin{aligned}
\mathcal L &\supset m_W^2W^+_\mu W^{-\mu}-\frac{g_2}{\sqrt 2}\left(W^+_\mu J^{+\mu}+W^-_\mu J^{-\mu}\right)\\
&+\frac12m_Z^2Z_\mu Z^\mu-\frac{g_2}{\cos\theta_W}Z_\mu J^\mu_Z
\end{aligned}
$$

$$
\begin{aligned}
E\ll m_W,m_Z &\Rightarrow W,Z\text{ kinetic terms negligible}\\
&\Rightarrow \frac{\partial\mathcal L}{\partial W^{\pm\mu}} = m_W^2W^\mp_\mu-\frac{g_2}{\sqrt 2}J^\pm_\mu = 0\\
&\Rightarrow W^\mp_\mu = \frac{g_2}{\sqrt 2 m_W^2}J^\pm_\mu, \quad Z_\mu = \frac{g_2}{\cos\theta_W m_Z^2}J_{Z\mu}
\end{aligned}
$$

$$
\begin{aligned}
\mathcal L_{\rm eff} &= -\frac{g_2^2}{2m_W^2}J^+_\mu J^{-\mu}-\frac{g_2^2}{2\cos^2\theta_W m_Z^2}J_{Z\mu}J^\mu_Z\\
&= -\frac{4G_F}{\sqrt 2}\left(J^+_\mu J^{-\mu}+J_{Z\mu}J^\mu_Z\right)\\
\frac{G_F}{\sqrt 2} &\equiv \frac{g_2^2}{8m_W^2} = \frac{1}{2v^2}
\end{aligned}
$$

<figure style="width: 330px; max-width: 100%">
<img src="{{ '/source/images/fermi-theory.svg' | relative_url }}" alt="Left: a muon turns into a muon neutrino and an electron neutrino into an electron by exchanging a W, with coupling g2 at each vertex. Curved arrows show the currents J+ and J- along the two fermion lines. Right: at energies far below the W mass the two vertices merge into one four-fermion point with coupling G_F">
</figure>

- The 4-Fermi theory with $[G_F]=[\text{mass}]^{-2}$ is non-renormalizable, an EFT.
- Interpretation: if the W boson mass becomes heavy, it doesn't travel very far during exchanged, thus 4-pt diagram effectively 4-pt vertex

|  | Current value [[2]](#ref-2) |
|---|---|
| $$G_F$$ | $$(1.1663785\pm0.0000006)\times10^{-5}$$ $$\mathrm{GeV}^{-2}$$ |
| $$v$$ | 246.22 $$\mathrm{GeV}$$ |


<details markdown="1">
<summary>References</summary>

1. {:#ref-1} Takahashi, F. et al. (Particle Data Group) (2026). Review of particle physics. Int. J. Mod. Phys. A 41, 2630011. [Electroweak model and constraints on new physics](https://pdg.lbl.gov/2026/reviews/rpp2026-rev-standard-model.pdf).
2. {:#ref-2} Takahashi, F. et al. (Particle Data Group) (2026). Review of particle physics. Int. J. Mod. Phys. A 41, 2630011. [Physical constants](https://pdg.lbl.gov/2026/reviews/rpp2026-rev-phys-constants.pdf).
3. {:#ref-3} Takahashi, F. et al. (Particle Data Group) (2026). Review of particle physics. Int. J. Mod. Phys. A 41, 2630011. [Leptons](https://pdg.lbl.gov/2026/tables/rpp2026-sum-leptons.pdf).
4. {:#ref-4} Takahashi, F. et al. (Particle Data Group) (2026). Review of particle physics. Int. J. Mod. Phys. A 41, 2630011. [Quarks](https://pdg.lbl.gov/2026/tables/rpp2026-sum-quarks.pdf).
5. {:#ref-5} Takahashi, F. et al. (Particle Data Group) (2026). Review of particle physics. Int. J. Mod. Phys. A 41, 2630011. [CKM quark-mixing matrix](https://pdg.lbl.gov/2026/reviews/rpp2026-rev-ckm-matrix.pdf).
6. {:#ref-6} Schwartz, M. (2013). Quantum field theory and the Standard Model. CUP. Section 29.4.

</details>
