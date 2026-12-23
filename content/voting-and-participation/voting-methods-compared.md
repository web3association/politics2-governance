---
description: >-
  Plurality, runoff, ranked, approval, score and quadratic methods compared by
  the shape of the choice, voter effort, resistance to tactical voting and
  whether local totals can simply be added together.
---

# Voting methods compared

A town needs one location for a clinic. A is near the station, B near the market and C near the hospital. A hundred residents rank all three. The same preferences can justify three different winners.

## The main methods

| Method | How voters mark the ballot | How the winner is found |
| ----------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Plurality | One choice | The highest total wins |
| Two-round runoff | One choice, in up to two rounds | If no one has a majority, the top two meet in a second round |
| Instant runoff | Rank the options | The last-placed option is removed and its votes move to the next choice, until one has a majority |
| Condorcet methods | Rank the options | The option that beats every other head to head wins, with a rule for cases where none does |
| Approval | Mark every acceptable option | The highest approval total wins |
| Score | Give each option a score | Highest total wins |
| Quadratic | Spend an equal budget of credits, where casting n votes for one option costs n² credits | The highest total wins |

## One set of voters, three winners

| Residents | First | Second |
| --- | --- | --- |
| 36 | A | B |
| 35 | C | B |
| 29 | B | C |

* **Plurality** elects A with 36 first choices. It recognises the largest group with a common favourite. The other 64 all prefer B to A.
* **Instant runoff** eliminates B with 29 first choices. All 29 transfer to C, which beats A by 64 to 36. A separate runoff between A and C gives the same result if the same people vote with unchanged preferences.
* **Pairwise comparison** finds that B beats A by 64 to 36 and C by 65 to 35. B is the Condorcet winner. With different rankings there may be [a cycle](../governance-systems/agendas-proposals-and-amendments.md). Set a fallback before voting, for instance choosing the option with the smallest worst margin of defeat and drawing lots on an exact tie.
* **Approval** cannot be read off these rankings. Marking only first choices gives A 36. Marking the top two gives B all 100 approvals, C 64 and A 36. A resident may rank B second yet find it inaccessible.

Prefer a pairwise test if a candidate who beats every rival head to head should always win. Use approval for a simple test of acceptability, especially on a long shortlist. Prefer a runoff when people should have time to examine two finalists, allowing for those who cannot return. Check access constraints before any of them.

## What if voters anticipate the result?

An A supporter may also like B. Approving B can help avoid C but can defeat A. Under instant runoff a supporter of C who fears A may want B to survive the first round. If eight of the 35 put B first, A has 36, B 37 and C 27. B wins after C drops out. With the original rankings this makes those eight worse off. Acting tactically requires a view about the other votes and can backfire.

Scores can distinguish mild from intense preferences. Someone expecting a close contest can also give a tolerable rival the lowest score. In a [quadratic vote](https://pubs.aeaweb.org/doi/10.1257/pandp.20181002), spending nine credits on three votes makes a fourth cost another seven. An equal credit allowance forces choices across issues. With only one question and no use for unspent credits, the incentive to economise largely disappears. Test complex expressions of intensity in advisory decisions before giving them binding force.

## What the impossibility results say

[Arrow's theorem and the Gibbard–Satterthwaite theorem](https://plato.stanford.edu/entries/social-choice/) concern different tasks.

* For at least three alternatives, suppose any combination of complete, transitive individual rankings is allowed. Require a complete, transitive social ranking, respect unanimous strict preferences and let the social order between any pair depend only on how people rank that pair. Arrow shows that these requirements force a dictator in the technical sense that one person's strict preferences always prevail.
* For a deterministic choice of **one winner**, allow unrestricted strict rankings and at least three possible winners. If nobody dictates the result, there are circumstances in which someone can gain by submitting a different ranking. This says nothing about how often a voter can find or use such an opportunity.

Changing the information collected, restricting preferences or accepting a lottery changes the question. Each alternative needs its own justification. See the [case of a single number](matching-the-voting-method-to-the-decision-and-its-scale.md).

## Why it matters whether local totals can be added

For plurality, approvals and total scores, add the totals for each option. For a pairwise test, add the number preferring each option to each rival. First choices alone cannot tell an instant runoff counter where eliminated votes go. Local offices can keep the ballots, apply each common elimination, retally and send updated totals. A central store of identifiable ballots is unnecessary.

For every method, specify ties, invalid marks, unranked options, exhausted ballots and which totals can be published safely. A local count that can be added up still needs [independent evidence](secret-ballots-verifiable-counts-and-coercion.md) that the inputs match the ballots. For several winners, compare [electing an assembly](electing-representatives.md) with [buying a set of projects](voting-on-budgets-and-project-lists.md).
