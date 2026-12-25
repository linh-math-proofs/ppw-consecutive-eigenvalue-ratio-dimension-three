# The Payne–Pólya–Weinberger Conjecture for Consecutive Dirichlet Eigenvalue Ratios in Dimension Three

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/ppw-consecutive-eigenvalue-ratio-dimension-three>
- **Source problem:** arXiv:2611.40467
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25553818>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

Payne, P\'olya and Weinberger conjectured that for every bounded open set $\Omega\subset\R^d$ and $m\ge1$, $\lambda_{m+1}(\Omega)/\lambda_m(\Omega)\le j_{d/2,1}^2/j_{d/2-1,1}^2$, the ratio $\lambda_2/\lambda_1$ of a ball. The cases $m\le4$ are known in all dimensions, Huang, Song, Zhou and Zou settled $d=2$, and Badalov (2026) previously announced $d=3$ for all $m$ via an interval certificate. We give an independent, purely analytic proof for $d=3$ and every $m\ge1$, and characterize equality: it holds if and only if $\Omega$ splits off a ball whose ground state lies in $H_0^1(\Omega)$, while the complement has $m-1$ eigenvalues up to the ball's first eigenvalue and none in the following gap. In particular, equality fails for connected $\Omega$ and $m\ge2$. Our proof replaces complex numbers by quaternions: a degree argument on $S^3$ yields a common centre for Ashbaugh--Benguria trial fields, and a spin--orbit sector lemma reduces everything to three radial inequalities proved by partial fractions.

## Introduction

Let $\Omega\subset\R^d$ be a nonempty bounded open set and let $0<\lambda_1(\Omega)\le\lambda_2(\Omega)\le\cdots$ be the eigenvalues of the Dirichlet Laplacian $-\Delta$ on $\Omega$ (the self-adjoint operator associated with $\int_\Omega|\nabla f|^2\,dx$ on $H_0^1(\Omega)$), counted with multiplicity. Payne, P\'olya and Weinberger~\cite{PPW55,PPW56} proved $\lambda_{m+1}/\lambda_m\le3$ for planar domains and conjectured that $\lambda_2/\lambda_1$ is maximized by the disk; the natural $d$-dimensional form of their conjecture, which Thompson's extension~\cite{Tho69} of the bound to $\R^d$ made standard, asserts that for every $m\ge1$
\begin{equation}
\frac{\lambda_{m+1}(\Omega)}{\lambda_m(\Omega)}\le\frac{j_{d/2,1}^2}{j_{d/2-1,1}^2},
\end{equation}
the ratio $\lambda_2/\lambda_1$ of a ball. Ashbaugh and Benguria proved (eq:ppw) for $m=1$ in all dimensions~\cite{AB91bull,AB92ann,AB92cmp}, and, with a nodal-domain argument, for $m=2$ and $m=3$~\cite{AB91duke,AB93edin}. Song and Zhang~\cite{SZ26} proved the case $m=4$ in all dimensions, and Huang, Song, Zhou and Zou~\cite{HSZZ26} proved (eq:ppw) for planar sets and every $m\ge1$ (their Theorem~1.2; the $d$-dimensional statement (eq:ppw) is their Conjecture~1.1). In dimension three, Badalov~\cite{Bad26} (released December~3, 2026, and listed as [aiXiv:2612.06107](https://aixiv.online/abs/2612.06107) on December~17, 2026) previously stated (eq:ppw) for every $m\ge1$, sharpness at each index (including as a supremum over smooth connected domains), and strict inequality for connected domains when $m\ge2$; according to its public record, that proof uses a finite-dimensional Pauli compression for the common centre and an exact interval certificate for three radial form inequalities. We present an independent, purely analytic proof for $d=3$ and every $m\ge1$, together with a necessary-and-sufficient splitting characterization of equality for arbitrary bounded open sets.

In dimension three, $j_{1/2,1}=\pi$ and $j_{3/2,1}=\nu$, the first positive root of $\tan x=x$.

**Theorem.** 
Let $\Omega\subset\R^3$ be a nonempty bounded open set and let $m\ge1$ be an integer. Then
\begin{equation}
\frac{\lambda_{m+1}(\Omega)}{\lambda_m(\Omega)}\le\frac{j_{3/2,1}^2}{j_{1/2,1}^2}=\Big(\frac\nu\pi\Big)^2=2.04574\ldots.
\end{equation}
Equality holds if and only if there is an open ball $\mathcal B\subset\R^3$ such that

-  $\Omega\cap\partial\mathcal B=\emptyset$;

-  the first Dirichlet eigenfunction of $\mathcal B$, extended by zero, belongs to $H_0^1(\Omega)$;

-  the open set $\Omega\setminus\overline{\mathcal B}$ has exactly $m-1$ Dirichlet eigenvalues in $(0,\lambda_1(\mathcal B)]$ and none in $(\lambda_1(\mathcal B),\lambda_2(\mathcal B))$, counted with multiplicity (the empty set has no eigenvalues).

In that case $\lambda_m(\Omega)=\lambda_1(\mathcal B)$ and $\lambda_{m+1}(\Omega)=\lambda_2(\mathcal B)$. In particular, the inequality is strict if $\Omega$ is connected and $m\ge2$, and it is an equality for $m$ disjoint congruent balls.

The inequality in Theorem~(thm:main) and strictness for connected $\Omega$ with $m\ge2$ were previously stated by Badalov~\cite{Bad26}; conditions~(it:a)--(it:c) give our explicit necessary-and-sufficient characterization of equality for arbitrary bounded open sets.

Condition~(it:b) holds if and only if $\mathcal B\setminus\Omega$ has zero capacity (for instance if $\mathcal B\subset\Omega$), by the Havin--Bagby characterization of $H_0^1(\Omega)$~\cite[Thm.~9.1.3]{AH96}, since the zero-extended ground state of $\mathcal B$ is continuous and positive on $\mathcal B$. We do not use this reformulation.

### Architecture

We follow the planar strategy of Huang, Song, Zhou and Zou~\cite{HSZZ26}. Normalize $\lambda_m(\Omega)=\pi^2$, so that the target is $\lambda_{m+1}(\Omega)\le\nu^2$, and let $E_m$ be the span of the first $m$ eigenfunctions. The Ashbaugh--Benguria multiplier $g(r)=j_1(\nu r)\big/\big(\tfrac{\sin\pi r}{r}\big)$ turns the ground state of the unit ball into its second eigenfunctions. A single scalar trial field $g(|x-A|)\frac{x-A}{|x-A|}\,u$ with $u\in E_m$ has too few free parameters: its three components must each be orthogonal to $E_m$, which is $3m$ real conditions, while $u$ (up to scale) and $A$ supply only $m+2$, and the two counts balance only for $m=1$. In the plane, Huang, Song, Zhou and Zou combine two trial functions through complex multiplication.

In $\R^3$ we use quaternions: for $U=u+\bv$, with $u\in E_m$ and $\bv\in E_m^3$, the four components of $Z=F_AU$, $F_A=g(|x-A|)\widehat{x-A}\in\Img\HH$, are our trial functions (Section~(sec:trial)). Now the $4m$ orthogonality conditions on the components of $Z$ and the $4m$ real coefficients of $U$ in $E_m\otimes\HH$ form a square system $\cM(A)q=0$. Because $F_A$ is imaginary, $\cM(A)$ is skew-symmetric, so the three coordinates of $A$ only have to make one square skew matrix singular, and right multiplication by a unit quaternion preserves $\ker\cM(A)$ and supplies $\bv\perp\phi_A$ at no extra cost. The construction has three parts.

An exact energy identity (Lemma~(lem:energy)) writes the energy of $Z$ as that of $U$ minus a remainder form $R_A$ and a spin--orbit term $\cS_A$. A degree argument for maps $S^3\to GL_{4m}(\R)$ produces a centre at which all $4m$ orthogonality conditions hold (Theorem~(thm:centre)). The proof then reduces to the four-function inequality $R_A(U)+\cS_A(U)+\theta\,q_{\pi^2}(\bv)\ge0$ for $\bv\perp\phi_A$, with $\theta=\frac34$ (Theorem~(thm:four)).

The $\theta$-term is free: with $q_\tau(f):=\int(|\nabla f|^2-\tau|f|^2)\,dx$, the final chain (eq:chain) only needs $q_{\pi^2}(u)+(1+\theta)q_{\pi^2}(\bv)\le0$, and $q_{\pi^2}\le0$ on all of $E_m$. It is also needed in our argument: on sectors $\ell\ge3$ our bound for the scalar part absorbs only a spin--orbit weight $\alpha<\ell$ (Section~(sec:four)), and the remaining loss of the vector part is paid by the angular energy $\theta\,\ell(\ell+1)/r^2$ that $\theta q_{\pi^2}(\bv)$ contributes.

The constraint $\bv\perp\phi_A$ is needed as well, because $R_A+\theta q_{\pi^2}$ vanishes at the ball ground state $\phi_A$, so without it the radial sector of $\bv$ is not controlled.

On each spherical-harmonic sector, the spin--orbit term is split between the scalar and the vector part by an elementary lemma with one free parameter (Lemma~(lem:sector)). For a suitable choice of that parameter, every sector reduces to three scalar radial inequalities (Theorem~(thm:radial)). These follow from comparison with the sector ground states $j_\ell(\pi r)$, a $C^1$-glued Picone comparison function for the vector part, the first nonzero radial Neumann eigenvalue $\nu^2$ of the unit ball, and three explicit bounds on a single function $\Gamma_\ell$ (Proposition~(prop:three)), which we prove by partial fractions. The proof uses no computer assistance; its only numerical input is the enclosure (eq:nu).

We use without proof the spectral theorem and min--max principle for the Dirichlet Laplacian on bounded open sets, the Dirichlet and Neumann eigenfunctions $j_\ell(\rho r)Y(x/r)$ of a ball, the monotonicity of the first zero $j_{\mu,1}$ of $J_\mu$ in $\mu$~\cite[\S10.21(iv)]{DLMF}, the decomposition $L^2(S^2)=\bigoplus_{\ell\ge0}\cH_\ell$ into spherical harmonics with $-\Delta_S=\ell(\ell+1)$ on $\cH_\ell$, the reality of the zeros and the Hadamard product of $J_\mu$ for $\mu>0$~\cite[\S10.21(i), 10.21.15]{DLMF}, the partial fraction expansion of $\cot x$~\cite[4.22.3]{DLMF}, standard properties of $H^1$ and $H_0^1$, and Stokes' theorem.

## Bessel functions

### Notation

Let $j_\ell$ be the spherical Bessel functions: $j_0(x)=\frac{\sin x}{x}$, $j_1(x)=\frac{\sin x}{x^2}-\frac{\cos x}{x}$, $j_{\ell+1}(x)=\frac{2\ell+1}{x}j_\ell(x)-j_{\ell-1}(x)$, and $j_\ell'(x)=\frac{\ell}{x}j_\ell(x)-j_{\ell+1}(x)$. Put $c_\ell:=\ell(\ell+1)$. For $\rho>0$ the function $w(r)=j_\ell(\rho r)$ solves
\begin{equation}
w''+\tfrac2rw'+\Big(\rho^2-\frac{c_\ell}{r^2}\Big)w=0.
\end{equation}
The positive zeros of $j_1$ are the positive roots $x_1<x_2<\cdots$ of $\tan x=x$, exactly one in each interval $(k\pi,(k+\frac12)\pi)$, $k\ge1$. Indeed, $j_1(x)=(\sin x-x\cos x)/x^2$ vanishes for $x>0$ if and only if $\cos x\ne0$ and $\tan x=x$; since $(\tan x-x)'=\tan^2x$, we have $\tan x>x$ on $(0,\frac\pi2)$, while on each $(k\pi-\frac\pi2,k\pi+\frac\pi2)$, $k\ge1$, the function $\tan x-x$ increases from $-\infty$ to $+\infty$ and equals $-k\pi$ at $k\pi$. Put $\nu:=x_1$. Since $\tan(4.49)=4.4223<4.49$ and $\tan(4.5)=4.6373>4.5$,
\begin{equation}
4.49<\nu<4.5,\qquad d_0:=\nu^2-\pi^2\in(10.290,10.381),\qquad D:=d_0-2\in(8.290,8.381),
\end{equation}
using $\pi^2\in(9.8696,9.8697)$ and $\nu^2\in(20.160,20.250)$.

For $0<r<1$ define the radial functions
\[
\phi(r)=\frac{\sin\pi r}{r},\quad\psi(r)=j_1(\nu r),\quad g(r)=\frac{\psi(r)}{\phi(r)},\quad\phi_\ell(r)=j_\ell(\pi r)\ (\ell\ge1),\quad\phi_0:=\phi.
\]
Both $\phi$ and $\psi$ are positive on $(0,1)$ with simple zeros at $r=1$; $\phi'(1)=-\pi$ and $\psi'(1)=\nu j_0(\nu)=\sin\nu<0$. Hence $g$ extends analytically across $r=1$ with $g(1)=\gamma:=-\sin\nu/\pi>0$. By (eq:bessel-ode), $\phi''(1)=-2\phi'(1)$ and $\psi''(1)=-2\psi'(1)$, which gives $g'(1)=0$. We set $g:=\gamma$ on $[1,\infty)$. Then $g\in C^1[0,\infty)$, $g'$ is Lipschitz, $g(r)=\frac{\nu}{3\pi}r+O(r^3)$ at $0$, and we put
\[
W:=g^2/\gamma^2,\qquad p:=1-W,
\]
so $W\equiv1$ and $p\equiv0$ on $[1,\infty)$, and $p(r)=O((1-r)^2)$ as $r\uparrow1$.

On $0<r<1$, with $s:=r^2$, define the logarithmic derivatives
\[
\eta:=\frac{rg'}{g},\qquad\zeta:=-\frac{r\phi'}{\phi}=1-\pi r\cot\pi r,\qquad\Lambda_\ell:=\frac{r\phi_\ell'}{\phi_\ell}\quad(\Lambda_0=-\zeta),
\]
\[
\varepsilon_\ell:=\ell-\Lambda_\ell=\frac{\pi r\,j_{\ell+1}(\pi r)}{j_\ell(\pi r)},
\]
and
\begin{equation}
\omega_\ell:=\Lambda_\ell+\zeta,\qquad\Gamma_\ell:=2\eta\,\omega_\ell=2\,\frac{rg'}{g}\Big(\frac{r\phi_\ell'}{\phi_\ell}-\frac{r\phi'}{\phi}\Big)\qquad(\ell\ge0;\ \Gamma_0=0).
\end{equation}
The function $\Gamma_\ell$ is the potential that appears when the remainder form is written relative to the sector ground state $\phi_\ell$ (Lemma~(lem:ground)). For $\ell\ge1$ it runs from $\Gamma_\ell(0^+)=2\ell$ to $\Gamma_\ell(1^-)=\frac{2D}{3}$ (by Lemma~(lem:delta) and (eq:omega-form) below).

### Zeros and partial fractions

For $\ell\ge0$ let $\rho_{\ell,1}<\rho_{\ell,2}<\cdots$ be the positive zeros of $j_\ell$; thus $\rho_{0,k}=k\pi$ and $\rho_{1,k}=x_k$.

**Lemma.** 
If $0\le\ell<\ell'$, then $\rho_{\ell',1}>\rho_{\ell,1}$. In particular $\phi_\ell>0$ on $(0,1]$ for $\ell\ge1$, and $\rho_{\ell,1}>\nu$ for $\ell\ge2$.

Since $\rho_{\ell,k}=j_{\ell+1/2,k}$, this is the monotonicity of $j_{\mu,1}$ in $\mu$~\cite[\S10.21(iv)]{DLMF}; the consequences follow from $\rho_{0,1}=\pi$ and $\rho_{1,1}=\nu$.

The Hadamard product $j_\ell(x)=\frac{x^\ell}{(2\ell+1)!!}\prod_{k\ge1}(1-x^2/\rho_{\ell,k}^2)$ and the partial fraction expansion of $\cot$ give
\begin{equation}
\frac{xj_\ell'(x)}{j_\ell(x)}=\ell-\sum_{k\ge1}\frac{2x^2}{\rho_{\ell,k}^2-x^2}\quad(0\le x<\rho_{\ell,1}),\qquad1-x\cot x=\sum_{k\ge1}\frac{2x^2}{k^2\pi^2-x^2}\quad(0\le x<\pi).
\end{equation}
(Positivity of the product at any $0<x_0<\rho_{\ell,1}$ gives $\sum_k\rho_{\ell,k}^{-2}<\infty$, which justifies logarithmic differentiation.)

**Lemma.** 
For $0<s<1$ and $r=\sqrt s$:

- $\zeta=\dfrac{2s}{1-s}+2s\,S(s)$, where $S(s):=\sum_{k\ge2}\frac1{k^2-s}$ is increasing and $S(s)\ge S(0)=\frac{\pi^2}6-1$.

- For $\ell\ge1$, $\varepsilon_\ell=2s\,\mathcal E_\ell(s)$, where $\mathcal E_\ell(s):=\sum_{k\ge1}\frac{\pi^2}{\rho_{\ell,k}^2-\pi^2s}$ is positive and increasing on $(0,1]$, so $\mathcal E_\ell(s)\le\frac12\varepsilon_\ell(1)$, and
\[
\varepsilon_1(1)=3,\qquad\varepsilon_2(1)=\frac{15-\pi^2}3,\qquad\varepsilon_3(1)=\frac{105-10\pi^2}{15-\pi^2}.
\]
Moreover $\mathcal E_1(s)\le\frac{\varsigma}{1-\varsigma s}+S(s)$, where $\varsigma:=\pi^2/\nu^2<\frac12$.

**Proof.** 
Both expansions are (eq:pf) at $x=\pi r$; every term is positive and increasing in $s$ because $\rho_{\ell,k}>\pi$ (Lemma~(lem:zeros)). The values at $s=1$ follow from $j_1(\pi)=\frac1\pi$, $j_2(\pi)=\frac3{\pi^2}$, $j_3(\pi)=\frac{15-\pi^2}{\pi^3}$ and $j_4(\pi)=\frac{105-10\pi^2}{\pi^4}$. The $k=1$ term of $\mathcal E_1$ is $\frac{\varsigma}{1-\varsigma s}$, and for $k\ge2$, $x_k>k\pi$ gives $\frac{\pi^2}{x_k^2-\pi^2s}\le\frac1{k^2-s}$. Finally $\varsigma<\frac12$ because $\nu^2>20.16>2\pi^2$.

The next lemma is the three-dimensional analogue of the planar estimates of~\cite[\S3]{HSZZ26}.

**Lemma.** 
For $0<s<1$,
\begin{equation}
\eta=1-s\,\delta(s),\qquad\delta(s):=2\sum_{k\ge2}\Big(\frac{b_k}{1-b_ks}-\frac{a_k}{1-a_ks}\Big),\qquad a_k:=\frac1{k^2},\quad b_k:=\frac{\nu^2}{x_k^2}.
\end{equation}
The function $\delta$ is real-analytic on $[0,1]$, all its derivatives of order $\ge0$ are positive there, and
\begin{equation}
\delta(0)=\frac{\nu^2}5-\frac{\pi^2}3,\qquad\delta(1)=1,\qquad\delta'(1)=c_1':=\frac{d_0-8}6,\qquad\tfrac12\delta''(1)=c_2':=\frac{12-d_0}8.
\end{equation}
Consequently $H(s):=\frac{1-\delta(s)}{1-s}$ extends real-analytically to $[0,1]$ with $H(1)=c_1'$, and

- $0<\delta<1$ on $[0,1)$, $\eta=(1-s)(1+sH)$, and $1-s\le\eta<1$ on $(0,1)$; in particular $g'>0$, $0<W<1$ and $p>0$ on $(0,1)$;

- $H$ is nondecreasing, $H(s)\ge H(0)=1-\frac{\nu^2}5+\frac{\pi^2}3>0$, and $H(s)\ge c_1'-c_2'(1-s)$ for $0\le s<1$.

**Proof.** 
Write $\eta=\frac{r\psi'}{\psi}-\frac{r\phi'}{\phi}$. By (eq:pf) with $\ell=1$, $x=\nu r$, and with $x=\pi r$,
\[
\frac{r\psi'}{\psi}=1-\sum_{k\ge1}\frac{2b_ks}{1-b_ks},\qquad-\frac{r\phi'}{\phi}=\sum_{k\ge1}\frac{2a_ks}{1-a_ks}.
\]
The terms $k=1$ cancel because $a_1=b_1=1$, which gives (eq:delta). For $k\ge2$ we have $x_k<(k+\frac12)\pi\le k\nu$ (as $\nu-\pi>\frac\pi4$), so $a_k<b_k\le b_2<1$, and $\sum_kb_k<\infty$. Hence (eq:delta) and all its termwise derivatives converge uniformly on $[0,1]$, and
\[
\delta^{(n)}(s)=2\,n!\sum_{k\ge2}\Big[\Big(\frac{b_k}{1-b_ks}\Big)^{n+1}-\Big(\frac{a_k}{1-a_ks}\Big)^{n+1}\Big]>0\qquad(n\ge0),
\]
because $x\mapsto\frac{x}{1-xs}$ is increasing on $[0,1)$.

The value $\delta(0)$ follows from $\frac{r\psi'}\psi=1-\frac{\nu^2}5s+O(s^2)$ and $\frac{r\phi'}\phi=-\frac{\pi^2}3s+O(s^2)$. Since $g(1)>0=g'(1)$, $\eta(1^-)=0$, that is, $\delta(1)=1$. For the derivatives at $s=1$ put $\Psi_1(s):=\sin(\pi\sqrt s)/\sqrt s$ and $\Psi_2(s):=j_1(\nu\sqrt s)/\sqrt s$. Then $g(\sqrt s)/\sqrt s=\Psi_2/\Psi_1$, and since $\frac{d}{ds}\log\frac{g(\sqrt s)}{\sqrt s}=\frac{\eta-1}{2s}$,
\[
\delta=-2\,\frac{d}{ds}\log\frac{\Psi_2}{\Psi_1}.
\]
The functions $\Psi_1,\Psi_2$ are entire in $s$, vanish at $s=1$, and are the radial eigenfunctions in dimensions $n=3$ and $n=5$ written in the variable $s$: $4s\Psi''+2n\Psi'+\rho^2\Psi=0$ with $(n,\rho^2)=(3,\pi^2)$ and $(5,\nu^2)$ respectively. Inserting $\Psi=C\,u(1+k_1u+k_2u^2+k_3u^3+\cdots)$ with $u:=1-s$ gives $k_1=\frac n4$, $k_2=\frac{n(n+2)-\rho^2}{24}$ and $k_3=\frac{n+4}8k_2-\frac{n\rho^2}{192}$. Therefore
\[
\log\frac{\Psi_2}{\Psi_1}=\mathrm{const}+\frac u2+\frac{8-d_0}{24}u^2+\frac{12-d_0}{48}u^3+O(u^4),\qquad\delta=1-\frac{d_0-8}6u+\frac{12-d_0}8u^2+O(u^3),
\]
which is (eq:delta-values).

For (a): $\delta$ is positive and increasing with $\delta(1)=1$, so $\eta=1-s\delta=(1-s)+s(1-\delta)=(1-s)(1+sH)\in[1-s,1)$. Thus $g'=\eta g/r>0$ on $(0,1)$ and $0<g<\gamma$ there. For (b): $H(s)$ is the slope of the chord of the convex function $\delta$ between $s$ and $1$, hence nondecreasing, and $H(0)=1-\delta(0)>0$ by (a). Taylor's formula at $1$ together with $0\le\delta''\le\delta''(1)=2c_2'$ (as $\delta'''\ge0$) gives $\delta(s)\le1-c_1'(1-s)+c_2'(1-s)^2$.

### The three inequalities for \texorpdfstring{$\Gamma_\ell$
{Gamma}}

**Proposition.** 
For $0<s<1$ and $r=\sqrt s$,
\[
(1-s)\,\omega_1\ge1,\qquad(1-s)\,\omega_2\ge2-\kappa_2\,s(1-s),\quad\kappa_2:=7-\tfrac{2\pi^2}3,\qquad(1-s)\,\omega_3\ge3-s.
\]
Consequently, for all $0<r<1$,
\begin{equation}
\Gamma_1(r)>2,\qquad\Gamma_2(r)>4,\qquad\Gamma_3(r)\ge\frac{2D}3.
\end{equation}

**Proof.** 
By Lemma~(lem:pf), $\omega_\ell=\ell-\varepsilon_\ell+\zeta=\ell+2s\big[\frac1{1-s}+S-\mathcal E_\ell\big]$, so
\begin{equation}
(1-s)\,\omega_\ell=\ell(1-s)+2s+2s(1-s)(S-\mathcal E_\ell)\qquad(\ell\ge1).
\end{equation}
For $\ell=1$, Lemma~(lem:pf)(b) gives $S-\mathcal E_1\ge-\frac{\varsigma}{1-\varsigma s}$, hence $(1-s)\omega_1\ge1+\frac{s(1-2\varsigma+\varsigma s)}{1-\varsigma s}\ge1$. For $\ell=2$, $S-\mathcal E_2\ge(\frac{\pi^2}6-1)-\frac{15-\pi^2}6=-\frac{\kappa_2}2$. For $\ell=3$, $S-\mathcal E_3\ge(\frac{\pi^2}6-1)-\frac{105-10\pi^2}{2(15-\pi^2)}>0.6449-0.6145>0$, so $(1-s)\omega_3\ge3-s$.

By Lemma~(lem:delta), $\frac12\Gamma_\ell=\eta\,\omega_\ell=(1+sH)\cdot(1-s)\omega_\ell$. The bound $\Gamma_1>2$ follows from $\frac12\Gamma_1\ge1+sH>1$. For $\Gamma_2$, using $\eta<1$ and $H\ge H(0)$,
\[
\tfrac12\Gamma_2\ge(1+sH)\big(2-\kappa_2s(1-s)\big)=2+s\big[2H-\kappa_2\,\eta\big]>2+s\big[2H(0)-\kappa_2\big],
\]
and $2H(0)-\kappa_2=2\big(\frac{2\pi^2}3-\frac52-\frac{\nu^2}5\big)>2(6.5797-2.5-4.05)>0$. For $\Gamma_3$, Lemma~(lem:delta)(b) gives $\frac12\Gamma_3\ge P(s):=\big(1+s(c_1'-c_2'(1-s))\big)(3-s)$. With $u=1-s$, and using $2(1+c_1')=\frac D3$ and $1-c_1'-2c_2'=\frac{c_1'}2$,
\[
P(s)=\frac D3+u\Big[\frac{c_1'}2-(c_1'-c_2')\,u+c_2'\,u^2\Big]\ge\frac D3,
\]
because the quadratic in brackets has positive leading coefficient and negative discriminant: by (eq:nu), $c_1'\in(0.381,0.397)$ and $c_2'\in(0.202,0.214)$, so $(c_1'-c_2')^2<0.039<0.153<2c_1'c_2'$.

Throughout the rest of the paper $\theta:=\frac34$. From (eq:nu), with $\theta\pi^2<7.4023$,
\begin{equation}
\frac{2D}3>\frac{16}3,\qquad\theta\pi^2<D,\qquad6\nu^2>\pi^4,\qquad d_0-\theta\pi^2-\frac{43}{16}>0.2.
\end{equation}

## Trial fields and the energy identity

### Quaternions

Write $\HH=\R\oplus\R^3\ni q=q_0+\mathbf q$ with product $(a_0+\mathbf a)(b_0+\mathbf b)=a_0b_0-\mathbf a\cdot\mathbf b+a_0\mathbf b+b_0\mathbf a+\mathbf a\times\mathbf b$, conjugation $\bar q=q_0-\mathbf q$, and the Euclidean inner product $\langle p,q\rangle=\Rea(\bar pq)$; then $|pq|=|p||q|$. Let $\be_1,\be_2,\be_3$ be the standard basis of $\R^3=\Img\HH$. For $\mathbf a,\mathbf b\in\R^3$ and $p,q\in\HH$ we have $\overline{\mathbf ap}\,\mathbf bq=-\bar p\,\mathbf a\mathbf b\,q$ and $\mathbf a\mathbf b=-\mathbf a\cdot\mathbf b+\mathbf a\times\mathbf b$, so
\begin{equation}
\langle\mathbf ap,\mathbf bq\rangle=(\mathbf a\cdot\mathbf b)\langle p,q\rangle-\langle p,(\mathbf a\times\mathbf b)q\rangle,\qquad\langle p,\mathbf aq\rangle=-\langle\mathbf ap,q\rangle,\qquad|\mathbf ap|=|\mathbf a||p|.
\end{equation}
Thus left multiplication by a vector is skew-symmetric, and right multiplications commute with left multiplications. We write an $\HH$-valued function as $U=u+\bv$ with real part $u$ and imaginary part $\bv$.

### The multiplier and the forms

For a centre $A\in\R^3$ write $y=x-A$, $r=|y|$, $\hat y=y/r$, and set
\[
F_A(x):=g(r)\,\hat y\in\Img\HH,\qquad\phi_A(x):=\phi(r)\ (r<1),\qquad\phi_A(x):=0\ (r\ge1).
\]
For $r>0$, $DF_A=g'\hat y\hat y^{\mathsf T}+\frac gr(I-\hat y\hat y^{\mathsf T})$, and $0<g'<\frac gr\le\frac{\nu}{3\pi}$ on $(0,1)$ by Lemma~(lem:delta)(a) (since $\eta<1$, $g/r$ decreases). Hence $F_A\in C^1(\R^3;\R^3)$ is bounded and globally Lipschitz, with $|F_A|=g\le\gamma$, $\operatorname{Lip}(F_A)=\frac\nu{3\pi}$, and $F_A=F_0(\cdot-A)$. For scalar- or $\HH$-valued $f\in H^1(\R^3)$ put $q_\tau(f):=\int_{\R^3}(|\nabla f|^2-\tau|f|^2)\,dx$ and define the *remainder form*
\begin{equation}
R_A(f):=\int_{B_1(A)}\Big[p\big(|\nabla f|^2-\pi^2|f|^2\big)+\frac{2W\eta\zeta}{r^2}|f|^2\Big]dx+\int_{\R^3\setminus B_1(A)}\Big(d_0-\frac2{r^2}\Big)|f|^2\,dx.
\end{equation}
The coefficient $2W\eta\zeta/r^2$ is bounded on $(0,1)$, with limit $\frac{2D}3$ at $r=1$ (there $W\to1$, $\eta=O(1-r)$, $\zeta=O((1-r)^{-1})$), so $R_A$ is a continuous quadratic form on $H^1(\R^3)$.

Let $L_c:=(y\times\nabla)_c$, $c=1,2,3$, be the angular derivatives about $A$, acting componentwise, and define the *spin--orbit operator* and form
\[
KU:=-\sum_{c=1}^3\be_c\,(L_cU),\qquad\cS_A(U):=2\int_{\R^3}\frac{W(r)}{r^2}\langle U,KU\rangle\,dx.
\]
Since $|KU|\le3r|\nabla U|$, $W\le Cr^2$ near $0$ and $W\le1$, $\cS_A$ is a continuous quadratic form on $H^1(\R^3;\HH)$.

**Lemma (Energy identity).** 
Let $U\in H^1(\R^3;\HH)$ and $Z:=F_AU$. Then $Z\in H^1(\R^3;\HH)$, $|Z|=g(r)|U|$, and
\begin{equation}
\gamma^{-2}q_{\nu^2}(Z)=q_{\pi^2}(U)-R_A(U)-\cS_A(U).
\end{equation}
If $U\in H_0^1(\Omega;\HH)$ for an open set $\Omega$, then $Z\in H_0^1(\Omega;\HH)$.

**Proof.** 
The identity $|Z|=|F_A||U|$ is (eq:quat). Let $U\in C_c^\infty(\R^3;\HH)$ and $F=F_A$. By (eq:quat), for $k=1,2,3$ and $x\ne A$,
\[
|\partial_kZ|^2=|\partial_kF|^2|U|^2+g^2|\partial_kU|^2+2(\partial_kF\cdot F)\langle U,\partial_kU\rangle-2\langle U,(\partial_kF\times F)\,\partial_kU\rangle.
\]
From $\partial_kF=g'\frac{y_k}{r}\hat y+\frac gr(\be_k-\frac{y_k}r\hat y)$ we get $\sum_k|\partial_kF|^2=g'^2+\frac{2g^2}{r^2}$, $\partial_kF\cdot F=gg'\frac{y_k}r$ and $\partial_kF\times F=\frac{g^2}{r^2}\be_k\times y$, while $\sum_k(\be_k\times y)\partial_k=-\sum_c\be_cL_c$. Hence
\begin{equation}
|\nabla Z|^2=g^2|\nabla U|^2+\Big(g'^2+\frac{2g^2}{r^2}\Big)|U|^2+gg'\,\partial_r|U|^2-\frac{2g^2}{r^2}\langle U,KU\rangle.
\end{equation}
The field $gg'\hat y|U|^2$ is Lipschitz with compact support, so $\int gg'\partial_r|U|^2=-\int r^{-2}(r^2gg')'|U|^2$, and $g'^2-r^{-2}(r^2gg')'=-g(g''+\frac2rg')$. This vanishes for $r>1$. For $r<1$, inserting $\psi=g\phi$ into (eq:bessel-ode) gives $g''+\frac2rg'=-(d_0-\frac2{r^2})g-2g'\frac{\phi'}{\phi}$, hence
\[
g'^2+\frac{2g^2}{r^2}-\frac1{r^2}(r^2gg')'-\nu^2g^2=-\pi^2g^2+2gg'\frac{\phi'}{\phi}=-\gamma^2\Big(\pi^2W+\frac{2W\eta\zeta}{r^2}\Big).
\]
Integrating (eq:pointwise) and using $p=1-W$ gives (eq:energy) for smooth $U$. All terms are continuous on $H^1$ (multiplication by $F_A\in W^{1,\infty}$ is bounded on $H^1$), so (eq:energy) extends by density. If $C_c^\infty(\Omega)\ni U_n\to U$ in $H^1$, then $F_AU_n$ are Lipschitz with compact support in $\Omega$ and converge to $Z$ in $H^1$, so $Z\in H_0^1(\Omega)$.

For scalar $f$, $Kf$ is imaginary and $\cS_A(f)=0$, so
\begin{equation}
R_A(f)=q_{\pi^2}(f)-\gamma^{-2}\sum_{a=1}^3q_{\nu^2}(F_{A,a}f).
\end{equation}
This is the remainder form of Li, Tang and Zhang~\cite{LTZ26}, whose radial remainder identity is the case $\ell=0$ of Lemma~(lem:ground) below; Song and Zhang~\cite[\S3]{SZ26} extended that identity to non-radial functions.

## A common centre

Let $\cM(A)$ be the real $4m\times4m$ matrix of the orthogonality conditions on $Z=F_AU$, $U\in E\otimes\HH$; it is skew-symmetric because $F_A$ is imaginary. Skew-symmetry makes $t+\cM(A)$ invertible whenever $t\ne0$, so a centre $A$ with $\cM(A)$ singular is the same as a singular point of $(A,t)\mapsto t+\cM(A)$ on $\R^4$. For a far-away centre $A=R\omega$ ($|\omega|=1$, $R\to\infty$), $\cM(A)$ approaches left multiplication by $-\gamma\omega$ on $\HH^m$, and quaternion left multiplication has nonzero degree on $S^3$, so $\cM$ cannot be invertible everywhere. This is the three-dimensional analogue of the planar winding argument of Huang, Song, Zhou and Zou~\cite{HSZZ26}.

**Theorem.** 
Let $\Omega\subset\R^3$ be bounded and open and let $E\subset L^2(\Omega;\R)$ be a subspace of dimension $m\ge1$. Then there are $A_*\in\R^3$ and $U=u+\bv\in E\otimes\HH$, $U\ne0$, such that

- each of the four real components of $Z=F_{A_*}U$ is $L^2(\Omega)$-orthogonal to $E$, and $\|Z\|_{L^2}>0$;

- $\int_\Omega\bv\,\phi_{A_*}\,dx=0$.

**Proof.** 
Let $e_1,\dots,e_m$ be an orthonormal basis of $E$ and define
\[
\mathbf m_{jk}(A):=\int_\Omega F_A\,e_je_k\,dx\in\Img\HH,\qquad(\cM(A)q)_j:=\sum_{k=1}^m\mathbf m_{jk}(A)\,q_k\qquad(q\in\HH^m).
\]
For $U=\sum_ke_kq_k$ we have $\int_\Omega(F_AU)e_j=(\cM(A)q)_j$, so the components of $F_AU$ are orthogonal to $E$ if and only if $\cM(A)q=0$. We regard $\cM(A)$ as a real linear map of $\HH^m=\R^{4m}$ and record three properties. Here $\mu_wq:=(wq_j)_j$ denotes left multiplication by $w\in\HH$ on $\HH^m$; it is skew-symmetric for $w\in\Img\HH$ and an isometry for $|w|=1$.

*Skew-symmetry.* By (eq:quat) and $\mathbf m_{jk}=\mathbf m_{kj}$, $\langle p,\cM(A)q\rangle=-\langle\cM(A)p,q\rangle$. Hence $|(t+\cM(A))q|^2=t^2|q|^2+|\cM(A)q|^2$ for $t\in\R$.

*Lipschitz continuity.* $\cM(A)q$ is the coefficient vector of the $L^2$-projection of $F_AU$ onto $E\otimes\HH$, so $\|\cM(A)-\cM(A')\|\le\sup|F_A-F_{A'}|\le\frac\nu{3\pi}|A-A'|$.

*Far field.* Let $\Omega\subset B_{R_1}(0)$ and $A=R\omega$ with $|\omega|=1$, $R>R_1+1$. For $x\in\Omega$, $r=|x-A|>1$, so $F_A(x)=\gamma\frac{x-R\omega}{r}$ and $|F_A(x)+\gamma\omega|\le\frac{2\gamma R_1}{R-R_1}=:\varkappa_R$. Hence $\|\cM(R\omega)+\gamma\mu_\omega\|\le\varkappa_R$.

*A homotopy invariant.* For a smooth map $G$ from a manifold into $GL_N(\R)$ let $\vartheta=G^{-1}dG$ and $\Theta(G):=\operatorname{tr}(\vartheta\wedge\vartheta\wedge\vartheta)$. Since $d\vartheta=-\vartheta\wedge\vartheta$ and $\operatorname{tr}(\vartheta\wedge\vartheta^{\wedge3})=-\operatorname{tr}(\vartheta^{\wedge3}\wedge\vartheta)$, the form $\Theta(G)$ is closed. By Stokes' theorem, for a closed oriented $3$-manifold $\Sigma$ the number $\operatorname{wind}(G):=\int_\Sigma\Theta(G)$ is invariant under smooth homotopies of $G\colon\Sigma\to GL_N(\R)$, and $\operatorname{wind}(G|_{\partial\mathbb B})=0$ if $G$ is smooth and invertible on a closed $4$-ball $\mathbb B$.

*Model computation.* For $w\in\HH\setminus\{0\}$, $\mu_w^{-1}d\mu_w=\mu_{w^{-1}dw}$, and $\operatorname{tr}_{\R^4}(q\mapsto aq)=4\Rea a$, so $\Theta(\mu_w)=4m\,\chi$ with $\chi:=\Rea\big((w^{-1}dw)^{\wedge3}\big)$, a closed $3$-form on $\HH\setminus\{0\}$ invariant under dilations and under $w\mapsto aw$, $|a|=1$. At $w=1$, $\chi(\be_1,\be_2,\be_3)=6\Rea(\be_1\be_2\be_3)=-6$; by invariance $\chi|_{S^3}=-6\,\mathrm{vol}_{S^3}$ and $\int_{S^3}\chi=-12\pi^2$. Since $\chi$ is closed, $\int_\Sigma\chi=\pm12\pi^2$ for every ellipsoid $\Sigma\subset\HH$ centred at $0$.

*Existence of a singular point.* Suppose $\cM(A)$ is invertible for every $A$. Fix $R_0>R_1+1$ with $\varkappa_{R_0}<\gamma/2$. By compactness there is $\sigma_0>0$ with $|\cM(A)q|\ge\sigma_0|q|$ for $|A|\le R_0$. Let $\cM_\epsilon$ be a mollification of $\cM$ in $A$; it is smooth, skew-symmetric, and $\|\cM_\epsilon-\cM\|\le\frac\nu{3\pi}\epsilon<\min(\sigma_0,\gamma/2)$ for small $\epsilon$. For $(A,t)\in\R^4$ and $0\le\tau\le1$ put
\[
G_\tau(A,t):=t+(1-\tau)\cM_\epsilon(A)-\tau\frac{\gamma}{R_0}\mu_A.
\]
The operator $(1-\tau)\cM_\epsilon(A)-\tau\frac\gamma{R_0}\mu_A$ is skew-symmetric, so $G_\tau(A,t)$ is invertible whenever $t\ne0$.

On the closed ball $\mathbb B_{R_0}=\{|A|^2+t^2\le R_0^2\}$, $G_0$ is also invertible at $t=0$, hence $\operatorname{wind}(G_0|_{\partial\mathbb B_{R_0}})=0$.

Points of $\partial\mathbb B_{R_0}$ with $t=0$ have $A=R_0\omega$, and there $G_\tau=-\gamma\mu_\omega+(1-\tau)[\cM_\epsilon(R_0\omega)+\gamma\mu_\omega]$ with $\|\cM_\epsilon(R_0\omega)+\gamma\mu_\omega\|<\gamma$, so $G_\tau$ is invertible. Thus $G_\tau|_{\partial\mathbb B_{R_0}}$ is a smooth homotopy in $GL_{4m}(\R)$ from $G_0$ to $G_1=\mu_w$, $w(A,t)=t-\frac\gamma{R_0}A$. As $w$ is a linear isomorphism $\R^4\to\HH$, it maps $\partial\mathbb B_{R_0}$ onto an ellipsoid, and $\operatorname{wind}(G_1|_{\partial\mathbb B_{R_0}})=\pm4m\cdot12\pi^2\ne0$, a contradiction.

*Conclusion.* So $\cM(A_*)q=0$ for some $A_*$ and $q\ne0$. Put $U^0:=\sum_ke_kq_k\ne0$. The kernel of $\cM(A_*)$ is invariant under right multiplication by quaternions. Let $a:=\int_\Omega U^0\phi_{A_*}\,dx\in\HH$ and $U:=U^0\bar a/|a|$ if $a\ne0$, $U:=U^0$ otherwise. Then $\cM(A_*)$ still annihilates the coefficient vector of $U$, and $\int_\Omega U\phi_{A_*}=|a|\in\R$, which is (ii). Finally $\|Z\|^2=\int_\Omega g(|x-A_*|)^2|U|^2\,dx>0$ because $g>0$ off $A_*$.

## The four-function inequality

**Theorem (Four-function inequality).** 
Let $A\in\R^3$ and let $U=u+\bv\in H^1(\R^3;\HH)$ have compact support with $\int_{\R^3}\bv\,\phi_A\,dx=0$. Then
\[
\cQ(U):=R_A(U)+\cS_A(U)+\theta\,q_{\pi^2}(\bv)\ge0,
\]
with equality if and only if $\bv=0$ and $u=c\,\phi_A$ for some $c\in\R$. Equivalently, by (eq:energy),
\begin{equation}
\gamma^{-2}q_{\nu^2}(F_AU)\le q_{\pi^2}(u)+\tfrac74\,q_{\pi^2}(\bv).
\end{equation}

The proof occupies the rest of this section and Section~(sec:radial). We take $A=0$.

### The spin--orbit operator on a sphere

The operators $L_c$ are tangential to spheres, commute with radial functions and with the Laplace--Beltrami operator $\Delta_S$, are skew-symmetric on $L^2(S^2)$, and satisfy $L_1^2+L_2^2+L_3^2=\Delta_S$ and $[L_1,L_2]=-L_3$ (cyclically). Let $\cH_\ell$ be the real spherical harmonics of degree $\ell$, and write $\langle\Phi,\Psi\rangle_S:=\int_{S^2}\langle\Phi,\Psi\rangle\,d\omega$ for $\HH$-valued functions on $S^2$.

**Lemma.** 

- $K$ commutes with radial functions, is symmetric for $\langle\cdot,\cdot\rangle_S$, and maps $\cH_\ell\otimes\HH$ into itself.

- $K^2-K=-\Delta_S$. Hence $K^2-K=c_\ell$ on $\cH_\ell\otimes\HH$, the eigenvalues of $K$ there lie in $\{-\ell,\ell+1\}$, and $\langle\Phi,K\Phi\rangle_S\ge-\ell\|\Phi\|_S^2$ for $\Phi\in\cH_\ell\otimes\HH$.

- $K$ maps real-valued functions to $\Img\HH$-valued ones.

**Proof.** 
(a) Left multiplication by $\be_c$ is skew by (eq:quat) and commutes with the skew operator $L_c$, which preserves $\cH_\ell$. (b) $K^2=-\sum_cL_c^2+\sum_{c<c'}\be_c\be_{c'}[L_c,L_{c'}]$, and $\be_1\be_2[L_1,L_2]+\be_2\be_3[L_2,L_3]+\be_1\be_3[L_1,L_3]=-\be_3L_3-\be_1L_1-\be_2L_2=K$; moreover $x^2-x-c_\ell=(x+\ell)(x-\ell-1)$. (c) For real $Y$, $KY=-\sum_c(L_cY)\be_c$.

The scalar part $u$ and the vector part $\bv$ of a sector are coupled through $\langle Ku,\bv\rangle_S$. The next lemma bounds this coupling by Cauchy--Schwarz with a free weight $\alpha$. The weight determines how the spin--orbit loss is shared between $u$ and $\bv$, and the constant $\beta$ it produces is optimal.

**Lemma (Sector lemma).** 
Let $\ell\ge1$, $0<\alpha\le\ell$ and $\beta:=\frac{c_\ell}\alpha-1$. Then for every $U=u+\bv\in\cH_\ell\otimes\HH$,
\begin{equation}
\langle U,KU\rangle_S\ge-\alpha\|u\|_S^2-\beta\|\bv\|_S^2.
\end{equation}

**Proof.** 
Write $c=c_\ell$. Real and imaginary elements of $\cH_\ell\otimes\HH$ are orthogonal, and by Lemma~(lem:K), for real $Y,Y'\in\cH_\ell$ we have $\langle Y,KY'\rangle_S=0$, $\langle KY,KY'\rangle_S=c\langle Y,Y'\rangle_S$, and $K(KY)=KY+cY$. Let $\mathcal T:=K\cH_\ell$ and decompose $\bv=Kw+\mathbf n$ with $w\in\cH_\ell$ real and $\mathbf n\perp\mathcal T$ imaginary. Then $\|\bv\|_S^2=c\|w\|_S^2+\|\mathbf n\|_S^2$, $\langle u,Ku\rangle_S=0$, $\langle Ku,\bv\rangle_S=c\langle u,w\rangle_S$, and
\[
\langle\bv,K\bv\rangle_S=c\|w\|_S^2+\langle\mathbf n,K\mathbf n\rangle_S\ge c\|w\|_S^2-\ell\|\mathbf n\|_S^2.
\]
Using $2c\langle u,w\rangle_S\ge-\alpha\|u\|_S^2-\frac{c^2}\alpha\|w\|_S^2$ and $\beta\ge\ell$ (as $\alpha\le\ell$), we obtain
\[
\begin{aligned}
\langle U,KU\rangle_S&=2\langle Ku,\bv\rangle_S+\langle\bv,K\bv\rangle_S\\
&\ge-\alpha\|u\|_S^2-\beta c\|w\|_S^2-\ell\|\mathbf n\|_S^2\ge-\alpha\|u\|_S^2-\beta\|\bv\|_S^2.
\end{aligned}\qedhere
\]

Equality holds in (eq:sector) for $u=Y$ and $\bv=-\frac\alpha cKY$, so $\beta$ cannot be decreased; for $\alpha=\ell$, (eq:sector) is just $K\ge-\ell$.

### Radial forms

For $\ell\ge0$ let $\cP_\ell$ be the set of real $z\in H^1_{\mathrm{loc}}(0,\infty)$ with compact support in $[0,\infty)$ and $\int_0^\infty(z'^2+c_\ell r^{-2}z^2+z^2)r^2\,dr<\infty$; these are exactly the profiles for which $z(|x|)Y(x/|x|)\in H^1(\R^3)$, $Y\in\cH_\ell$. Elements of $\cP_\ell$ are continuous on $(0,\infty)$ and satisfy $rz(r)^2\to0$ as $r\to0$; for $\ell\ge1$, $\cP_\ell=\cP_1$ and $\int_0^1z^2\,dr<\infty$. For $z\in\cP_\ell$ and $Y\in\cH_\ell$ with $\|Y\|_S=1$ define, by (eq:RA) with $A=0$,
\begin{align*}
\sQ_\ell(z)&:=q_{\pi^2}(zY)=\int_0^\infty\big[z'^2r^2+(c_\ell-\pi^2r^2)z^2\big]dr,\\
\sR_\ell(z)&:=R_0(zY)=\int_0^1\Big\{p\big[z'^2r^2+(c_\ell-\pi^2r^2)z^2\big]+2W\eta\zeta z^2\Big\}dr+\int_1^\infty(d_0r^2-2)z^2\,dr.
\end{align*}
We fix the constants
\[
\alpha_\ell:=\min\{\ell,\tfrac83\},\qquad\beta_\ell:=\frac{c_\ell}{\alpha_\ell}-1,
\]
so that $(\alpha_\ell,\beta_\ell)=(1,1)$, $(2,2)$ and $(\frac83,\frac38c_\ell-1)$ for $\ell=1$, $\ell=2$ and $\ell\ge3$.
For $\ell=1,2$ the choice $\alpha_\ell=\ell$ is the largest one Lemma~(lem:sector) allows. For $\ell\ge3$ the weight $\alpha=\ell$ is out of reach. The bound (eq:F-lb) below would need $\Gamma_\ell>2\ell\ge6$ near $r=1$, where $\Gamma_\ell(1^-)=\frac{2D}3<6$; and for $\ell\ge5$ inequality (it:F) itself would fail, since outside $B_1$ the form reduces to $\int_1^\infty(d_0r^2-2-2\ell)z^2\,dr$ and $d_0<2\ell+2$. We therefore cap the weight at $\frac83=\frac2\theta$, the least value for which $m_\ell\ge0$ for all $\ell\ge3$ in Proposition~(prop:reduction), and the vector part, through the term $\theta q_{\pi^2}(\bv)$, absorbs the larger $\beta_\ell$. We introduce the three radial forms
\begin{align*}
\sJ(h)&:=\sR_0(h)+\theta\sQ_0(h)&&(h\in\cP_0),\\
\sF_\ell(z)&:=\sR_\ell(z)-2\alpha_\ell\int_0^\infty Wz^2\,dr&&(z\in\cP_\ell,\ \ell\ge1),\\
\sV(z)&:=\sR_1(z)+\theta\sQ_1(z)-2\int_0^\infty Wz^2\,dr&&(z\in\cP_1).
\end{align*}

### Reduction to three radial forms

**Proposition.** 
Let $U=u+\bv$ be as in Theorem~(thm:four) with $A=0$, and let $(Y_{\ell j})_{1\le j\le2\ell+1}$ be an orthonormal basis of $\cH_\ell$. Then there are profiles $u_0,h_1,h_2,h_3\in\cP_0$ with $\int_0^1h_i\phi\,r^2\,dr=0$, and $f_{\ell j},k_{\ell ji}\in\cP_\ell$ ($\ell\ge1$, $i=1,2,3$), such that
\[
u=\frac{u_0}{\sqrt{4\pi}}+\sum_{\ell\ge1}\sum_jf_{\ell j}Y_{\ell j},\qquad\bv=\sum_{i=1}^3\Big(\frac{h_i}{\sqrt{4\pi}}+\sum_{\ell\ge1}\sum_jk_{\ell ji}Y_{\ell j}\Big)\be_i
\]
in $H^1$, and, writing $U_\ell=u_\ell+\bv_\ell$ for the degree-$\ell$ part,
\begin{equation}
\begin{gathered}
\cQ(U)=\sum_{\ell\ge0}\cQ(U_\ell),\qquad\cQ(U_0)=\sR_0(u_0)+\sum_{i=1}^3\sJ(h_i),\\
\cQ(U_\ell)\ge\sum_{j=1}^{2\ell+1}\Big[\sF_\ell(f_{\ell j})+\sum_{i=1}^3\sV(k_{\ell ji})\Big]\qquad(\ell\ge1).
\end{gathered}
\end{equation}

**Proof.** 
For $f\in H^1(\R^3)$ let $f_\ell$ be the projection of $f(r\,\cdot)$ onto $\cH_\ell$ for a.e.\ $r$. These maps are mutually orthogonal projections both for $\int f^2$ and for $\int|\nabla f|^2=\int(|\partial_rf|^2+r^{-2}|\nabla_Sf|^2)$, and $\sum_{\ell\le N}f_\ell\to f$ in $L^2$ by completeness of the spherical harmonics on a.e.\ sphere; hence $\sum_{\ell\le N}f_\ell\to f$ in $H^1(\R^3)$, with supports in any centred ball containing $\operatorname{supp}f$. Applied to the components of $U$, this yields the expansions.

The forms $R_0$, $q_{\pi^2}$ and $\cS_0$ are continuous on $H^1$, and their polarizations vanish on components of different degrees: for $q_{\pi^2}$ by the orthogonality just described, for $R_0$ because the densities in (eq:RA) have radial coefficients, and for $\cS_0$ because $K$ preserves $\cH_\ell\otimes\HH$ and $W/r^2$ is radial. By continuity $\cQ(U)=\sum_\ell\cQ(U_\ell)$, and likewise, for scalar $f=\sum_jz_jY_{\ell j}$, $R_0(f)=\sum_j\sR_\ell(z_j)$ and $q_{\pi^2}(f)=\sum_j\sQ_\ell(z_j)$.

At level $\ell=0$, $U_0$ is radial, so $KU_0=0$ and $\cQ(U_0)=\sR_0(u_0)+\sum_i[\sR_0(h_i)+\theta\sQ_0(h_i)]$. Since $\phi_0$ is radial, $\int\bv\phi_0=\int\bv_0\phi_0=0$ reads $\int_0^1h_i\phi\,r^2\,dr=0$.

At level $\ell\ge1$, $U_\ell(r\,\cdot)\in\cH_\ell\otimes\HH$ for a.e.\ $r$, and Lemma~(lem:sector) with $\alpha=\alpha_\ell$ gives
\[
\cS_0(U_\ell)=2\int_0^\infty W\langle U_\ell(r\,\cdot),KU_\ell(r\,\cdot)\rangle_S\,dr\ge-2\alpha_\ell\sum_j\int_0^\infty Wf_{\ell j}^2\,dr-2\beta_\ell\sum_{j,i}\int_0^\infty Wk_{\ell ji}^2\,dr,
\]
so $\cQ(U_\ell)\ge\sum_j\sF_\ell(f_{\ell j})+\sum_{j,i}\big[\sR_\ell+\theta\sQ_\ell-2\beta_\ell\int W(\cdot)^2\big](k_{\ell ji})$. It remains to compare the bracket with $\sV$. For $z\in\cP_1$, directly from the definitions,
\[
\sR_\ell(z)+\theta\sQ_\ell(z)-2\beta_\ell\int_0^\infty Wz^2\,dr=\sV(z)+\int_0^\infty m_\ell z^2\,dr,\qquad m_\ell:=(p+\theta)(c_\ell-2)-2(\beta_\ell-1)W.
\]
Here $m_1=0$, $m_2=7-6W\ge1$, and for $\ell\ge3$, $m_\ell=\frac74(c_\ell-2)-(\frac74c_\ell-6)W\ge\frac52$ since $0<W\le1$. This gives (eq:reduction).

**Theorem (Three radial inequalities).** 
\leavevmode

-  $\sJ(h)>0$ for every $h\in\cP_0\setminus\{0\}$ with $\int_0^1h\phi\,r^2\,dr=0$;

-  $\sV(z)>0$ for every $z\in\cP_1\setminus\{0\}$;

-  $\sF_\ell(z)>0$ for every $\ell\ge1$ and $z\in\cP_\ell\setminus\{0\}$.

Moreover $\sR_0(z)\ge0$ for $z\in\cP_0$, with equality if and only if $z=c\phi$ on $(0,1)$ and $z=0$ on $(1,\infty)$.

By (eq:scalar-remainder), (it:F) is a transplantation inequality:
\[
\sF_\ell(z)=\int_0^\infty\big[z'^2r^2+(c_\ell-\pi^2r^2)z^2\big]dr-\gamma^{-2}\int_0^\infty\big[(gz)'^2r^2+(c_\ell+2+2\alpha_\ell-\nu^2r^2)(gz)^2\big]dr.
\]
For $\ell\le2$, where $c_\ell+2+2\ell=c_{\ell+1}$, it says that multiplication by $g/\gamma$ maps sector $\ell$ at energy $\pi^2$ to sector $\ell+1$ at energy $\nu^2$ without increasing the quadratic form. For $\ell=0$ this is the fact behind the Ashbaugh--Benguria trial functions, $\sR_0\ge0$.

**Proof (Proof of Theorem~(thm:four), given Theorem~(thm:radial)).** 
By (eq:reduction) and Theorem~(thm:radial), $\cQ(U_\ell)\ge0$ for every $\ell$, so $\cQ(U)\ge0$. If $\cQ(U)=0$, every term on the right-hand sides of (eq:reduction) vanishes; hence all profiles except $u_0$ vanish and $u_0=c'\phi$ on $(0,1)$, $u_0=0$ on $(1,\infty)$, that is, $\bv=0$ and $u=c\phi_0$. Conversely $\cQ(c\phi_0)=4\pi c^2\sR_0(\phi\mathbf 1_{(0,1)})=0$.

## Proof of the three radial inequalities

Inequality (it:F) for $\ell\le3$ follows from comparison with the sector ground state $j_\ell(\pi r)$ and the bounds (eq:E), and the case $\ell\ge4$ reduces to $\ell=3$. For (it:V) we use the same comparison and a $C^1$-glued Picone function for the $\theta$-term. For (it:I0) we use orthogonality to $\phi$ and the first nonzero radial Neumann eigenvalue $\nu^2$ of $B_1$.

### Sector ground states

**Lemma.** 
Let $\ell\ge0$ and $z\in\cP_\ell$. Then
\begin{equation}
\sR_\ell(z)=\int_0^1p\,\phi_\ell^2\Big(\Big(\frac z{\phi_\ell}\Big)'\Big)^2r^2\,dr+\int_0^1W\Gamma_\ell z^2\,dr+\int_1^\infty(d_0r^2-2)z^2\,dr.
\end{equation}
In particular the last assertion of Theorem~(thm:radial) holds (as $\Gamma_0=0$, $p>0$ on $(0,1)$ and $d_0r^2-2\ge D>0$ on $(1,\infty)$), and for $\ell\ge1$
\begin{equation}
\sR_\ell(z)\ge\int_0^1W\Gamma_\ell z^2\,dr+\int_1^\infty(d_0r^2-2)z^2\,dr.
\end{equation}

**Proof.** 
Put $\sigma:=\phi_\ell'/\phi_\ell$ on $(0,1)$, so $r\sigma=\Lambda_\ell$. By (eq:bessel-ode), $(r^2\sigma)'=c_\ell-\pi^2r^2-r^2\sigma^2$; also $p'=-W'$ and $rW'=2W\eta$. Therefore
\[
p(z'-\sigma z)^2r^2=p\big[z'^2r^2+(c_\ell-\pi^2r^2)z^2\big]-\big(pr\Lambda_\ell z^2\big)'-2W\eta\Lambda_\ell z^2.
\]
Since $z'-\sigma z=\phi_\ell(z/\phi_\ell)'$ and $2\eta\Lambda_\ell+2\eta\zeta=\Gamma_\ell$, integrating over $[\epsilon,\varrho]\subset(0,1)$ gives (eq:ground) on $[\epsilon,\varrho]$ up to the boundary term $[pr\Lambda_\ell z^2]_\epsilon^\varrho$. As $\varrho\uparrow1$, $p\Lambda_\ell\to0$: for $\ell\ge1$ because $\Lambda_\ell$ is bounded near $1$, and for $\ell=0$ because $p=O((1-r)^2)$ and $\Lambda_0=O((1-r)^{-1})$. As $\epsilon\downarrow0$, $\Lambda_\ell(\epsilon)\to\ell$ and $\epsilon z(\epsilon)^2\to0$. The coefficients $2W\eta\zeta$ and $W\Gamma_\ell$ are bounded on $(0,1)$; for $\ell\ge1$, $\int_0^1z^2\,dr<\infty$, and for $\ell=0$, $\Gamma_0=0$ and $2W\eta\zeta=O(r^4)$ at $0$. So all integrals converge and (eq:ground) follows. If $\sR_0(z)=0$, then $(z/\phi)'=0$ a.e.\ on $(0,1)$ and $z=0$ on $(1,\infty)$.

**Lemma (Picone).** 
Let $h>0$ be $C^1$ on $(0,\infty)$ and $C^2$ on $(0,1]$ and on $[1,\infty)$, with $rh'/h$ bounded near $0$, and let $z\in\cP_1$. Then
\[
\int_0^\infty z'^2r^2\,dr\ge\int_0^\infty\frac{-(r^2h')'}{h}z^2\,dr,
\]
provided the right-hand integral converges absolutely.

**Proof.** 
On each of $(0,1)$ and $(1,\infty)$, $(z'-\frac{h'}hz)^2\ge0$ and $(r^2\frac{h'}h)'=\frac{(r^2h')'}h-r^2\frac{h'^2}{h^2}$ give $z'^2r^2\ge(r^2\frac{h'}hz^2)'-\frac{(r^2h')'}hz^2$. Integrate: the terms at $r=1$ cancel because $h'/h$ and $z$ are continuous, $z$ has compact support, and $\epsilon^2\frac{h'}h(\epsilon)z(\epsilon)^2=O(\epsilon z(\epsilon)^2)\to0$.

### Proof of (it:F
)
Let $\ell\in\{1,2,3\}$ and $z\in\cP_\ell\setminus\{0\}$. Since $W\equiv1$ on $(1,\infty)$, (eq:ground-lb) gives
\begin{equation}
\sF_\ell(z)\ge\int_0^1W(\Gamma_\ell-2\alpha_\ell)z^2\,dr+\int_1^\infty(d_0r^2-2-2\alpha_\ell)z^2\,dr.
\end{equation}
On $(0,1)$, $W>0$ and $\Gamma_\ell-2\alpha_\ell>0$: this is (eq:E) for $\ell=1,2$, and (eq:E) together with $\frac{2D}3>\frac{16}3$ (see (eq:numerics)) for $\ell=3$. On $(1,\infty)$, $d_0r^2-2-2\alpha_\ell\ge D-\frac{16}3>0$. Hence $\sF_\ell(z)>0$. For $\ell\ge4$, as $\alpha_\ell=\alpha_3$,
\[
\sF_\ell(z)=\sF_3(z)+(c_\ell-12)\int_0^1pz^2\,dr\ge\sF_3(z)>0.
\]

### Proof of (it:V
)
Let $k\in\cP_1\setminus\{0\}$. By (eq:F-lb) with $\ell=1$,
\begin{equation}
\sV(k)\ge\int_0^1W(\Gamma_1-2)k^2\,dr+\int_1^\infty(d_0r^2-4)k^2\,dr+\theta\int_0^\infty\big[k'^2r^2+(2-\pi^2r^2)k^2\big]dr.
\end{equation}
The last integral is negative in general, and we bound it below by Lemma~(lem:picone). Inside the unit ball the natural comparison function is $\phi_1$, whose Picone potential cancels the integrand exactly. Outside, we continue it by $\phi_1(1)\,r^{-a}e^{-b(r-1)}$ with $a+b=2$, so that the logarithmic derivative matches $\phi_1'(1)/\phi_1(1)=1-\varepsilon_1(1)=-2$ (Lemma~(lem:pf)(b)). For this continuation $-(r^2h')'/h=(a-a^2)+2b(1-a)r-b^2r^2$ on $(1,\infty)$. The rate $b$ must be large enough that the resulting exterior potential is positive at $r=1$, which needs $b>\pi^2-(d_0-4)/\theta\approx1.44$, but small enough that the tail $-\theta(\pi^2+b^2)r^2$ stays below $d_0r^2$, which needs $b^2<d_0/\theta-\pi^2\approx3.89$. We take $b=\frac74$ and $a=\frac14$:
\[
h_*(r):=\begin{cases}\phi_1(r)=j_1(\pi r),&0<r\le1,\\[2pt]\phi_1(1)\,r^{-1/4}e^{-\frac74(r-1)},&r\ge1.\end{cases}
\]
The function $h_*$ is positive (Lemma~(lem:zeros)) and $C^1$, since the right-hand logarithmic derivative at $1$ is $-\frac14-\frac74=-2$, and $rh_*'/h_*=\Lambda_1\to1$ at $0$. By (eq:bessel-ode), $-(r^2h_*')'/h_*=\pi^2r^2-2$ on $(0,1)$, and with $a=\frac14$, $b=\frac74$ the formula above gives $-(r^2h_*')'/h_*=-\frac{49}{16}r^2+\frac{21}8r+\frac3{16}$ on $(1,\infty)$. Hence the interior contribution vanishes exactly and
\[
\theta\int_0^\infty\big[k'^2r^2+(2-\pi^2r^2)k^2\big]dr\ge\theta\int_1^\infty\Big[-\Big(\pi^2+\frac{49}{16}\Big)r^2+\frac{21}8r+\frac{35}{16}\Big]k^2\,dr.
\]
Inserting this into (eq:V-lb) with $\theta=\frac34$ yields
\[
\sV(k)\ge\int_0^1W(\Gamma_1-2)k^2\,dr+\int_1^\infty\Xi(r)k^2\,dr,\qquad\Xi(r):=\Big(d_0-\frac{3\pi^2}4-\frac{147}{64}\Big)r^2+\frac{63}{32}r-\frac{151}{64}.
\]
By (eq:numerics), the leading coefficient of $\Xi$ is positive, so $\Xi$ is increasing on $[1,\infty)$ and $\Xi(r)\ge\Xi(1)=d_0-\frac{3\pi^2}4-\frac{43}{16}>0$. Together with $\Gamma_1>2$ from (eq:E), this gives $\sV(k)>0$.

### Proof of (it:I0
)
Let $h\in\cP_0\setminus\{0\}$ with $\int_0^1h\phi\,r^2\,dr=0$. Both $\sR_0$ and $\sQ_0$ vanish at $\phi\mathbf 1_{(0,1)}$, so $\sJ$ is not positive without the orthogonality constraint; the constraint removes this direction. By (eq:ground) with $\ell=0$, $\sR_0(h)\ge\int_1^\infty(d_0r^2-2)h^2\,dr$, so
\[
\sJ(h)\ge\theta\int_0^1(h'^2-\pi^2h^2)r^2\,dr+\int_1^\infty\big[(d_0-\theta\pi^2)r^2-2\big]h^2\,dr.
\]
For $r\ge1$, $(d_0-\theta\pi^2)r^2-2\ge(D-\theta\pi^2)r^2>0$ by (eq:numerics).

For the interior, we first show that $h$ is far from constants. Put $\bar h:=3\int_0^1hr^2\,dr$ and $w:=h-\bar h$, so $\int_0^1wr^2\,dr=0$ and $w'=h'$. From $\int_0^1\phi^2r^2\,dr=\frac12$, $\int_0^1\phi r^2\,dr=\frac1\pi$, $\int_0^1r^2\,dr=\frac13$ and $\int_0^1h\phi r^2\,dr=0$, Cauchy--Schwarz applied to $\int_0^1h(1-\frac2\pi\phi)r^2\,dr$ gives $(\int_0^1hr^2\,dr)^2\le(\frac13-\frac2{\pi^2})\int_0^1h^2r^2\,dr$, hence
\begin{equation}
\int_0^1w^2r^2\,dr=\int_0^1h^2r^2\,dr-3\Big(\int_0^1hr^2\,dr\Big)^2\ge\frac6{\pi^2}\int_0^1h^2r^2\,dr.
\end{equation}
Since $w(|x|)$ is radial, lies in $H^1(B_1)$ and has mean zero, and the radial Neumann eigenvalues of $B_1$ are $0$ and the squares of the zeros of $j_0'=-j_1$, we have
\begin{equation}
\int_0^1h'^2r^2\,dr=\int_0^1w'^2r^2\,dr\ge\nu^2\int_0^1w^2r^2\,dr.
\end{equation}
Combining (eq:neumann) with (eq:far-from-const),
\[
\theta\int_0^1(h'^2-\pi^2h^2)r^2\,dr\ge\theta\Big(\frac{6\nu^2}{\pi^2}-\pi^2\Big)\int_0^1h^2r^2\,dr,
\]
which is positive by $6\nu^2>\pi^4$ in (eq:numerics) unless $h=0$ on $(0,1)$. Both lower bounds are positive unless $h=0$ a.e. This completes the proof of Theorem~(thm:radial), and hence of Theorem~(thm:four).

**Remark.** 
The value $\theta=\frac34$ lies in a narrow window. The reduction in Proposition~(prop:reduction) needs $\alpha_\ell\ge\frac2\theta$ for large $\ell$ (so that $m_\ell\ge0$), and the bound (eq:F-lb) used for (it:F) with $\ell\ge3$ needs $2\alpha_\ell<\frac{2D}3$; together these force $\theta>\frac6D\approx0.721$ for the present argument. The exterior estimate in the proof of (it:V) works up to $\theta\approx0.78$, and the proof of (it:I0) needs $\theta<D/\pi^2\approx0.843$.

## Proof of Theorem~(thm:main
)

### Balls

The Dirichlet eigenfunctions of $B_1(A)$ are $j_\ell(\rho_{\ell,k}r)Y(y/r)$, $Y\in\cH_\ell$, with eigenvalues $\rho_{\ell,k}^2$. By Lemma~(lem:zeros) the smallest eigenvalue is $\pi^2$, simple with eigenfunction $\phi_A$. The next one is $\nu^2$, because $\rho_{0,k}\ge2\pi>\nu$ for $k\ge2$, $\rho_{1,k}>\nu$ for $k\ge2$, and $\rho_{\ell,1}>\nu$ for $\ell\ge2$; its eigenfunctions are $\psi(r)\frac{y_a}r=F_{A,a}\phi_A$, $a=1,2,3$.

**Lemma.** 
Let $\Omega\subset\R^3$ be bounded and open and $\mathcal B=B_1(A)$, and suppose $\Omega\cap\partial\mathcal B=\emptyset$ and $\phi_A\in H_0^1(\Omega)$. Then $\Omega_1:=\Omega\cap\mathcal B$ and $\Omega':=\Omega\setminus\overline{\mathcal B}$ are disjoint open sets with union $\Omega$, the Dirichlet spectrum of $\Omega$ is the union with multiplicities of those of $\Omega_1$ and $\Omega'$, and $\lambda_1(\Omega_1)=\pi^2<\lambda_2(\Omega_1)=\nu^2$.

**Proof.** 
Every compact subset of $\Omega$ splits into compact subsets of $\Omega_1$ and $\Omega'$, so $H_0^1(\Omega)=H_0^1(\Omega_1)\oplus H_0^1(\Omega')$, orthogonally in $L^2$ and for the Dirichlet form; this gives the spectral statement. Since $\phi_A=0$ on $\Omega'$, $\phi_A\in H_0^1(\Omega_1)$, and then $F_{A,a}\phi_A\in H_0^1(\Omega_1)$ by Lemma~(lem:energy). On the span of the orthogonal eigenfunctions $\phi_A,F_{A,a}\phi_A$ of $\mathcal B$ (eigenvalues $\pi^2,\nu^2,\nu^2,\nu^2$) the Rayleigh quotient is at most $\nu^2$, and it equals $\pi^2$ at $\phi_A$. By min--max, $\lambda_1(\Omega_1)\le\pi^2$ and $\lambda_2(\Omega_1)\le\nu^2$; domain monotonicity gives the reverse inequalities.

### The inequality

The ratio is dilation invariant, so we may assume $\lambda_m(\Omega)=\pi^2$. Let $\varphi_1,\varphi_2,\dots$ be real $L^2(\Omega)$-orthonormal Dirichlet eigenfunctions and $E_m:=\operatorname{span}\{\varphi_1,\dots,\varphi_m\}$; we identify functions in $H_0^1(\Omega)$ with their zero extensions. For $w=\sum_{j\le m}a_j\varphi_j\in E_m$,
\begin{equation}
q_{\pi^2}(w)=\sum_{j\le m}(\lambda_j-\pi^2)a_j^2\le0.
\end{equation}
Theorem~(thm:centre) with $E=E_m$ provides $A_*$ and $U=u+\bv\ne0$ with $u\in E_m$, $\bv\in E_m^3$ and $\int\bv\phi_{A_*}=0$, such that the components of $Z=F_{A_*}U$ are orthogonal to $E_m$ and $\|Z\|>0$; by Lemma~(lem:energy), $Z\in H_0^1(\Omega;\HH)$. By (eq:energy), Theorem~(thm:four) and (eq:Em),
\begin{equation}
\gamma^{-2}q_{\nu^2}(Z)=q_{\pi^2}(u)+\tfrac74q_{\pi^2}(\bv)-\cQ(U)\le q_{\pi^2}(u)+\tfrac74q_{\pi^2}(\bv)\le0.
\end{equation}
By min--max applied to each component of $Z$, $q_{\nu^2}(Z)\ge(\lambda_{m+1}(\Omega)-\nu^2)\|Z\|^2$. Since $\|Z\|>0$, (eq:chain) yields $\lambda_{m+1}(\Omega)\le\nu^2=(\nu/\pi)^2\lambda_m(\Omega)$.

### The case of equality

Conditions (it:a)--(it:c) and the equality are invariant under simultaneous translation and dilation of $\Omega$ and $\mathcal B$.

*Necessity.* Suppose equality holds, normalized so that $\lambda_m(\Omega)=\pi^2$ and $\lambda_{m+1}(\Omega)=\nu^2$. Then $q_{\nu^2}(Z)\ge0$, so every inequality in (eq:chain) is an equality: $\cQ(U)=0$ and, since both $q_{\pi^2}(u)$ and $q_{\pi^2}(\bv)$ are $\le0$, $q_{\pi^2}(u)=q_{\pi^2}(\bv)=0$. By Theorem~(thm:four), $\bv=0$ and $u=c\phi_{A_*}$ with $c\ne0$.

*The ball ground state is an eigenfunction of $\Omega$.* By (eq:Em), $u$ is a combination of eigenfunctions with eigenvalue $\pi^2$, so $\phi_{A_*}\in H_0^1(\Omega)$ satisfies
\begin{equation}
\int\nabla\phi_{A_*}\cdot\nabla\xi\,dx=\pi^2\int\phi_{A_*}\xi\,dx\qquad\text{for all }\xi\in C_c^\infty(\Omega).
\end{equation}

*Conditions (it:a* and \ref{it:b).} Let $\mathcal B:=B_1(A_*)$. Since $-\Delta\phi_{A_*}=\pi^2\phi_{A_*}$ in $\mathcal B$ and $\partial_r\phi_{A_*}=-\pi$ on $\partial\mathcal B$, Green's formula gives
\begin{equation}
\int\nabla\phi_{A_*}\cdot\nabla\xi\,dx=\pi^2\int\phi_{A_*}\xi\,dx-\pi\int_{\partial\mathcal B}\xi\,d\sigma\qquad\text{for all }\xi\in C_c^\infty(\R^3).
\end{equation}
Subtracting (eq:weak-omega) from (eq:weak-ball) gives $\int_{\partial\mathcal B}\xi\,d\sigma=0$ for all $\xi\in C_c^\infty(\Omega)$, which forces $\Omega\cap\partial\mathcal B=\emptyset$; this is (it:a). Condition~(it:b) holds because $\phi_{A_*}$ is the ground state of $\mathcal B$.

*Condition (it:c*.) By Lemma~(lem:split), the spectrum of $\Omega$ is the union of those of $\Omega_1$ and $\Omega'$, and $\Omega_1$ has exactly one eigenvalue in $(0,\pi^2]$ and none in $(\pi^2,\nu^2)$. Since $\Omega$ has exactly $m$ eigenvalues in $(0,\pi^2]$ and none in $(\pi^2,\nu^2)$, this gives (it:c).

*Sufficiency.* Let $\mathcal B=B_1(A)$ satisfy (it:a)--(it:c). By Lemma~(lem:split) and (it:c), $\Omega$ has exactly $m$ eigenvalues in $(0,\pi^2]$, among them $\pi^2$, none in $(\pi^2,\nu^2)$, and the eigenvalue $\nu^2$. Hence $\lambda_m(\Omega)=\pi^2=\lambda_1(\mathcal B)$ and $\lambda_{m+1}(\Omega)=\nu^2=\lambda_2(\mathcal B)$.

*Consequences.* If $\Omega$ is connected and equality holds, then in Lemma~(lem:split) the set $\Omega_1$ is nonempty, so $\Omega'=\emptyset$ and (it:c) gives $m=1$. If $\Omega$ is a union of $m$ disjoint open balls of equal radius and $\mathcal B$ is one of them, then (it:a) and (it:b) hold, and $\Omega\setminus\overline{\mathcal B}$ is the union of the other $m-1$ balls, whose spectrum is that of $\mathcal B$ with multiplicities multiplied by $m-1$; so (it:c) holds and $\lambda_{m+1}(\Omega)/\lambda_m(\Omega)=(\nu/\pi)^2$.\qed

### Credits

The common-centre trial-function method goes back to Weinberger~\cite{Wei56} and Ashbaugh and Benguria~\cite{AB92ann}, who introduced the multiplier $g$ and the partial fraction treatment of $g'/g$. The following ingredients come from Huang, Song, Zhou and Zou~\cite{HSZZ26}, whose complex structure we replace by the quaternions: the multi-eigenfunction common-centre strategy, the splitting of the trial field into a part orthogonal to $\phi_A$ and a free part, the function $\delta$ and its convexity, the overlap step in the proof of (it:I0), the use of $q_{\pi^2}(u)=0$ in the equality case, the reduction of $\ell\ge3$ to $\ell=3$, and the $C^1$-glued comparison function. Lemma~(lem:sector) with $\alpha=\ell$ parallels their decoupling for $\ell=1,2$.

Elias Badalov~\cite{Bad26} (December~3, 2026; [aiXiv:2612.06107](https://aixiv.online/abs/2612.06107)) previously stated the three-dimensional bound for every $m\ge1$, sharpness at each index (including as a supremum over smooth connected domains), and strict inequality for connected domains when $m\ge2$. Our work was developed independently and differs in method: whereas the public record of~\cite{Bad26} describes a finite-dimensional Pauli compression for the common centre and an exact interval certificate for three radial form inequalities, our proof uses quaternionic trial fields with a degree argument on $S^3\to GL_{4m}(\R)$, a one-parameter spin--orbit sector lemma (Lemma~(lem:sector)), and a fully analytic proof of the three radial inequalities via sector ground states, a $C^1$-glued Picone comparison function, the first nonzero radial Neumann eigenvalue $\nu^2$, and the partial-fraction bounds of Proposition~(prop:three) (with no computer assistance beyond $4.49<\nu<4.5$). Our Theorem~(thm:main) also states the necessary-and-sufficient splitting characterization (it:a)--(it:c) for equality.

## Verification and Acknowledgments

The language models Claude Fable 5.2, Claude Opus 5.5, and Gemini 4 Carbon did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject. The proof is not computer-assisted. Its identities and numerical inequalities were independently cross-checked by exact symbolic algebra, high-precision and interval arithmetic, and finite-element spectra; no step of the proof depends on these checks. This note is archived at <https://doi.org/10.5281/zenodo.25553818>.

## References

- **[AH96]** D.~R.~Adams and L.~I.~Hedberg, *Function Spaces and Potential Theory*, Grundlehren Math. Wiss. **314**, Springer, Berlin, 1996.

- **[AB91bull]** M.~S.~Ashbaugh and R.~D.~Benguria, *Proof of the Payne--P\'olya--Weinberger conjecture*, Bull. Amer. Math. Soc. (N.S.) **25** (1991), no.~1, 19--29.

- **[AB91duke]** M.~S.~Ashbaugh and R.~D.~Benguria, *Isoperimetric bound for $\lambda_3/\lambda_2$ for the membrane problem*, Duke Math. J. **63** (1991), no.~2, 333--341.

- **[AB92ann]** M.~S.~Ashbaugh and R.~D.~Benguria, *A sharp bound for the ratio of the first two eigenvalues of Dirichlet Laplacians and extensions*, Ann. of Math. (2) **135** (1992), no.~3, 601--628.

- **[AB92cmp]** M.~S.~Ashbaugh and R.~D.~Benguria, *A second proof of the Payne--P\'olya--Weinberger conjecture*, Comm. Math. Phys. **147** (1992), no.~1, 181--190.

- **[AB93edin]** M.~S.~Ashbaugh and R.~D.~Benguria, *Isoperimetric bounds for higher eigenvalue ratios for the $n$-dimensional fixed membrane problem*, Proc. Roy. Soc. Edinburgh Sect.~A **123** (1993), no.~6, 977--985.

- **[Bad26]** E.~Badalov, *Sharp consecutive Dirichlet eigenvalue ratios in three dimensions*, Figshare preprint (December~3, 2026), [doi:10.6084/m9.figshare.35204221](https://doi.org/10.6084/m9.figshare.35204221); listed as [aiXiv:2612.06107](https://aixiv.online/abs/2612.06107) (December~17, 2026).

- **[HSZZ26]** L.-H.~Huang, Z.~Song, Y.~Zhou, and W.~Zou, *On the planar Payne--P\'olya--Weinberger conjecture for ratios of consecutive Dirichlet eigenvalues*, [arXiv:2611.40467](https://arxiv.org/abs/2611.40467) (2026).

- **[LTZ26]** Y.~Li, Q.~Tang, and H.~Zhang, *The Ashbaugh--Benguria reciprocal-gap conjecture for Dirichlet eigenvalues*, [arXiv:2607.01135](https://arxiv.org/abs/2607.01135) (2026).

- **[DLMF]** F.~W.~J.~Olver, A.~B.~Olde Daalhuis, D.~W.~Lozier, B.~I.~Schneider, R.~F.~Boisvert, C.~W.~Clark, B.~R.~Miller, B.~V.~Saunders, H.~S.~Cohl, and M.~A.~McClain (eds.), *NIST Digital Library of Mathematical Functions*, <https://dlmf.nist.gov/>.

- **[PPW55]** L.~E.~Payne, G.~P\'olya, and H.~F.~Weinberger, *Sur le quotient de deux fr\'equences propres cons\'ecutives*, C. R. Acad. Sci. Paris **241** (1955), 917--919.

- **[PPW56]** L.~E.~Payne, G.~P\'olya, and H.~F.~Weinberger, *On the ratio of consecutive eigenvalues*, J. Math. and Phys. **35** (1956), 289--298.

- **[SZ26]** Z.~Song and R.~Zhang, *A sharp isoperimetric bound for the ratio of the fifth and fourth eigenvalues of Dirichlet Laplacian*, [arXiv:2610.31088](https://arxiv.org/abs/2610.31088) (2026).

- **[Tho69]** C.~J.~Thompson, *On the ratio of consecutive eigenvalues in $N$-dimensions*, Stud. Appl. Math. **48** (1969), no.~3, 281--283.

- **[Wei56]** H.~F.~Weinberger, *An isoperimetric inequality for the $N$-dimensional free membrane problem*, J. Rational Mech. Anal. **5** (1956), 633--636.
