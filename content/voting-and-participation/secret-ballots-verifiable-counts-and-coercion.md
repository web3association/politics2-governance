---
description: >-
  What can be published without revealing how someone voted, how paper and
  digital voting compare, how anyone can check a count, and defences against
  coercion and vote buying.
---

# Secret ballots, verifiable counts and coercion

Voting needs two things that pull in different directions. No one should be able to learn or prove how a person voted, yet everyone should be able to check the count. The secret ballot was introduced in the Australian colonies of Victoria and South Australia in 1856 and in the United Kingdom in 1872, to stop employers, landlords and vote buyers from controlling voters.

## What can be published

* **Totals by area**, as long as each area has enough voters.
* **Not individual ballots** where a small group or a distinctive pattern could identify a voter.

Detailed ballots carry a particular risk. A ballot ranking 10 candidates can be filled in over 3.6 million different ways, so a vote buyer can tell someone to use an unusual order and then look for it in published ballot data. Sensible rules include a minimum group size before results are published, combining small districts and publishing full ballot data only where the electorate is large and the ballot simple.

## Paper and digital voting compared

| Method                                            | Strengths                                                                             | Weaknesses                                                       | Example                                                                                                                                                                                                |
| ------------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Paper at a polling station                        | Observable from start to finish; can be recounted by hand; the booth protects privacy | Slow to count; human error                                       | Most national elections                                                                                                                                                                                |
| Postal voting                                     | Convenient                                                                            | A vote can be filled in under someone else's eye                 | Widely used                                                                                                                                                                                            |
| Machines at a polling station with a paper record | Fast; the paper allows an audit                                                       | The software must be trusted unless the paper is checked         | Many US states                                                                                                                                                                                         |
| Internet voting                                   | Convenient and accessible                                                             | Device security, pressure at home and difficulty of verification | [Estonia](https://www.valimised.ee/en/internet-voting/more-about-i-voting/introduction-i-voting) counts the last online vote unless the voter casts a paper ballot at a polling station, which takes precedence. Switzerland halted its trials in 2019 after researchers found flaws, and resumed limited use in 2023 |

## How anyone can check a count

* **Observers** from every side at every count.
* **Risk-limiting audits.** A random sample of paper ballots is checked by hand, large enough to confirm the result with high confidence. Colorado has required them statewide since 2017.
* **End-to-end verifiable systems.** Each voter receives a code that lets them check their ballot was included without revealing how they voted, and anyone can check the total mathematically. Takoma Park, Maryland, used such a system for city elections in 2009.
* **Totals that can be added up.** Publishing totals at the lowest level that keeps votes secret lets anyone add them up and confirm the overall result.

## What if the voting service stays online but its evidence is disputed?

Ask what is in doubt before choosing the remedy. The [US National Academies](https://www.nationalacademies.org/news/securing-the-vote-new-report) recommend human-readable paper ballots and audits. A record the voter can inspect before casting, kept under independent observation, gives a count something to be checked against. Printing the disputed electronic total afterwards adds no such evidence.

| Dispute | What can still be checked? | What a recount leaves unresolved |
| --- | --- | --- |
| Eligible voters were refused | Independent register evidence and complaints received while voting was open | Which people never managed to cast a ballot |
| A delegate used withdrawn authority | Effective withdrawals, deadlines and the rules for a [personal override](flexible-delegation.md) | Whether a voter had a private way to intervene in time |
| The count is wrong | Independently preserved ballots compared with the declared result | Whether anyone was pressured to vote a particular way |
| Choices may have been disclosed | What information was kept, who had access and whom to warn | Secrecy already lost |

Suppose a proposal passes by six votes and eight eligible people were wrongly excluded. Their participation could have changed the result. A perfect recount of the ballots cast leaves that possibility open. Give an independent election body power to hear objections before closing, offer an accessible route to vote once and order a fresh vote where a material uncertainty cannot otherwise be resolved. Set those rules in advance. Even an exclusion too small to change the result calls for a remedy. Test the [threshold for the actual decision](referendums-thresholds-and-quorums.md#what-if-the-register-is-in-dispute). A majority in the ballots cast may be only one condition.

Preserve any evidence of participation separately from choices. Asking voters to reveal how they voted would put the secret ballot itself at risk.

Check who stayed away as well as who was turned away. At the 2024 UK general election the [Electoral Commission](https://www.electoralcommission.org.uk/media-centre/electoral-commission-calls-improvements-voter-id-accessibility) estimated from polling station records that about 16,000 people in Great Britain could not vote because they lacked accepted identification. In a separate survey, around 4% of non-voters linked their decision to the identification requirement. Those figures cover different groups. When moving a vote to staffed stations, ask non-voters about the journey, the documents required and the privacy of any assistance.

## Defences against coercion and vote buying

* **A private booth** where no one else can see the ballot.
* **No receipt** that proves how someone voted.
* **The right to vote again** in remote voting, so that a vote cast under pressure can be replaced.
* **Limits on handling other people's ballots**, such as bans on campaigners collecting postal votes.
* **Simple ballots** where the electorate is small.
* **Delegations that can be changed privately.** See [flexible delegation](flexible-delegation.md).

How optional feedback can be kept apart from the ballot is discussed in [expressive voting for public decisions](expressive-voting-for-public-decisions.md). How voters prove who they are without giving up their privacy is covered by [Identity](https://identity.politics2.org).
