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

### What I understood — session discussion
- A is a fair binary variable: P(A=1)=P(A=0)=0.5.
- The 10% bit-flip probability is a modelling assumption, not an observed result. Noise is independent of A. Without noise, B=A deterministically; with noise, B=A with probability 0.9.
- Define N ~ Bernoulli(0.1) and B=A XOR N. Thus P(B=1|A=1)=P(N=0)=1-0.1=0.9.
- By the multiplication rule, P(A=1,B=1)=P(A=1)P(B=1|A=1)=0.5 x 0.9=0.45.
- Among 100 transmissions, the expected number with A=1 is 50, of which an expected 45 also have B=1. Actual counts can vary.
- Key distinction: if both A and B are already known to be 1, there is no uncertainty about that observed outcome. The 90% is the probability before observing B, conditional on A=1.
- Research practice: explicitly state uncertainty assumptions before deriving probabilities.

These are theoretical calculations discussed in the session, not measured notebook results.

### What I still do not understand
Pending learner reflection.

### Assumptions and limitations
Known graph, full observability, stationary mechanism, independent noise. No claim of causal identification from observational data alone.

### What would challenge the interpretation?
Unexpected discrepancies between the theoretical model and simulation, or evidence that our noise or implementation violates the assumed factorization.

### Next question
How should an agent update uncertainty about an unknown parameter when observations arrive? Day 02: Bayesian inference.
