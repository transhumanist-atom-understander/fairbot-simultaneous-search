I've been trying to do decision theory based on simultaneous proof search.

Taking the prisoner's dilemma as an example, an agent $X$ is a program that takes the code of its opponent $Y$ as input, and outputs either cooperation ($X(Y)=C$) or defection ($X(Y)=D$).

It searches simultaneously for proofs it should cooperate or proofs it should defect:

```
def X(Y):
  for proof in PA:
    if proof proves {I should cooperate}:
      return C
    if proof proves {I should defect}:
      return D
```

If it finds neither, it runs forever, neither cooperating nor defecting.

What I like about simultaneous proof search is that if PA is inconsistent, then the result is indeterminate, in the sense that it depends on the search order.
This is in contrast to the modal agents from [the MIRI modal combat paper](https://arxiv.org/abs/1401.5577), [which cooperate if PA is inconsistent](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action).

What should "I should cooperate" and "I should defect" be?
The cooperation condition and the defection condition define the bot.

I'll show you how to define a "fair" bot which achieves self-cooperation.
It defects against an unconditional defector (DefectBot), but fails to exploit an unconditional cooperator (CooperateBot).
This is like a simultaneous search version of FairBot from the modal combat paper.

The cooperation condition is "there's a proof you cooperate".
Using modal logic notation, $\Box Y(X)=C$.

The defection condition is "there's a proof that your defection is proved before my defection".
This statement is about another simultaneous search.
It says that when we enumerate PA proofs, $Y(X)=D$ comes before $X(Y)=D$.
In the notation of [the logic of ordering proofs](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action): $\Box Y(X) = D \prec \Box X(Y) = D$.

I don't have a rationale for these statements, because I found them by brute force with a decision procedure for the logic.
I guess they make sense.
My cooperation condition involves your cooperation, my defection condition involves your defection.
But why do I need that extra box on your cooperation, and a comparison for defection?

[I played all the matches using the decider for the logic of proof order, $\mathrm{R}$](https://github.com/transhumanist-atom-understander/fairbot-simultaneous-search).
I'll show you the arguments that work in $\mathrm{R}$.

FairBot vs CooperateBot:

<!-- ⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ (C₂ ∧ ¬D₂)) → (□C₁) -->
$$\frac{\begin{gathered}
X(Y) = C \leftrightarrow \Box \Box Y(X) = C \prec \Box (\Box Y(X) = D \prec \Box X(Y) = D) \\
\wedge (X(Y) = D \leftrightarrow \Box (\Box Y(X) = D \prec \Box X(Y) = D) \prec \Box \Box Y(X) = C) \\
\wedge (Y(X) = C \wedge \neg Y(X) = D)
\end{gathered}}{\Box X(Y) = C}$$
