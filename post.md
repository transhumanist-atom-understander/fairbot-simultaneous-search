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
This is in contrast to the modal agents from [the MIRI modal combat paper](https://arxiv.org/abs/1401.5577), which [cooperate if PA is inconsistent](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action).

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
In the notation of [the logic of ordering proofs](https://www.sciencedirect.com/science/article/pii/0003484379900172): $\Box Y(X) = D \prec \Box X(Y) = D$.

I don't have a rationale for these statements, because I found them by brute force with a decision procedure for the logic.
I guess they make sense.
My cooperation condition involves your cooperation, my defection condition involves your defection.
But why do I need that extra box on your cooperation, and a comparison for defection?

To play FairBot against each opponent, we will make arguments in a logic of proof order, $\mathrm{R}^-$.
We will use that to get conclusions in $\mathrm{PA} + n$, meaning Peano arithmetic with $n$ consistency assumptions (that is, $\mathrm{PA}+n+1$ assumes the consistency of $\mathrm{PA}+n$).

The strategy is that if we want to go from $\mathrm{PA} \vdash P$ to $\mathrm{PA}+n \vdash Q$, we will prove $\mathrm{R}^- \vdash \boxdot P \rightarrow (\lnot \Box^n \bot \rightarrow Q)$, where $\boxdot P$ means $P \land \Box P$, and $\Box^n$ means $n$ boxes.

[I proved the required conditionals in $\mathrm{R}^-$ using a decision procedure](https://github.com/transhumanist-atom-understander/fairbot-simultaneous-search).

To make the notation more concise, let $C_1$ mean $X(Y)=C$, $D_1$ mean $X(Y)=D$, $C_2$ mean $Y(X)=C$, and $D_2$ mean $Y(X)=D$.
Then,

* "I should cooperate" is $\Box\Box C_2$

* "I should defect" is $\Box(\Box D_2 \prec \Box D_1)$

The FairBot cooperates if "I should cooperate" is found first:

$$\Box\Box C_2 \preceq \Box(\Box D_2 \prec \Box D_1)$$

I use $\preceq$ here because the logic doesn't know we can't have ties.

That's our condition for $C_1$.
The condition for $D_1$ must be specified separately, as the complementary statement that "I should defect" is found first.
$C_1$ and $D_1$ are mutually exclusive, but they can both be false, meaning the loop runs forever without returning a value.

I'll write each argument as premises above a line and a conclusion below, meaning a material conditional with the conjunction of the premises as the antecedent and the conclusion as the consequent.

FairBot vs CooperateBot:

$$\frac{\begin{gathered}
\boxdot(C_1 \leftrightarrow \Box\Box C_2 \preceq \Box(\Box D_2 \prec \Box D_1)) \\
\boxdot(D_1 \leftrightarrow \Box(\Box D_2 \prec \Box D_1) \prec \Box\Box C_2) \\
\boxdot(C_2 \wedge \neg D_2)
\end{gathered}}{\neg\Box\bot \rightarrow C_1}$$

So $\mathrm{PA}+1$ proves cooperation.

FairBot vs DefectBot:

$$\frac{\begin{gathered}
\boxdot(C_1 \leftrightarrow \Box\Box C_2 \preceq \Box(\Box D_2 \prec \Box D_1)) \\
\boxdot(D_1 \leftrightarrow \Box(\Box D_2 \prec \Box D_1) \prec \Box\Box C_2) \\
\boxdot(D_2 \wedge \neg C_2)
\end{gathered}}{\neg\Box\Box\bot \rightarrow D_1}$$

So $\mathrm{PA}+2$ proves defection.

For FairBot vs FairBot my decider timed out, but Claude found a lemma:

$$\frac{\begin{gathered}
\boxdot(C_1 \leftrightarrow \Box\Box C_2 \preceq \Box(\Box D_2 \prec \Box D_1)) \\
\boxdot(D_1 \leftrightarrow \Box(\Box D_2 \prec \Box D_1) \prec \Box\Box C_2) \\
\boxdot(C_2 \leftrightarrow \Box\Box C_1 \preceq \Box(\Box D_1 \prec \Box D_2)) \\
\boxdot(D_2 \leftrightarrow \Box(\Box D_1 \prec \Box D_2) \prec \Box\Box C_1)
\end{gathered}}{(\Box\Box C_1 \wedge \Box\Box C_2 \wedge \neg\Box\bot) \rightarrow (C_1 \wedge C_2)}$$

This means that in Peano arithmetic plus consistency, double-boxed cooperation implies cooperation.

Cooperation follows in ordinary provability logic from that lemma, plus the trivial lemmas that cooperation implies provable cooperation:

$$\frac{\begin{gathered}
\boxdot((\Box\Box C_1 \wedge \Box\Box C_2 \wedge \neg\Box\bot) \rightarrow (C_1 \wedge C_2)) \\
\boxdot(C_1 \rightarrow \Box C_1) \\
\boxdot(C_2 \rightarrow \Box C_2)
\end{gathered}}{\neg\Box\bot \rightarrow C_1}$$

So $\mathrm{PA}+1$ proves cooperation.
