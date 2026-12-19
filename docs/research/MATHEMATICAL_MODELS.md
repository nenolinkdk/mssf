# Mathematical model register (proposed, unvalidated)

## Variables
Let x encode language s, geography g, cultural context k, audience m, intent i, platform p, time t and controls. Categorical variables need appropriate encoding and hierarchical/interactions modeling; country is not a continuous numeric quantity. Response y = F(x) + epsilon.

## Candidate models
M01 linear; M02 polynomial; M03 logarithmic; M04 exponential; M05 logistic; M06 piecewise; M07 multivariate regression; M08 probabilistic; M09 graph; M10 hierarchical/mixed-effects. Do not assume one of these is always applicable.

## Illustrative saturation
R(x)=R0+A(1-exp(-kx)), 0≤x≤1. R0 initial score, A ceiling increment, k effect rate. Validity boundaries cannot be chosen by aesthetic convenience; estimate from actual data and uncertainty intervals. x must be operationally measurable.

## Distance
For equally normalized features and nonnegative weights summing to one:
D(A,B)=sqrt(sum_j w_j(a_j-b_j)^2).
Interpretation depends on valid scales, feature relationships, weights and measurement reliability. Compare cosine/Jaccard/Jensen-Shannon or graph distances where appropriate.

## SEO Divergence Index
SDI=(1/n)sum_j |M_j-S_j|, **only** after defining matched constructs and commensurate normalizations. Large SDI means discrepancy, not automatically MSSF superiority.

## LLM stability
J(A,B)=|A∩B|/|A∪B| for two generated term sets, with normalized tokenization; stability ≠ accuracy.

## Evaluation
Report MAE, RMSE, residual distribution, R² when appropriate, intervals, calibration, out-of-sample performance, baseline gains and uncertainty from human labels. Guard against information leakage, dependence of repeated observations, multiple comparisons and extrapolation.

## Validity
Distinguish mathematical domain, observed empirical support and practical deployment domain. Also record geographic/language/audience validity, sample size, bias, temporal drift and explicitly pre-specified thresholds.

## Trend confidence categories
T0 no trend; T1 preliminary indication; T2 descriptive; T3 fitted; T4 independently validated; T5 replicated. Categories reflect evidence process, not automatic probability estimates. Models may be rejected or result 'insufficient data'.

## Potential future SkillLab math
Requirement coverage J=sum_i w_i min(c_i,r_i)/sum_i w_i r_i only if competence scales/weights are justified and essential requirements handled separately. Learning curve C(t)=C0+(Cmax-C0)(1-exp(-kt)) is a hypothesis, not a personal prediction.
