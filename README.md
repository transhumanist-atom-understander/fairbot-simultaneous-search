
Theorems checked in the decider.
If you want to run it yourself, start by cloning [the decider repo](https://github.com/transhumanist-atom-understander/decide-provability), which is in Lean.
Then set the directory of the repo as an environment variable `DECIDE_PROVABILITY`.
Then `uv sync` this repo and `sh run.sh`.
There may be some issue with the wrapper not using the right Lean version, and maybe it only works on my computer because I have Lean 4.34.0 set as the default.

The decider is for the logic $\mathrm{R}^-$.
The definition of this logic is in [Guaspari & Solovay (1979) "Rosser sentences"](https://www.sciencedirect.com/science/article/pii/0003484379900172).

Listing the theorems I checked in the decider, in the form the decider takes them.

FairBot never both cooperates and defects, whatever the opponent does.
This needs no consistency assumption: a comparison and its strict converse can't both hold in $\mathrm{R}^-$.

```
⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂))) → (¬(C₁ ∧ D₁))
```

FairBot vs CooperateBot:

```
⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ (C₂ ∧ ¬D₂)) → (¬□⊥ → C₁)
```

FairBot vs DefectBot:

```
⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ (D₂ ∧ ¬C₂)) → (¬□□⊥ → D₁)
```

My decider is too slow to check FairBot vs FairBot, but we can do it by proving some lemmas.

First, trivial lemmas, showing that if cooperation is true, then it's provable.
These are trivial because it is a rule of $\mathrm{R}^-$ that you can add a box before comparisons.

```
⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ ((C₂ ↔ □□C₁ ≼ □(□D₁ ≺ □D₂)) ∧ (D₂ ↔ □(□D₁ ≺ □D₂) ≺ □□C₁))) → (C₁ → □C₁)
⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ ((C₂ ↔ □□C₁ ≼ □(□D₁ ≺ □D₂)) ∧ (D₂ ↔ □(□D₁ ≺ □D₂) ≺ □□C₁))) → (C₂ → □C₂)
```

Then the main lemma.

```
⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ ((C₂ ↔ □□C₁ ≼ □(□D₁ ≺ □D₂)) ∧ (D₂ ↔ □(□D₁ ≺ □D₂) ≺ □□C₁))) → ((□□C₁ ∧ □□C₂ ∧ ¬□⊥) → (C₁ ∧ C₂))
```

From these lemmas, cooperation follows in ordinary provability logic.

```
⊡(((□□C₁ ∧ □□C₂ ∧ ¬□⊥) → (C₁ ∧ C₂)) ∧ (C₁ → □C₁) ∧ (C₂ → □C₂)) → (¬□⊥ → C₁)
```

