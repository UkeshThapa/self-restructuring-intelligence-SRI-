# self-restructuring-intelligence-SRI-

Research lab for **Autonomous Self-Restructuring Intelligence (SRI)**.

## Research question
Can an agent detect changes in its environment's mechanisms, actively identify affected dependencies, and revise its world model locally while retaining valid knowledge?

**Working hypothesis (untested):** Under identifiable, localized structural changes, active Markov blanket-guided model reconstruction can improve interaction efficiency and knowledge retention compared with global structure learning. Novelty and generality remain open.

## Start here
- [Research plan](research/roadmap.md)
- [Day 01: notes](days/day_01/notes.md), [notebook](days/day_01/conditional_independence.ipynb), [journal](days/day_01/journal.md)
- [Day 02: Bayesian inference (planned)](days/day_02/README.md)
- [Day 03: entropy and KL divergence (planned)](days/day_03/README.md)

## Day 01 — First mathematical result
For the assumed binary chain A -> B -> C, A is fair and B copies A with an independent 10% probability of flipping. Therefore P(A=1)=0.5 and P(B=1|A=1)=0.9. By the multiplication rule, P(A=1,B=1)=0.5 x 0.9=0.45 (45%). The 10% noise is an explicit modelling assumption, not an empirical measurement. This calculation is theoretical; simulation results are pending. See the [Day 01 journal](days/day_01/journal.md) for the full explanation.

## Local setup
```bash
git clone https://github.com/UkeshThapa/self-restructuring-intelligence-SRI-.git
cd self-restructuring-intelligence-SRI-
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

Use the virtual environment as your notebook kernel. Open Day 01 and run cells in order. No GPU is required. On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

## Research practice
Each day: 30 minutes mathematics, 30 minutes reading, 45 minutes implementation, 15 minutes journaling. Record actual results, seeds, assumptions, and failures. Keep private notes and credentials out of this public repository. Initial notebooks are learning exercises, not validated research contributions. Later, move reusable code into a tested package.
