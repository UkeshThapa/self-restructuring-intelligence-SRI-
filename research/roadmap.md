# Research roadmap

Started: 2026-12-05. Aspirational venue: NeurIPS 2027; novelty, readiness and official deadline must be checked separately.

## Scientific questions
1. How can an agent distinguish parameter drift from structural change?
2. Under what observation and intervention assumptions can changed dependencies be identified?
3. When is local model repair sufficient, and when must the model be rebuilt globally?

## Experimental progression
- Known three-variable binary graph: conditional independence.
- Larger randomized causal graphs: parameter-only drift versus edge changes.
- Dynamic, partially observable grid worlds: learn and adapt transition models.
- Multiple held-out environments: generalization and robustness.

Compare fixed-structure parameter learning, global structure learning, local/random exploration, and the proposed active local method. Match interaction budgets; report structural recovery where ground truth exists, held-out predictive performance, interactions to recover, computational cost and retention on unchanged mechanisms. Include negative controls and failure cases. Consider confounding and identifiability; observational independence alone does not identify a causal DAG.

## Week 1
| Day | Focus |
| --- | --- |
| 01 | Probability and conditional independence |
| 02 | Bayesian inference |
| 03 | Entropy and KL divergence |
| 04 | Mutual information |
| 05 | Markov blankets and graphical models |
| 06 | Parameter versus structural changes |
| 07 | Review, rerun and reflect |

## Longer-term milestones
December: foundations. January: literature and baseline replication. February: formalize and develop a candidate method. March: experiments and ablations. April: manuscript if evidence warrants. This schedule is provisional.
