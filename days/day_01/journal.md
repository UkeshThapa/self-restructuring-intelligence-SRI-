# Day 01 — Research journal

Date: 2026-12-05

## Session record (discussion)
- Research direction: autonomous structural adaptation and local model repair.
- Question raised: are toy datasets valid? They are useful for controlled mechanism verification but insufficient alone for broad claims.
- Agreed progression: binary causal graphs first, then larger graphs and eventually partially observable grid worlds.
- Today's known chain: A -> B -> C with independent 10% noise.
- Theoretical prediction: marginal dependence but conditional independence given B.

## Learner entries (complete after running the notebook)
- [ ] Derive the conditional probabilities by hand.
- [ ] Read the assigned probability material.
- [ ] Run each notebook cell and record actual numerical results.
- [ ] Repeat with multiple seeds and sample sizes.
- [ ] Explain the results in your own words.

### Results
Pending. Record seed, sample size, marginal probabilities, conditional probability gaps and empirical conditional mutual information.

### What I understood
Pending learner reflection.

### What I still do not understand
Pending learner reflection.

### Assumptions and limitations
Known graph, full observability, stationary mechanism, independent noise. No claim of causal identification from observational data alone.

### What would challenge the interpretation?
Unexpected discrepancies between the theoretical model and simulation, or evidence that our noise or implementation violates the assumed factorization.

### Next question
How should an agent update uncertainty about an unknown parameter when observations arrive? Day 02: Bayesian inference.
