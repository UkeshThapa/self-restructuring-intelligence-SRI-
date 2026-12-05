# Day 01 — Probability and conditional independence

Date: 2026-12-05. Status: study material prepared; learner execution pending.

## Motivation
We want to isolate a statistical boundary before investigating how boundaries fail. Synthetic data provide known ground truth and control; they do not establish real-world generalization.

## Definitions
- Joint probability: P(A=a,B=b), the probability that both events occur.
- Conditional probability: P(C=c|B=b)=P(C=c,B=b)/P(B=b), when the denominator is positive.
- Independence: P(A,C)=P(A)P(C).
- Conditional independence: P(A,C|B)=P(A|B)P(C|B), equivalently P(C|A,B)=P(C|B) on positive-probability events.

## Model
A -> B -> C. A is a fair binary variable; B copies A with 10% independent flip noise; C copies B with another independent 10% flip noise. All variables are observed, the graph is known, and the data-generating mechanism is stationary.

The joint factorization is p(a,b,c)=p(a)p(b|a)p(c|b). Conditioning on a and b cancels the first two factors, giving p(c|a,b)=p(c|b).

For A=0, C=1 requires exactly one flip: 0.9*0.1+0.1*0.9=0.18. For A=1, C=1 requires zero or two flips: 0.9^2+0.1^2=0.82. Yet P(C=1|B=0)=0.1 and P(C=1|B=1)=0.9 regardless of A. These are theoretical values, not measured results.

B is a Markov blanket of A in this DAG: it separates A statistically from the remaining variable C. In a general DAG a node's parents, children and children's other parents form its graphical Markov blanket. Conditional independence is statistical; causal identification requires additional assumptions.

## Reading
David MacKay, [Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/book.html), Chapter 2 (probability foundations). Focus on joint and conditional probabilities, rather than trying to read the entire book.

## Implementation
Open [the notebook](conditional_independence.ipynb). First predict the results, then execute and interpret each cell. Compare sample sizes and seeds. The finite-sample estimate of conditional mutual information is not an exact proof or significance test.

## Research connection
A later experiment will introduce a new dependency and assess whether the original blanket still holds. Not every structural change is identifiable from passive data. No active agent or world-model reconstruction has been implemented today.
