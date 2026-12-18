# Recomputed tighter return price for square-lattice animals

This certificate proposes the strict upper bound **4.15417843** for the growth constant of fixed square-lattice animals. It builds on [CaseyRDolan PR #1149](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1149) at commit `70b93d08003f1800419e5b5286b120afdf4308d9`, including its exploration proof, return construction and complete upper transfer. Casey Dolan's certificate extends [Smart-turtle #1081](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/1081) and [mrcoven94 #971](https://github.com/lefttosolve-bio/left-to-solve-biology/pull/971). Desk review #13636 reproduced the earlier run and first checked the cutoff used here. The lower endpoint `4.00253` is inherited from Barequet, Rote and Shalah.

## Exact changes and scope

The attached verifier is Casey Dolan's pinned implementation with the following parameter changes. It preserves the width-16 frontier graph, all strip weights, seam factor `beta=0.291047`, all return-subgraph rules and integer rounding.

| Parameter | PR #1149 | This certificate |
|---|---:|---:|
| Call multiplier Q | 1.107063 | 1.107045 |
| Perimeter cutoff p/q | 141/88 | 979/611 |
| Exploration s | 0.6042 | 0.60418 |
| Exploration tau | 1.16835 | 1.1683464693317 |
| Exploration eta | 1.014679 | 1.0146762410055 |

Recompute the forced-singleton inequality, rebate tables, all return deductions and every call bound with the smaller Q. The earlier run's numerical slack alone is insufficient because the deductions depend on Q. The solver also regenerates the complete upper graph. The retained return graph remains a restriction used only for nonnegative lower sums, as in PR #1149.

For the small-perimeter class, follow the exploration identities and two global budgets in PR #1149, with x=(1-s)/s, y=x+s, alpha=y/eta^3. The verifier checks the ten local branch subprobabilities. For the large-perimeter class, use the pinned strip proof with B=(product h_i)(product v_i), J=beta B product z_i and K=Q B. With U=4.15417843 it checks both exact integer-equivalent comparisons

- (Ux)^(2q) s^(2p) (tau eta^2)^(2q-p) > y^(2q)
- U^(4Dq) J^(4q) > K^p, with 0<K<1 and D=15

The two inequalities bound the exponential growth rates of the complementary perimeter classes strictly below U. Their union gives the claimed strict upper bound.

Run the repository's offline certified checker with assertions enabled, or run `python3 -I run.py` in the checker image. No network or external data are needed.
