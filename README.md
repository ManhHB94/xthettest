# xthettest
xthettest is the EViews counterpart of the Stata command xttest4 (v1.6) and the successor of the add-in fehettest (v1.2). It adds the random-effects test and corrects and speeds up the Kezdi test.

xthettest: tests for heteroskedasticity in panel data models (EViews add-in)
Version 1.0.0 - 10 Dec 2026
Author: Manh Hoang-Ba

xthettest is the EViews counterpart of the Stata command xttest4 (v1.6) and the successor of the
add-in fehettest (v1.2). It adds the random-effects test and corrects and speeds up the Kezdi test.

1. Installation / use
   Install the .aipz package (double-click it, or Add-ins > Download add-ins > Install from file).
   Estimate a panel equation by LS with cross-section fixed effects (CX=F) or random effects (CX=R),
   then run Proc > Add-ins > "Heteroskedasticity tests for panel models (xthettest)".
   Requirements: panel workfile; equation estimated by least squares from a list of variables
   (not by formula); no period (time) effects. Dummy variables for periods may be included as
   ordinary regressors. Weighted estimation is not supported.
   The tests use the estimation sample of the equation.

2. Tests

   Fixed-effects equations (you may select several tests):

   a) Modified Wald test (Greene, 2000) - groupwise heteroskedasticity, large T.
      H0: sigma_i^2 = sigma^2 for all i. Statistic: sum_i (s_i^2 - s^2)^2 / V_i, chi-squared(N).

   b) LM test of Kezdi (2003) - large N, fixed (small) T. Balanced and unbalanced panels.
      V0 = (1/N) sum x_i'e_i e_i'x_i                   (always consistent)
      V1 = (1/N) sum x_i' Omega x_i                     (cross-sectional homoskedasticity; balanced panels only)
      V2 = (1/N) sum_i T_i/(T_i-1) sum_t e_it^2 x_it x_it'   (no serial correlation)
      V3 = s^2 (1/N) sum x_i'x_i                        (homoskedasticity and no serial correlation)
      with time-demeaned x_i and the within residuals e_i; Omega = (1/N) sum e_i e_i'.
      H1: V1 = V0, H2: V2 = V0, H3: V3 = V0, against Ha (heteroskedasticity).
      h_j = N (v_j - v_0)' C_j^{-1} (v_j - v_0), v_j = vech(V_j); chi-squared under H0.
      Differences with respect to the original paper and to fehettest 1.2:
       - degrees of freedom = rank of C_j (K(K+1)/2 when C_j is nonsingular). Kezdi (2003) prints
         K(K+1)/2 + 1; the statistic has K(K+1)/2 restrictions, and Monte Carlo experiments give
         mean(h) = K(K+1)/2.
       - C2 uses the same T_i/(T_i-1) factor as V2 (the paper's C2 omits it, which makes H2 too
         conservative for T <= 4).
       - singularity is decided by the rank of C_j (not by an exact-zero test of the determinant);
         the Moore-Penrose inverse is used when C_j is singular. The d.f. then equals the rank
         (for example, with a full set of period dummies H2 has one restriction less because one
         linear combination of the elements of v2 - v0 is zero in every panel).
       - H2 is not defined when T = 2 (C2 is null): it is reported as NA.
       - H1 needs a common T; for unbalanced panels only H2 and H3 are computed (an extension of
         the original test, which assumes a balanced panel).
      Caution: h_j <= N always, so with many restrictions relative to N the chi-squared
      approximation is poor.

   c) Regression-based test of Juhl and Sosa-Escudero (2014) - large N.
      H0: Var(e_it | X_i, u_i) = sigma^2.
      LM1 = N*R2 of e_it^2 on X_it (sigma_it^2);  LM2 = N*R2 of the time-demeaned e_it^2 on the
      time-demeaned X_it (groupwise heteroskedasticity, sigma_i^2).

   Random-effects equations:

   d) Regression-based test of Montes-Rojas and Sosa-Escudero (2011) - large N.
      Uses the pooled OLS residuals w_it.
      LM1 (sigma_e^2 | sigma_u^2): N*R2 of (w_it - w_i)^2 on the time-demeaned X.
      LM2 (sigma_u^2 | sigma_e^2): N*R2 of w_i^2 - mean_i((w_it-w_i)^2)/(T_i-1) on the panel means of X
                                   (one observation per panel).
      LM3 = LM1 + LM2 (joint). Regressors that do not vary over time are left out of the LM1 regression, and
      regressors that are linearly dependent (for example period dummies in a balanced panel, whose panel
      means are collinear) are dropped from both regressions, as Stata's regress does; d.f. = number kept.

3. Checking the installation
   See xthettest_verification.txt (Stata-validated reference values for the abdata panel).

4. References
   Greene, W. H. (2000). Econometric Analysis, 4th ed. Prentice Hall.
   Juhl, T. and Sosa-Escudero, W. (2014). Testing for heteroskedasticity in fixed effects models.
      Journal of Econometrics 178, 484-494.
   Kezdi, G. (2003). Robust standard error estimation in fixed-effects panel models.
      Hungarian Statistical Review, Special number 9, 2004, 95-116.
   Montes-Rojas, G. and Sosa-Escudero, W. (2011). Robust tests for heteroskedasticity in the
      one-way error components model. Journal of Econometrics 160, 300-310.
