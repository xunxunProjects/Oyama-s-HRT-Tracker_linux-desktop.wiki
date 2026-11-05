# Pharmacokinetic Core Formulas

This page is the single, authoritative reference for the **pharmacokinetic (PK)
core formulas** used by Oyama's HRT Tracker. It is intentionally a *formula*
page: every quantity below is written as mathematics, with the C99 source
(`core/src/pk.c`) and the TypeScript reference (`logic.ts`) cited so the
implementation can be checked against it.

> **Medical disclaimer.** These are model formulas for a simplified,
> locally-run pharmacokinetic approximation. They are **not** clinical
> pharmacology references, they are **not** validated against individual
> patients, and they must not be used to make dosing decisions. See
> [Support](Support) and [FAQ](FAQ).

> **Corrections welcome.** If you believe a formula here is wrong, incomplete,
> or inconsistent with `core/src/pk.c`, please open a GitHub issue rather than
> editing the wiki directly:
>
> - [Open a PK formula correction issue](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/issues/new?labels=pk-formula&title=PK+formula+correction%3A+&body=Page%3A+Pharmacokinetic-Core-Formulas%0A%0AFormula+or+section%3A+%0A%0AWhat+is+wrong%3A+%0A%0ASuggested+correction%3A+%0A%0ASource+reference+%28file%2Fline%29%3A+)
> - Label: `pk-formula` · Template: [PK formula correction](https://github.com/xunxunProjects/Oyama-s-HRT-Tracker_linux-desktop/blob/main/.github/ISSUE_TEMPLATE/pk_formula_correction.yml)
>
> Wiki edits are not the review path; the C99 core (`core/`) is the source of
> truth and changes land there first.

---

## 0. Notation

- $t, \tau$ : time in hours. $\tau = t - t_{\text{dose}}$ is time since a dose.
- $D$ : dose in **mg of the logged compound** (ester or CPA), never
  estradiol-equivalent. Molecular-weight conversion happens inside $F$.
- $F$ : bioavailability (dimensionless), already multiplied by the
  molecular-weight factor $M_{\mathrm{E2}}/M_{\text{ester}}$ (or $M_{\mathrm{T}}/M_{\text{ester}}$
  for testosterone esters). $F = 1$ for unesterified E2/CPA/T.
- $k_1, k_{1,\text{slow}}$ : absorption rate constants (h$^{-1}$).
- $k_2, k_{2,\text{slow}}$ : hydrolysis / intermediate-pool rate constants (h$^{-1}$);
  $k_2 = 0$ switches a depot to the two-compartment form.
- $k_3$ : clearance rate constant of the central compartment (h$^{-1}$).
- $V_d$ : apparent volume of distribution (mL), $V_d = v_d \cdot W$ with
  body weight $W$ (kg) and $v_d$ (L·kg$^{-1}$).
- $\operatorname{amount}(t)$ : mass in the central compartment (mg).
- Concentration conversion factors are given in §6.

Molecular-weight factors (E2 = 272.38, T = 288.42):

| Ester | EB | EV | EC | EN | EU | TC | TE | TU |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| $M_{\mathrm{E2}}/M$ or $M_{\mathrm{T}}/M$ | 0.7235 | 0.7640 | 0.6868 | 0.7083 | 0.6181 | 0.6990 | 0.7200 | 0.6315 |

Unesterified E2, T and CPA use factor $1.0$.

---

## 1. Numerical kernels

The model never integrates differential equations at runtime; every route is an
analytical closed form built from two divided-difference kernels.

### 1.1 First-order kernel `exp_div_diff1`

$$
\operatorname{edd}_1(x,y,\tau) =
\begin{cases}
\dfrac{e^{-x\tau}-e^{-y\tau}}{x-y}, & z = \dfrac{|x-y|\tau}{2} > 1 \\[6pt]
-\tau\,e^{-(x+y)\tau/2}\,\dfrac{\sinh z}{z},\quad z=\dfrac{|x-y|\tau}{2}, & z \le 1
\end{cases}
$$

In code (`exp_div_diff1`) the branch is `z > 1.0` (i.e. $|x-y|\tau/2 > 1$)
for the direct form and a Taylor/sinh series for the near-degenerate case, with
the exact limit $\operatorname{edd}_1(x,x,\tau) = -\tau e^{-x\tau}$ handled by
the series. The kernel is symmetric in $x,y$.

### 1.2 Second-order kernel `exp_div_diff2`

$$
\operatorname{edd}_2(a,b,c,\tau) =
\begin{cases}
\dfrac{\operatorname{edd}_1(b,c,\tau)-\operatorname{edd}_1(a,b,\tau)}{c-a}, & (c-a)\tau \ge 0.5 \\[6pt]
\tau^2 e^{-\bar r \tau}\sum_{j=1}^{19}\dfrac{h_j}{(j+2)!}, & \text{otherwise}
\end{cases}
$$

with $\bar r=(a+b+c)/3$ and the Horner-like accumulation $h_1=(\bar r-a)\tau$,
$h_{j+1}=h_j+(\bar r-\text{next})\tau\cdot h_j$ over the sorted rates. Rates
are sorted ascending before evaluation so the degenerate branch is stable.

### 1.3 Two-compartment (Bateman) amount

$$
A_2(\tau; D,F,k_a,k_e) = -D\,F\,k_a\,\operatorname{edd}_1(k_a,k_e,\tau)
= D\,F\,k_a\,\frac{e^{-k_e\tau}-e^{-k_a\tau}}{k_a-k_e}
$$

with the $k_a=k_e$ limit $D F k_a\,\tau\,e^{-k_a\tau}$.

Code: `analytic2c`. Returns $0$ if $k_a \le 0$ or $D \le 0$.

### 1.4 Three-compartment amount

$$
A_3(\tau; D,F,k_1,k_2,k_3) = D\,F\,k_1\,k_2\,\operatorname{edd}_2(k_1,k_2,k_3,\tau)
$$

Code: `analytic3c`. Returns $0$ if $k_1 \le 0$ or $D \le 0$. When $k_2 = 0$
the route falls back to $A_2$ with $k_a=k_1$.

This is the shared kernel for: injection (ester hydrolysis $k_2$), oral E2
(E1-pool step $k_2 = \ln 2/14.36$), sublingual slow branch, and the
swallowed (oral) branch of sublingual dosing.

---

## 2. Route models

Let $D$ be the logged dose (mg of compound), $F$ the bioavailability from
§0/§7, and $\tau = t - t_{\text{dose}} \ge 0$ (otherwise $0$).

### 2.1 Injection (EB/EV/EC/EN/EU, and T esters)

Two parallel depots, fast and slow, each a three-compartment hydrolysis chain:

$$
A_{\text{inj}}(\tau) =
A_3\!\left(\tau,\; D\,f,\; F,\; k_{1,\text{fast}},\; k_2,\; k_3\right)
+
A_3\!\left(\tau,\; D(1-f),\; F,\; k_{1,\text{slow}},\; k_2,\; k_3\right)
$$

with $f = \texttt{frac\_fast}$, and $k_2=0$ reducing each term to $A_2$.
For unesterified E2 injection, $f=1$, $k_{1,\text{fast}}=0.5$, $k_2=0$.

Default parameters (E2 esters):

| Ester | $f$ | $k_{1,\text{fast}}$ | $k_{1,\text{slow}}$ | $k_2$ |
|---|---:|---:|---:|---:|
| EB | 0.90 | 0.144 | 0.114 | 0.090 |
| EV | 0.40 | 0.0216 | 0.0138 | 0.070 |
| EC | 0.2292 | 0.00504 | 0.00451 | 0.045 |
| EN | 0.05 | 0.001 | 0.005 | 0.015 |
| EU | 0.08 | 0.006 | 0.0022 | 0.012 |
| E2 | 1.00 | 0.500 | — | 0 |

Testosterone esters (TC/TE/TU) use $f, k_{1,\text{fast}}, k_{1,\text{slow}}, k_2$
from §7 and $k_3 = k_{\text{clear,T,inj}}$; unesterified T injection contributes
$0$ (no model).

### 2.2 Gel

Single-compartment absorption:

$$
A_{\text{gel}}(\tau) = A_2(\tau; D, F, 0.0193, k_3) \quad (\text{E2})
$$
$$
A_{\text{gel,T}}(\tau) = A_2(\tau; D, F, 0.05, k_3) \quad (\text{T})
$$

### 2.3 Oral E2

Absorption into an estrone pool, then clearance:

$$
A_{\text{oral,E2}}(\tau) = A_3(\tau; D, F, k_a, k_{\text{E1}}, k_3),
\quad k_a = \begin{cases}0.05 & \text{EV}\\0.32 & \text{otherwise}\end{cases},
\quad k_{\text{E1}} = \begin{cases}0 & \text{EV}\\ \ln2/14.36 & \text{otherwise}\end{cases}
$$

with $F = \texttt{e2\_oral\_bio}\cdot (M_{\mathrm{E2}}/M_{\text{ester}})$.

### 2.4 Oral CPA (two parallel disposition phases)

$$
A_{\text{CPA}}(\tau) =
A_2(\tau; D, F_1, k_a, \alpha)
+
A_2(\tau; D, F_2, k_a, \beta)
$$

$$
k_a = 0.5,\quad \alpha = 0.25,\quad \beta = \ln2/43.9,\quad
F_1 = 0.88\cdot 5.2786,\quad F_2 = 0.88\cdot w_{\text{slow}}
$$

$$
w_{\text{slow}} = \left(\frac{14}{0.0035\cdot 60} - \frac{5.2786}{0.25}\right)\beta
$$

CPA is cleared with $\beta$ ($t_{1/2}\approx 43.9$ h) and has its own
$V_d = 14.0\;\text{L/kg}$.

### 2.5 Sublingual (dual pathway)

Mucosal fraction $\theta \in [0,1]$ from hold time; swallowed fraction $1-\theta$:

$$
A_{\text{sl}}(\tau) = A_{\text{fast}}(\tau) + A_{\text{slow}}(\tau)
$$

Fast (mucosal) branch:

$$
A_{\text{fast}}(\tau) = A_3(\tau; D\theta, F_{\text{fast}}, 1.8, k_2, k_3)
\quad\text{or}\quad
A_2(\tau; D\theta, F_{\text{fast}}, 1.8, k_3)
$$

Slow (swallowed) branch:

$$
A_{\text{slow}}(\tau) = A_3(\tau; D(1-\theta), F_{\text{slow}}, k_{a,\text{slow}}, k_{2,\text{slow}}, k_3)
\quad\text{or}\quad
A_2(\cdots)
$$

with $F_{\text{fast}} = M_{\mathrm{E2}}/M$, $F_{\text{slow}} = \texttt{e2\_oral\_bio}\cdot M_{\mathrm{E2}}/M$,
$k_{a,\text{slow}} = 0.05$ (EV) or $0.32$, $k_{2,\text{slow}} = 0$ (EV) or
$\ln2/14.36$, and $k_2$ from the injection table (EV $0.07$, EC $0.045$, …,
E2 $0$). Branches use $A_3$ iff the corresponding $k_2 > 0$.

$\theta$ interpolation across hold times $2,5,10,15$ min uses the tier values
`e2_sl_quick/casual/standard/strict`; holds $>15$ min extrapolate via
`sl_theta_past_tiers`.

### 2.6 Transdermal patch

Zero-order input during wear, then first-order decay:

$$
A_{\text{patch}}(\tau) =
\begin{cases}
\dfrac{r}{k_3}\left(1-e^{-k_3\tau}\right), & \tau \le w \\[6pt]
\dfrac{r}{k_3}\left(1-e^{-k_3 w}\right)e^{-k_3(\tau-w)}, & \tau > w
\end{cases}
$$

with wear time $w$ (paired apply/remove, planned wear, or $\infty$) and input
rate $r = \text{release\_rate\_ug\_per\_day}/24/1000 \cdot F$ (mg/h). When no
release rate is given, a first-order depot is used instead:

$$
A_{\text{patch}}(\tau) =
\begin{cases}
A_2(\tau; D, F, 0.0075, k_3), & \tau \le w \\
A_2(w; D, F, 0.0075, k_3)\,e^{-k_3(\tau-w)}, & \tau > w
\end{cases}
$$

Patch apply/remove pairing, planned wear, and grace/overwear rules are in
`patch_removal_times` (see §8).

### 2.7 Testosterone gel

$$
A_{\text{T,gel}}(\tau) = A_2(\tau; D, F, 0.05, k_3)
$$

with $k_3 = \texttt{t\_kClear}$ (adjusted by age) and $F$ from the gel
bioavailability table.

---

## 3. Concentration conversion

Central-compartment amount (mg) → reported concentration:

$$
C_{\mathrm{E2}}\;(\text{pg/mL}) = \frac{A_{\mathrm{E2}}\cdot 10^9}{V_{d,\mathrm{E2}}},
\qquad V_{d,\mathrm{E2}} = 2.0\cdot W\cdot 1000\;\text{mL}
$$

$$
C_{\mathrm{CPA}}\;(\text{ng/mL}) = \frac{A_{\mathrm{CPA}}\cdot 10^6}{V_{d,\mathrm{CPA}}},
\qquad V_{d,\mathrm{CPA}} = 14.0\cdot W\cdot 1000\;\text{mL}
$$

$$
C_{\mathrm{T}}\;(\text{ng/dL}) = \frac{A_{\mathrm{T}}\cdot 10^8}{V_{d,\mathrm{T}}},
\qquad V_{d,\mathrm{T}} = 1.0\cdot W\cdot 1000\;\text{mL}
$$

Total reported E2 column:

$$
C_{\text{total}}\;(\text{pg/mL}) = C_{\mathrm{E2}} + C_{\mathrm{CPA}}\cdot 1000
$$

Amounts from all active events are **summed linearly** by drug family
(E2 / CPA / T) before conversion.

---

## 4. AUC (trapezoidal)

$$
\mathrm{AUC}_{\mathrm{E2}} = \sum_{i=1}^{n-1} \frac{1}{2}
\left(C_{\mathrm{E2}}(t_i)+C_{\mathrm{E2}}(t_{i-1})\right)(t_i-t_{i-1})
$$

Units: pg·h/mL. Only the estradiol curve is integrated.

---

## 5. Age clearance adjustment

For a person born in year $Y_b$, at time $t$ (hours since 1970):

$$
\text{age}(t) = 1970 + \frac{t}{8765.82} - (Y_b + 0.5)
$$

clamped to $[19, 75]$ years. Clearance multiplier (relative to age 54):

$$
m_{\mathrm{E2}}(\text{age}) = \exp\!\left(-\frac{\ln(1/0.75)}{79-27}\,(\text{age}-54)\right)
$$

$$
m_{\mathrm{T}}(\text{age}) = \exp\!\left(-\frac{\ln(1821/1390)}{67-27}\,(\text{age}-54)\right)
$$

Effective clearance: $k_3^{\text{eff}} = k_3 \cdot m$ (only when a birth year
is supplied; otherwise $m=1$). $Y_b = 0$ means "no adjustment".

---

## 6. Grid, sampling and lifetime truncation

- Start: $t_0 = t_{\text{first dose}} - 24$ h.
- End: $t_{\text{end}} = \max(t_{\text{last dose}}+14\cdot24,\; \text{now}+24)$ h.
- Base grid: $N = \min(100000,\; \max(2000,\; \lceil t_{\text{end}}-t_0\rceil))$
  points, uniform step $\Delta t$.
- Extra sample points at $+0.25,0.5,1,2,4,6,8,12,24,48$ h after each dose
  (only offsets $\le$ the dose's lifetime), at every dose time, and at "now".
- All sample times are sorted and de-duplicated.

A dose stops contributing once $\tau > L$, where

$$
L = \begin{cases}
w + \lceil 13.816/k_3\rceil & \text{patch} \\[4pt]
\lceil 13.816/\min(k_1^{\text{fast}},k_1^{\text{slow}},k_2,k_{2,\text{slow}},k_3)\rceil & \text{otherwise}
\end{cases}
$$

($13.816 \approx -\ln 10^{-6}$, i.e. six time constants.) Patch lifetime uses
$w$ = wear hours (paired removal, planned wear, or $\infty$ → no truncation).

Interpolation between grid points is linear (`oyama_pk_interpolate_*`).

---

## 7. Bioavailability defaults

E2 injection formation fractions: EB 0.1092, EV 0.0623, EC 0.1173,
EN 0.12, EU 0.04, E2 1.0. E2 oral bioavailability 0.03; sublingual mucosal
tiers 0.01/0.04/0.11/0.18; gel 0.05 (arm/thigh) or 0.25 (scrotal).

Testosterone: TC/TE/TU formation 0.043; gel 0.1 (arm/thigh) or 0.5 (scrotal);
injection clearance $k_{\text{clear,T,inj}} = 0.035$; oral/gel clearance
$k_{\text{clear,T}} = 0.5$.

Clearance defaults: $k_{\text{clear,E2}} = 0.41$ h$^{-1}$ ($t_{1/2}\approx1.69$ h),
$k_{\text{clear,E2,inj}} = 0.041$ h$^{-1}$ (shape calibration, not physiology).

---

## 8. Patch apply/remove pairing (summary)

Applies and removals are sorted independently; an open apply is closed by the
first removal of the same hormone (E2/T) that occurs at least
`PATCH_MIN_WEAR_H = 1` h later, with grace `PATCH_REMOVAL_GRACE_H = 24` h and
max overwear `PATCH_MAX_OVERWEAR_H = 240` h. Planned wear overrides pairing.
Full algorithm: `patch_removal_times()` in `core/src/pk.c`.

---

## 9. Source of truth

- C99 implementation: `core/src/pk.c`, `core/include/oyama/pk.h`
- TypeScript reference: `logic.ts` (web app), `Algorithm Explanation.md`
- Tests: `core/tests/pk_smoke_test.c`, `tools/compare/`

Any discrepancy between this page and `core/src/pk.c` is a bug in this page;
please file an issue using the link at the top.
