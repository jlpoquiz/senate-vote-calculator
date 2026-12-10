# Senate impeachment vote calculator

An interactive model of the Philippine Senate's vote in the impeachment trial of Vice President Sara Duterte. Set each senator's chance of voting guilty and the chance that uncertain senators attend, and the page works out the probability that guilty votes reach two-thirds of the senators present.

**Live site:** https://jlpoquiz.github.io/senate-vote-calculator/

## How the calculation works

1. **Count the votes one senator at a time.** Start with a 100% chance of zero guilty votes. Each senator either leaves a total unchanged (chance 1 − *p*) or adds one (chance *p*). After all senators, this gives the exact chance of every possible total (a Poisson binomial distribution).
2. **Apply the two-thirds rule.** Conviction needs `ceiling(2 × present ÷ 3)` votes: 14 of 20, 14 of 21 and 15 of 22. The chance of conviction in a scenario is the chance that the total reaches that line.
3. **Weight the attendance scenarios.** With Legarda attending at *a* and Bato at *b*, independently:
   `P = (1−a)(1−b)·P₂₀ + a(1−b)·P₊L + (1−a)b·P₊B + ab·P₊LB`

## Assumptions

1. Conviction needs two-thirds of the senators present, rounded up, following the Senate's Sept. 23 ruling.
2. Every senator present votes guilty or not guilty. No one abstains or leaves before the vote.
3. The 20 baseline senators definitely attend.
4. Estrada and Marcoleta definitely don't attend, since both are in detention.
5. Legarda and Bato are the only senators whose attendance is uncertain. Bato's scenario means he attends and the Senate allows him to vote.
6. The main result assumes Legarda and Bato decide to attend independently of each other. The alternative result assumes at most one of them attends.
7. Each senator's chance of voting guilty stays the same whoever else attends.
8. **Votes are independent of each other.** This is the biggest assumption. In practice, senators may vote depending on the votes already cast.
9. Legarda's and Bato's chances of voting guilty apply only if they attend.
10. Nothing stops the trial before the vote, such as a court order, a postponement, a resignation or a change in leadership.
11. The default probabilities are for illustration only, not estimates from data or statements by any senator.

## Disclaimer

This is a probability exercise for exploring scenarios. Default probabilities are for illustration only. They don't suggest that any senator-judge has prejudged the case or made up their mind, and they aren't a definitive assessment of, or a prediction about, any senator's vote. Nothing here is meant to influence the proceedings or comment on the merits of the case.

## Files

- `index.html`: the whole site, with no build step and no dependencies beyond Google Fonts.
- `og.png`: the preview image that Facebook and other sites show for the link.

Model and method by John Lourenze Poquiz.
