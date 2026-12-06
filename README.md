# Rediscovering Optimal Blackjack Strategies with Reinforcement Learning

**The Representation–Stability Trade-off**. Josian Müller, MAI, THWS Würzburg

📄 Final paper: [`build/Final Paper/RediscoveringOptimalBlackjackStrategieswithReinforcementLearning.pdf`](build/Final%20Paper/RediscoveringOptimalBlackjackStrategieswithReinforcementLearning.pdf)

## What the paper is about

Blackjack's optimal strategy is known from the math, so it makes a good test for reinforcement learning (RL). The paper asks two questions:

1. Can RL agents rediscover the optimal **Basic Strategy** from self-play alone?
2. What happens when card counting (Thorp's **complete point count**) is added to the state? The agent can earn more in theory, but the larger state space makes learning less stable.

## What was done

- Tabular Monte Carlo and Temporal-Difference agents with ε-greedy exploration were trained on a simulated 6-deck shoe for up to 50 million episodes.
- Agents learned to play, and in some setups also to size their bets from the running count.
- Rule variations were tested: dealer hits soft 17 (H17) and single-deck play.

## Key findings

- Every agent got close to Basic Strategy without matching it exactly. Off-policy Monte Carlo came closest at **89.4%** agreement. Most mistakes were on pairs, which come up rarely and are therefore hard to learn.
- With the point count, the agents went from losing money to **winning** it. The agent that learned counting and betting together earned the most per hand.
- The rule changes had the expected effects: H17 helps the dealer, and a single deck lets a counting agent profit even with flat bets.
- **Trade-off:** with the same algorithm and the same 50M episodes, growing the state space from 340 to 7,140 play states gave a *worse* expected value and no gain in agreement. More information in the state means each state is visited less, so the learned policy is noisier.

## Repository contents

- `IEEE-conference-template-062824.tex`: paper source (IEEE conference format)
- `references.bib`: bibliography
- `figures/`: plots used in the paper
- `build/`: compiled output
