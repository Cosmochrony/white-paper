# Cosmochrony

This repository contains the source of the Cosmochrony white paper.

**Cosmochrony: A Non-Injective Projection Framework for Emergent Physics**
*Quantum Mechanics, Spacetime Geometry, and Gauge-Matter Structure
from a Static Relational Substrate*

Cosmochrony is a theoretical framework in which quantum structure,
spacetime geometry, and matter are proposed to emerge from the non-injective projection
of a single **static relational substrate**, denoted $\chi$, onto an
observable space through a fixed map $\Pi$.

The framework does not assume a pre-existing spacetime manifold, metric,
fundamental fields, or quantization postulates.
Instead, familiar physical structures arise as **regime-dependent
effective descriptions**, valid only in *projectable regimes*, obtained
through a generally non-injective projection of the underlying relational
structure.

## Core Thesis

Cosmochrony is built around the following central statements.

### The substrate is static

The relational substrate $\chi$ is atemporally fixed.
It carries no intrinsic dynamics, no temporal ordering, and no spatial
localization.
All apparent dynamics belong exclusively to the effective reprojection
sequence $U_{t+1} = \Pi \circ \sigma(U_t)$, not to $\chi$ itself.

### Non-injectivity is a structural necessity

Under explicit hypotheses (a surjective projection whose observables are entirely defined by it, onto a level
not isomorphic to the substrate), the projection $\Pi$ must be non-injective.
This is a conditional theorem, not an assumption: a surjective projection that is both informationally
faithful (injective) and genuinely emergent in that sense cannot exist, so genuine emergence requires
non-injectivity. The converse is not claimed, and non-injectivity alone neither implies nor bounds a violation
of Bell inequalities.

### Observables are projected quantities

Physical observables belong to an effective descriptor obtained through
a generally **non-injective** projection $\Pi : \Omega \to O$ from
$\chi$.
A given observable $o \in O$ carries an irreducible fiber $\Pi^{-1}(o)$
of indistinguishable pre-images.
Effective descriptions underdetermine the underlying configuration,
imposing intrinsic limits on reconstruction and factorization.

### Quantum structure is an emergent representation

The Hilbert space framework is not a fundamental ontology.
It is read as a representational closure compatible with non-injective
projection: the effective description must represent, without access to
$\chi$, the coexistence of projectively admissible contributions from
the same fiber.
This motivates, without forcing it, an additive, phase-sensitive, norm-preserving
structure — a complex Hilbert space; the complex carriers are supplied and Hilbert structure is open.
A modal Schrödinger-type evolution with a Hermitian effective Hamiltonian is proved conditionally
(Appendix B.12): under a space of admissible relational configurations with a nonlinear admissibility
operator, a generally non-injective projection with finite projective resolution, a per-mode amplitude bound
$A_n \le c_{\mathrm{BI}}/\sqrt{\lambda_n}$ taken as a hypothesis (it presupposes a second-order oscillatory
sector and does not follow from the capacity axiom [A-cap]), a quasi-stable background and a spectrally
admissible projected sector.
The standard non-relativistic form $-\hbar_{\mathrm{eff}}^2\Delta_g/(2m_{\mathrm{eff}})$ further requires the
continuum-limit hypothesis and a gapped dispersion supplied as an additional hypothesis: the leading-order
dispersion is gapless.

### Spacetime is proposed to be emergent

Spacetime geometry is read as an effective continuum encoding of
relational connectivity; the Lorentzian causal structure is obtained only under supplied hypotheses (Section 8.6).
Non-injectivity is necessary for nontrivial vertical re-identification and,
in the admissible principal-bundle setting, fiber holonomy or connection curvature.
It does not by itself force a base metric or exclude gravity under injectivity.
A metric described through local projective ordering rates remains a proposed construction.
The flux bound is a candidate gravitational selection principle; it does not here
select a unique nonlinear action, determine its coefficients, or predict $G$.
The infrared construction remains incomplete: Appendix A.10 does not derive
the Einstein–Hilbert term from the coherence functional.
It identifies the missing operator, spectral functional, and their relation
to the coherence functional; the curvature coefficient remains undetermined.

### The effective gradient density is derived up to normalization

The square-root, Born–Infeld-like form of the static gradient density is obtained from the discrete admissibility
constraint, up to normalization (Appendix A.16).
It is not a fundamental postulate, but its uniqueness or minimality is not shown, and neither its source term nor
its time-derivative structure is fixed.

## The $\chi$ Substrate

The substrate $\chi$ is:

- **not a field defined on spacetime**
- **static and relational**: atemporally fixed, devoid of intrinsic
  spatial or temporal localization
- defined prior to any metric, coordinate, or causal structure

Spacetime notions arise only after projection.

A fundamental distinction is made between:

- **$\chi$**, the infra-physical relational substrate (static)
- **$\chi_{\mathrm{eff}}$**, an effective scalar descriptor used only
  once a stable geometric regime exists

The mapping $\chi \to \chi_{\mathrm{eff}}$ is mediated by $\Pi$ whose
fibres $\Pi^{-1}(o)$ encode equivalence classes of relational
configurations producing the same effective observable state.

## Causality, Saturation, and Bounds

Cosmochrony distinguishes between:

- **$c_{\mathrm{BI}}$**: an invariant structural bound governing admissible
  relational fluxes in the $\chi$ substrate
- **$c$**: the emergent causal constraint appearing within effective
  spacetime descriptions

Relativistic causality is recovered as a projective limit of more
primitive saturation constraints.
Planck's constant $\hbar$ is read analogously as a bound on the minimal
resolvable granularity of reprojection, placing relativistic and quantum
limits on a common structural footing.
The substrate quantum $\hbar_\chi = c^3/(K_0\chi_c)$ has the dimension of an action per unit mass
($K_0$ in $\mathrm{s}^{-2}$, $\chi_c$ a length); its identification $\hbar = M_\chi\hbar_\chi$ requires a mass
scale $M_\chi$ that the paper does not supply.

## Spectral Structure and Admissibility

Admissible relational configurations are constrained by the spectrum of
a relational operator $L_\chi$ acting on the configuration space of the
substrate.
Assume a single oscillatory mode with positive Laplacian eigenvalue, linearised dispersion
$\omega_n^2\simeq\lambda_n$, and a rate bound in a specified evolution parameter.
Its effective amplitude $A_n=|a_n|\|u_n\|_\infty$ then has the leading-order window

$$A_n^{\max} = \frac{c_{\mathrm{BI}}}{\sqrt{\lambda_n}}$$

This conditional **admissibility envelope** excludes the zero mode.
It bounds effective amplitudes, not raw coefficients, and does not guarantee joint admissibility of
superposed modes or select their occupation.
For $2I$ with $S=10a\cup10b$, $|S|=24$, the contrast $\sqrt{14/9}$ compares the spin-½ and spin-5/2
windows (eigenvalues 18 and 28), not abelian and non-abelian sectors.

The geometry of admissible generator sets is further constrained by
character relations and Gram identities, leading to a classification of
finite groups capable of supporting neutral spectral sectors.
The resulting admissible families are

$$Q_8, \qquad \mathrm{Dic}_n\ (n \ge 3), \qquad 2O, \qquad 2I$$

while the binary tetrahedral group $2T$ is structurally excluded.

This spectral structure fixes the generation count and an order-one
splitting of the squared Yukawa levels, and connects directly to the
spectral admissibility programme (O-series, O1–O26), which investigates
the growth and stability of Weil representations of
$\mathrm{Heis}_3(\mathbb{Z}/q\mathbb{Z})$.
The structural carrier of the inter-generation mass hierarchy remains an
open problem, bounded by the no-go results of the fermionic-matter
sub-programme.

## Matter, Charge, Gravitation, and Spectral Structure

Within Cosmochrony:

- **localized, stable configurations** of $\chi$ correspond to
  matter-like excitations
- stability is characterized by **spectral and topological invariants**
  rather than fundamental couplings
- mass emerges from the energetic cost of maintaining non-contractible
  spectral and topological configurations against global relaxation
- the $\mathrm{U}(1)$ projection fiber carries a $\pi_1$ winding invariant
  (in a fixed fiber or over a trivialising domain of the base); its
  identification with electric charge is not derived
- the triviality of $\pi_2$ holds on a chosen domain of the Hopf base
  and does not exclude magnetic monopoles, whose absence is open
- gravitation is read as sustained inhibition of relaxation; its relation to general relativity is conditional:
  the Newtonian limit rests on a Poisson-type relation postulated and matched to Newtonian gravity, and the
  source-free Einstein equations, with a cosmological term, follow at leading local order if a stationarity condition
  is imposed (it is not derived), under matched coefficients and for a supplied Riemannian metric, with the Lorentzian
  continuation open
  <!-- claimnode wp.readme.gravitation | kind=summary; asserts=conditional; statement=the relation to GR is
  conditional: Poisson postulated; Einstein equations if stationarity is imposed, matched, Riemannian;
  summarises=wp.grav.einstein-sector, wp.grav.lorentzian-open; assumes=wp.grav.poisson-postulate,
  wp.grav.hyp-stationarity[if imposed], ext.h.matching, ext.h.riemannian,
  wp.grav.newton-matching[stated as: matched to Newtonian gravity] -->

## Quantum-like Phenomena

Quantum behavior is not postulated as fundamental.
Instead:

- the Hilbert space is a representational closure of a
  non-injective projection (structurally motivated, not a
  derived theorem)
- quantization arises only at the effective level
- quantum superposition is the observable trace of fiber multiplicity:
  a superposed state encodes the coexistence of projectively admissible
  contributions from $\Pi^{-1}(o)$, not a literal simultaneous
  occupation of distinct ontic states
- quantum correlations emerge from shared underlying $\chi$
  configurations and non-factorizable projection
- violations of Bell inequalities are read without invoking superluminal influence or dynamical nonlocality;
  they do not follow from non-injective projection alone, which neither implies nor bounds them (BellNoGo)
- the wavefunction is an effective descriptor, not an ontological object
- chirality and CP asymmetry require physical symmetry actions and a rate-selection mechanism;
  neither follows from non-injective projection alone

Classical behavior is recovered when the effective projection becomes
approximately injective.

## Cosmology and Strong-Gravity Regimes

Cosmological and strong-gravity phenomena are proposed to follow from the same bounded
relaxation dynamics:

- large-scale expansion reflects global relaxation ordering
- apparent acceleration is proposed to arise as a cumulative relaxation effect,
  without dark energy as a fundamental input; this is not derived
- the Hubble tension may emerge from projective and relaxation effects
- flat galactic rotation curves are fitted by a MOND-type phenomenological form proposed to arise from
  saturation of relaxation dynamics, without invoking dark matter particles; that origin is not derived
- it is proposed, not established, that horizon-like thresholds correspond to
  deprojection regimes where effective spacetime descriptions lose validity
- black-hole behaviour is reinterpreted in terms of relaxation
  saturation and reprojection dynamics; no reprojection mechanism is derived

## Falsifiable Predictions

The framework yields concrete, falsifiable predictions:

- environment-dependent deviations in kinematic inference in cosmic
  voids, testable with current surveys
- a structural upper bound on the capacity exponent associated with the
  fermionic sector

## Status of the Framework

Cosmochrony is:

- **structurally constrained**: every effective description is stated
  under explicit hypotheses, some of them postulates matched to known physics (such as the weak-field Poisson
  relation), with proved results, structurally motivated consequences, and open problems clearly distinguished
  <!-- claimnode wp.readme.hypotheses | kind=interpretation; asserts=interpretive; statement=self-description:
  effective descriptions are stated under explicit hypotheses, some of them postulates matched to known physics;
  summarises=wp.grav.poisson-postulate[example] -->
- **phenomenologically incomplete**: a research programme, not a
  finished theory

It does **not** claim:

- experimental validation
- full derivation of the Standard Model
- final unification

It **does** provide:

- a Born–Infeld-like gradient density derived, up to normalization, from the admissibility constraint
- a coherent and explicitly stated minimal ontology
- proved emergence of Schrödinger-type modal dynamics under explicit structural
  hypotheses, the standard non-relativistic form additionally under a supplied gap
- well-defined effective limits connecting to QM and the Standard Model structure, and a conditional connection to GR
  (the source-free Einstein equations, with a cosmological term, at leading local order if a stationarity condition is
  imposed, under matched coefficients and for a supplied Riemannian metric)
  <!-- claimnode wp.readme.effective-limits | kind=summary; asserts=conditional; statement=a conditional connection to
  GR (Einstein equations at leading local order, if stationarity is imposed, matched, Riemannian);
  summarises=wp.grav.einstein-sector; assumes=wp.grav.hyp-stationarity[if imposed], ext.h.matching, ext.h.riemannian;
  omits=wp.grav.lorentzian-open[stated in the gravitation item of the same README] -->
- quantitative directions and falsifiable predictions

## Companion Papers

The white paper is supported by a series of companion papers:

| Key | Title |
|-----|-------|
| BornInfeld | Bounded relational capacity and its conditional continuum dynamics |
| Gravity | Conditions for an infrared Einstein sector from spectral geometry |
| Bell | Bell factorisation and non-injective effective descriptions (its sufficiency claim is false; see BellNoGo) |
| BellNoGo | Non-injective observable maps do not explain Bell violations |
| Spectral | Spectral admissibility and spinorial structure |
| TopologicalInvariants | Topological invariants of the projection fiber |
| ENI | Non-Injectivity as a Structural Necessity of Genuine Emergence |
| O1–O26 | Spectral admissibility programme (Weil representations, capacity exponents) |

## Repository Contents

```
paper/
├── out/        # Compiled Cosmochrony PDF
├── tex/        # LaTeX sources (multi-file, one file per section)
├── figures/    # Diagrams and illustrations
└── README.md
```

## Links

- 📄 Paper PDF
  https://github.com/Cosmochrony/white-paper/blob/main/out/Cosmochrony.pdf

- 🌐 Website
  https://cosmochrony.org

- 💻 GitHub organization
  https://github.com/Cosmochrony

## Citation

If you reference this work, please cite:

> J. Beau,
> *Cosmochrony: A Non-Injective Projection Framework for Emergent Physics*,
> Zenodo, 2026.

## Acknowledgements

Portions of the conceptual development, formal clarification, and
editorial refinement of Cosmochrony benefited from iterative
interactions with large language models used as analytical assistants.
All theoretical claims, structural choices, and final formulations
remain the sole responsibility of the author.

## Contributions

This repository is intended as a research reference.
Critical feedback, independent analyses, and theoretical scrutiny are
welcome.
Please open an issue to discuss conceptual points, technical details,
or potential extensions.

## Current version

Version 3.34 follows the Superconductivity 1.2 correction in Section 12.11. The nickelate gap-symmetry prediction is restricted to infinite-layer compounds; for the samples examined, its nodeless clause is in tension with some penetration-depth and terahertz observations, which do not discriminate the $s^{\pm}$ prediction from d-wave pairing, and this is not a validation. The frustration ratio $r_F$ has no measured value, so the critical-temperature scaling yields no numerical $T_c$, and the falsifier based on a correlation with independently measured frustration scales is withdrawn. No other statement changes.

Version 3.33 corrects two derivations. Appendix D.9 corrects the derivation of the Laplacian eigenvalues of the
abelian sectors of $Q_8$: their characters on the generators are $\pm 1$, never $0$, and the generator sum is $-2$, not
zero, so the eigenvalue $8$ follows from $6+2$; the eigenvalues $8$ and $6$ tabulated in Appendix D.10 are unchanged.
Appendix B.14 corrects the homogeneous soliton solution: it exists for $\kappa>0$ only when $g<0$ and $\omega<0$, its
width is $\sqrt{\kappa/|\omega|}$, not $\sqrt{2\kappa/|\omega|}$, and its amplitude $\sqrt{2|\omega|/|g|}$ is now
stated; the width does not depend on $g$. No other statement changes.

Version 3.32 calibrates the white paper's strong-gravity, cosmological and galactic statements and corrects those
found to be false. Sections 7.8 and 7.9, Appendix A.5, Sections 7.12, 8.2 and 8.14, the conclusion and this README
state the identification of the horizon with a loss of injectivity, deprojection, reprojection, Hawking thermality
from reprojection and information preservation as proposals that are not established, as Section 7.5 already states;
the line-width relation of Section 7.9 is a heuristic ansatz, and its unsourced packing-fraction value and
detectability claims are withdrawn. Section 8.5 cites the projectability threshold where it is defined (Appendix D.4),
which is a simulation diagnostic with two conditions, and states its spectral-gap form as a modelling choice; the Big
Bang reading tied to it is not established. Section 12.2 is corrected: in the idealized coasting background the
redshift drift vanishes identically, so no drift amplitude is predicted, and a measured non-zero drift would exclude
that background. Section 12.3 states the gravitational-wave amplitude scaling as a postulated benchmark, and Section
12.13 no longer calls it a predicted deviation. The abstract, the conclusion, Appendix A.6 and this README state the
emergence of spacetime as a proposal, with the Lorentzian causal structure obtained only under the supplied hypotheses
of Section 8.6. The galactic forms of Sections 3.7, 8.8, 8.13, 11.5 and 12.4 and of Appendices C.5 to C.8, D.3 and D.8
are stated as phenomenological MOND-type proposals: the kinematic constraint gives no residual gradient around the
background $\chi_0 = ct$ (Section 3.7 withdraws the residual inhomogeneity and acceleration floor it attributed to
Appendix A.6); the toy susceptibility of Appendix C.6 has no deep-MOND limit, since that limit requires a different
permittivity; the relation $a_0 \sim \lambda_c/\tau_\chi^2$ is withdrawn; the value of $\eta$ in Appendix D.8 is a
phenomenological input; and the tension between a local threshold and a universal scale $a_0 \sim cH$ is stated.
Appendix C.3 and Section 12.1 distinguish the idealized $H_0$ from the observed rate, Appendix C.3 states that its
averaging closure also takes $c/\chi$ outside the average, Sections 8.4, 8.14, 12.6 and 13.5 state late-time
acceleration and the evolution of $w(z)$ as not derived, Section 8.11 no longer says that local $H_0$ correlations are
predicted, and the comparison table of Appendix E lists the idealized $H(z)$ and drift. Section 8.5 is retitled and
renames an exponent that collided with the density contrast. No proof is added.

Version 3.31 states the cosmological capacity budget of Appendix C.3 as a hypothesis: a saturated
quadratic rate budget and a separate mean-field averaging closure, in the stated convention $c = 1$ with $\chi$ a
length. It withdraws the $H(z)$ band, the $\Delta H/H$ interval, the schematic $H(z)$ enhancement presented as a
prediction, the "no fine-tuning" and coincidence-resolution claims, and the mass/charge budget equation of Section
4.7. The non-relativistic Hamiltonian of Appendix B.13 now rests on a supplied gap; the per-mode amplitude bound and
the operator-metric correspondence are stated as hypotheses.

Version 3.29 aligns Sections 6.5 to 6.9 and Appendices B and D with SpectralCapacity 3.0: no maximality of $2I$
among finite groups is claimed; the $d=24$ comparisons are stated for the order-ten generating set, with the
normalised reversal above $\alpha^\ast$ (about $0.02542$); and isotropy of the second-moment tensor is attributed to
generating sets, not to groups.

<!-- claimnode wp.readme.release-328 | kind=summary; asserts=conditional; statement=release note of 3.28: the
listed summaries state the Einstein equations if stationarity is imposed; luminal speed for the massless branch;
summarises=wp.s13.relation-gr, wp.grav.einstein-sector, wp.grav.gw-tensor, wp.appC.gw-luminal, wp.s12.gw-speed,
wp.grav.schwarzschild-leading, wp.grav.schwarzschild-exact, wp.grav.lorentzian-open;
cites=wp.s13.open-gravity[the items added to Section 13.14];
assumes=wp.grav.hyp-stationarity[if imposed], ext.h.matching, ext.h.riemannian, wp.grav.closure-ftfr,
wp.grav.temporal-identification, wp.grav.hyp-exterior-homogeneity, wp.grav.hyp-exact-temporal-identification,
wp.grav.hyp-capacity-analysis, ext.i.tt-kernel-posit, ext.i.cEH-nonzero;
omits=ext.c.hyp-exterior-homogeneity[named as the paper's own hypothesis; source not cited],
ext.c.hyp-exact-temporal-identification[named as the paper's own hypothesis; source not cited],
wp.grav.hyp-local-covariant[the Lovelock sentence of Section 13.1 is unchanged by 3.28],
wp.grav.newton-matching[the weak-field sentence of Section 13.1 is unchanged by 3.28],
wp.grav.poisson-postulate[the weak-field sentence of Section 13.1 is unchanged by 3.28],
wp.grav.evolution-no-poisson[the weak-field sentence of Section 13.1 is unchanged by 3.28] -->
Version 3.28 adds to the white paper's summaries of the Einstein equations the condition already stated in Section 8.6:
the source-free Einstein equations, with a cosmological term, are obtained at leading local order, under
matched coefficients and for a supplied Riemannian metric, if the stationarity of the spectral entropy functional is
imposed. The abstract, the introduction of Part 3, the consistency paragraph of Section 2, the gravity and cosmology
summaries (Sections 7.12 and 8.14), the two closing summaries of Section 8.6, Section 13.1, the conclusion, Appendix
B.6 and two items of this README state that condition; the abstract, Sections 8.14 and 13.1, the conclusion, Appendix
B.6 and the gravitation item of this README also state that it is not derived, and Section 13.1 that its reading as an
equilibrium requirement of the projection is not established. Section 8.14 states that large-scale gravitational
behavior is not derived, and Appendix B.6 that the Lorentzian continuation is open. Sections 7.5 and 13.1 state that
the leading-order Schwarzschild exterior depends on the supplied closure as well as on the weak-field identification
of the temporal coefficient, and Section 13.1 lists the sufficient conditions under which it is exact (the same
closure, exterior homogeneity and an exact temporal identification, with vanishing asymptotic potential, within the
hypotheses of the bounded-capacity analysis); Section 7.5 no longer reads as if the weak-field identification alone
sufficed for the leading-order form. Sections 2 and 7.12 name the weak-field identification on which time dilation
rests. Sections 7.12 and 12.3 and Appendix C.5 state that luminal propagation of gravitational waves is established
only for the massless branch of the posited kernel and for a non-zero coefficient $c_{\mathrm{EH}}$ of that kernel;
Section 12.3 adds that this holds for the linearization about Minkowski spacetime, not near compact objects, and no
longer states luminal propagation unconditionally. The open gravitational items of Section 13.14 now include a
derivation of the stationarity condition and its equilibrium reading. The Section 7.3 paragraph is retitled
"Einstein's Equations and the Lovelock Restriction". No result, proof or prediction is added or withdrawn.

<!-- claimnode wp.readme.release-327 | kind=summary; asserts=conditional; statement=release note of 3.27: GR-recovery
statements bounded by Sections 7.3, 7.4 and 8.6; summarises=wp.s13.relation-gr, wp.appC.deflection, wp.grav.gw-tensor,
wp.grav.lensing, wp.appA.FR-einstein, wp.appC.gw-luminal; omits=*[release note] -->
Version 3.27 bounds the white paper's statements about the recovery of general relativity by the conditions already
stated in Sections 7.3, 7.4 and 8.6. Section 13.1 no longer states that general relativity is recovered: the
weak-field Poisson-type relation is postulated and matched to Newtonian gravity, the Schwarzschild exterior is exact
only under a supplied closure, and the source-free Einstein equations, with a cosmological term, follow at leading
local order only under the matched coefficients of the gravity paper and for a supplied Riemannian metric; the
Einstein coefficient and the Newton constant are not predicted and the Lorentzian continuation is open. The abstract,
the introduction, the introduction of Part 3, the consistency paragraph of Section 2, the gravity and cosmology
summaries, Section 13.3, the conclusion and Appendices A, B.6 and D.1 are calibrated accordingly, and the open
gravitational items are listed among the open challenges. In Appendix C.5 the light-deflection calculation is
corrected: the stated refractive index $1 + GM/(c^2 r)$ gives $2GM/(bc^2)$, and the standard $4GM/(bc^2)$ requires the
closure $g_{rr} = N^{-2}$, which supplies half of the factor 4; Section 7.11 states the same condition for the factor
2 of the lensing potential. The scalar mode $\delta\chi$ of Appendix C.5 is distinguished from the tensor sector of
gravitational waves, whose Lorentzian transverse-traceless kernel is posited in the companion paper; Section 7.7
states luminal propagation only under that posit and no longer claims energy transport. In Appendix A.1 the effective
density $F(\chi)\,R$ is of scalar-tensor type unless F is constant, which Section 3.4 requires. No result, proof or
prediction is added.

Version 3.26 corrects the dimensional and dynamical residuals of the white paper. The nonlinear
Born–Infeld-type Poisson relation of Section 3.2, the source and ordering-rate terms of the effective Lagrangian of
Section 3.4 and the source form of Appendices A.4 and A.7 are withdrawn as they stand: with $\chi_{\mathrm{eff}}$ a length, the
Poisson relation and the A.4/A.7 source form have two sides differing by one power of length, Appendix A.16 supplies
neither the source nor the ordering-rate term, and the dimensional normalization relating $\chi_{\mathrm{eff}}$ to $\Phi/c^2$ is
stated as an open problem. The linear Poisson-type relation for $\Phi$ is stated as a postulate matched to Newtonian gravity, the Hessian
metric as a missing construction, and the acceleration proxy $a_\star \sim \kappa\, b_\chi/\ell$ as not dimensionally consistent under either
reading of $b_\chi$ used in the paper (a speed or a rate). Section 7.4 names the closure $g_{rr} = N^{-2}$ on which its spatial coefficients depend, as does half of the
factor 4 in the light-deflection angle. In Section 8.6 the source-free Einstein equations, with a cosmological term, follow at leading local order from the spectral entropy functional
only under the matched coefficients of the gravity paper and for a Riemannian metric; the Lorentzian continuation is
open, and $A(r) = B(r)^{-1}$, whose coefficient form refers to areal coordinates, is a closure equivalent, given the asymptotic normalization, to $R^t{}_t = R^r{}_r$. The functional form $\alpha =
\mathcal{F}(\ldots/K_0)$ is withdrawn, since a dimensionless $\alpha$ cannot depend on $K_0$ alone. The Lamb-shift estimate, its claimed
agreement and finiteness, and the hyperfine claim are withdrawn; one interpretive sentence remains. In the
appendices, the two coarse-graining radii of Appendix E are distinguished, the $2T$ exclusion is restated (its
elements traceless in the spin-1/2 sector generate only $Q_8$), $Q_8/\{\pm1\}$ is the Klein group $V_4$, and the paper's own form and unsourced table of the
penalized capacity $C_\alpha$ are replaced by the definition of the spectral-capacity paper, whose dominance results are
stated only for the two comparisons confirmed at the valences 12 and 24 ($2O$ over $S_4$, $2I$ over $A_5$). No result, proof or prediction is added.

Version 3.25 aligns the remaining conceptual claims with their sources. The commutator argument for a
non-trivial kernel is withdrawn: the foundational paper obtains the fibre from axiom A2 for non-injective steps,
and the initial transition, the non-emptiness of the first admissible set, the exclusion of stasis and the
necessity of vacuum fluctuations are stated as not established. In Appendix B.23 only descriptive redundancy is
co-extensive with non-injectivity; gauge structure requires it without being implied by it; the Bell implication
is withdrawn, citing the redundant-extension no-go theorem and its Bell-local countermodel; the uniqueness
summary, the non-existent Hurwitz route and the principal SU(2)×U(1) bundle on S³ are withdrawn (the S³ fibre is
proposed, not derived, and a principal structure on it would have group SU(2)). Appendix B.25 no longer requires a
non-Abelian fibre for holonomy, and Theorem 6.1 states its SU(2)-valued representation hypothesis. Section 5.4
places its toy constraints on the Hopf base and states the holonomy as a missing construction. Section 7.5
withdraws the derivation of the Schwarzschild exterior and of perihelion precession from flux conservation, the
injectivity criterion as a derived condition and the horizon conclusions; the bounded-capacity conditions are
stated. The equivalence of Section 2, the renormalisation-group reading of Section 13.6, the quantum-part
summary and the abstract are restated under the hypotheses of the emergence theorem; the "forced" complex Hilbert
space, the Born–Infeld cutoff making renormalisation unnecessary, and the derivation of S = A/4 are withdrawn.
The stasis exclusion of Sections 5.6, 9.1, 10.5, 13.11 and Appendix F and the inaccessibility of absolute zero in
Section 13.13 are restated as readings; the Bell-compression sentence and figure of Section 9.5 are marked schematic, and Section 9.9
proposes rather than establishes the origin of non-factorizable correlations; Section 13.11 no longer has the cutoff replace renormalisation; Section 7.5 notes
that the horizon-as-loss-of-injectivity reading of Section 7.8 is likewise not established there. Section 8.6 states the identity
$A(r) = B(r)^{-1}$ of the Schwarzschild solution as an additional dynamical closure, not a consequence of flux
conservation alone, and conditions the exact space–time compensation on it.

Version 3.24 corrects the definition of the projection entropy in Appendix B.23 and Section 13: $S_\Pi$ is the
entropy erased by the projection, the mean fibre entropy $\sum_o \nu(o)\,H(\mu_o)$, which equals $H(\mu) - H(\Pi_*\mu)$ when both entropies are finite, and is distinguished from the
entropy $H(\nu)$ of the image measure, which carries no equivalence with non-injectivity. Strict positivity of
$S_\Pi$, and its co-extensivity with non-injectivity, are stated on non-degenerate measures.

Version 3.23 states the oscillatory, dispersion and effective-amplitude hypotheses of the modal envelope.
The rate bound selects neither occupations, neutral generators, a temporal successor, nor a Lorentzian signature;
the latter requires the additional second-order finite-cone hypothesis [H-hyp].
The 2I comparison uses specified spin sectors and a specified generating set; no LPS ratio or continuum limit is
claimed. The nonlinear density correction is a proposed model with independent density normalisation and coupling.

Version 3.22 types the fiber winding: it is invariant for configurations in a fixed fiber or over a trivialising
domain of the base, not for configurations in the whole fiber $S^3$, where every loop is contractible. Its
identification with electric charge in the emergent description is not derived, so charge quantisation there is
open. The Hopf fibration is the bundle of the unit Dirac monopole over the internal base, so the former claim that the
fiber mechanism is logically independent of Dirac's is withdrawn, and Appendix A separates this internal class from a
class on spacetime, which would need a specified map and pull-back. Section 5.8 no longer states that charge was
derived: the association of winding $w = 1$ with charge $e$ is a proposed identification, and the $2e$ covariant
gradient, the London relation, flux quantisation and Meissner screening are stated under explicit hypotheses
(Maxwell dynamics of the potential included); the glossary entry for the winding number is aligned. The bibliography entry of TopologicalInvariants
now carries its current title and its own DOI.
Version 3.21 states that the framework derives no exclusion of magnetic monopoles: $\pi_2 = 0$ holds on a chosen
domain of the Hopf base, the capacity axiom bounds a per-node relaxation rate and selects no region of the base,
and the reading of $\pi_2$ of this internal base as a classification of magnetic defects is not derived.
Version 3.20 withdraws the unsupported attribution of a Mosco limit of the discrete admissibility cascade to
BornInfeld; continuous-parameter unitary dynamics is retained and the discrete convergence bridge is open.
