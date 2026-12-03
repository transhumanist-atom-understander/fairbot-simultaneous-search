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

The defection condition is "your defection is proved before my defection".
This statement is about another simultaneous search.
It says that when we enumerate PA proofs, $Y(X)=D$ comes before $X(Y)=D$.
In the notation of [the logic of ordering proofs](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action): $\Box Y(X) = D \prec \Box X(Y) = D$.

I don't have a rationale for these statements, because I found them by brute force with a decision procedure for the logic.
I guess they make sense.
My cooperation condition involves your cooperation, my defection condition involves your defection.
But why do I need that extra box on your cooperation, and a comparison for defection?

[I played all the matches using a decider for the logic of proof order](https://github.com/transhumanist-atom-understander/fairbot-simultaneous-search), or rather for $\mathrm{R}^-$, its version without reflection: what is true in the standard model, the logic $\mathrm{R}$, then follows by stripping the boxes off the conclusion.
I'll show you the arguments that work in $\mathrm{R}^-$.
By an "argument" I mean a theorem of $\mathrm{R}^-$ of the form $\boxdot P \rightarrow Q$, where $\boxdot P$ means $P \wedge \Box P$, which I'll show with the premises $P$ above a line and the conclusion $Q$ below it.
So the premises are assumed to be true and provable, as the definitions of the bots are.

To make the notation more concise, let $C\_1$ mean $X(Y)=C$, $D\_1$ mean $X(Y)=D$, $C\_2$ mean $Y(X)=C$, and $D\_2$ mean $Y(X)=D$.

FairBot vs CooperateBot:

<!-- ⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ (C₂ ∧ ¬D₂)) → (□C₁) -->
$$\frac{\begin{gathered}
C₁ \leftrightarrow \Box\Box C₂ \preceq \Box(\Box D₂ \prec \Box D₁) \\
D₁ \leftrightarrow \Box(\Box D₂ \prec \Box D₁) \prec \Box\Box C₂ \\
C₂ \wedge \neg D₂
\end{gathered}}{\Box C₁}$$

FairBot vs DefectBot:

<!-- ⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ (D₂ ∧ ¬C₂)) → (□□D₁) -->
$$\frac{\begin{gathered}
C₁ \leftrightarrow \Box\Box C₂ \preceq \Box(\Box D₂ \prec \Box D₁) \\
D₁ \leftrightarrow \Box(\Box D₂ \prec \Box D₁) \prec \Box\Box C₂ \\
D₂ \wedge \neg C₂
\end{gathered}}{\Box\Box D₁}$$

For FairBot vs FairBot my decider timed out, but Claude found a lemma:

<!-- ⊡(((C₁ ↔ □□C₂ ≼ □(□D₂ ≺ □D₁)) ∧ (D₁ ↔ □(□D₂ ≺ □D₁) ≺ □□C₂)) ∧ ((C₂ ↔ □□C₁ ≼ □(□D₁ ≺ □D₂)) ∧ (D₂ ↔ □(□D₁ ≺ □D₂) ≺ □□C₁))) → ((□□C₁ ∧ □□C₂ ∧ ¬□⊥) → (C₁ ∧ C₂)) -->
$$\frac{\begin{gathered}
C₁ \leftrightarrow \Box\Box C₂ \preceq \Box(\Box D₂ \prec \Box D₁) \\
D₁ \leftrightarrow \Box(\Box D₂ \prec \Box D₁) \prec \Box\Box C₂ \\
C₂ \leftrightarrow \Box\Box C₁ \preceq \Box(\Box D₁ \prec \Box D₂) \\
D₂ \leftrightarrow \Box(\Box D₁ \prec \Box D₂) \prec \Box\Box C₁
\end{gathered}}{(\Box\Box C₁ \wedge \Box\Box C₂ \wedge \neg\Box\bot) \rightarrow C₁ \wedge C₂}$$

This means that in Peano arithmetic plus consistency, double-boxed cooperation implies cooperation.

We also have trivial lemmas, from a rule of $\mathrm{R}^-$ that a comparison implies its provability, that cooperation implies provable cooperation, so from there we can make an argument with Löb's theorem:

<!-- ⊡(((□□C₁ ∧ □□C₂ ∧ ¬□⊥) → (C₁ ∧ C₂)) ∧ (C₁ → □C₁) ∧ (C₂ → □C₂)) → (□C₁) -->
$$\frac{\begin{gathered}
(\Box\Box C₁ \wedge \Box\Box C₂ \wedge \neg\Box\bot) \rightarrow (C₁ \wedge C₂) \\
C₁ \rightarrow \Box C₁ \\
C₂ \rightarrow \Box C₂
\end{gathered}}{\Box C₁}$$

That proves cooperation with itself.


