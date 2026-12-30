# OpenQuant Solutions

Python solutions to probability and brain-teaser questions from [OpenQuant](https://openquant.co/questions). Most estimate the answer with a Monte Carlo simulation; one counts every case directly.

## Quick start

```bash
git clone https://github.com/donutlover67/OpenQuant-Solutions.git
cd OpenQuant-Solutions
pip install -r requirements.txt
python "Problems 1-20/Dice Game 1.py"
```

Each script runs on its own and prints its answer. Only `3 Rings P2.py` and `How many Heads.py` need NumPy; the rest use the standard library.

## Problems

Simulated answers change slightly from run to run. The exact values are listed for comparison.

| Script | Question | Exact answer |
|---|---|---|
| `3 Die Minimum.py` | Expected lowest roll of three 100-sided dice | 25.5025 |
| `3 Rings P1.py` | Three arrows land one in each ring of a target | 10/81 ≈ 0.1235 |
| `3 Rings P2.py` | 3n arrows land exactly n in each ring | (3n)!/(n!)³ · (5/243)ⁿ |
| `Ascending Dice Rolls.py` | Three dice come up in strictly increasing order | 5/54 ≈ 0.0926 |
| `Conditional Dice Rolls.py` | Expected rolls to reach a 5 or 6, given that it is a 6 | 3 |
| `Dice Game 1.py` | A wins on a sum of 6, B on a sum of 7, A goes first: chance A wins | 30/61 ≈ 0.4918 |
| `Digit Sum of 19.py` | Positive integers under 1 million with digits summing to 19 (full count) | 30,492 |
| `Even Before Odd.py` | See every even face before any odd face | 1/20 |
| `First Steps.py` | Long-run share of time a random walk spends at its start | 1/3 |
| `Four of a Kind.py` | Four of a kind in a five-card hand | 1/4165 ≈ 0.0240% |
| `Fruit Basket.py` | At least one orange and one peach remain once the apples are gone | 7/12 ≈ 0.5833 |
| `Highest Roll EV.py` | Expected highest roll when rolling until a 4 | 31/6 ≈ 5.1667 |
| `How many Heads.py` | Expected heads in 12 more flips after two heads from an unknown coin | 72/7 ≈ 10.2857 |
| `King of Hearts.py` | Card 15 is the king of hearts, given the first ace is card 14 | 35/1824 ≈ 0.0192 |
| `Multiple of 6.py` | Expected rolls until the running sum is a multiple of 6 | 6 |
| `Race to Ace.py` | Expected cards drawn to see the first ace | 10.6 |
| `Ten Floor Building.py` | Expected elevator stops for 12 people and 10 floors | 10(1 - 0.9¹²) ≈ 7.1757 |

## Other practice

`Physics Sampling/` holds exercises that are not OpenQuant questions:

- `Kinematics Work with Classes.py`: a `Particle` class with speed, kinetic energy, motion and perfectly inelastic collisions.
- `Pairs vs. All Distinct for 5 card hand.py`: compares exactly one pair (about 42.3%) with five different ranks (about 50.7%).
- `Lambda Work.py`: unfinished, does not run yet.
