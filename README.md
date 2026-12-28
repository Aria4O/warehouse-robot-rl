# Warehouse Robot RL
 
An agent learns to pick up an item and deliver it across a grid with obstacles, using tabular Q-learning and SARSA in deterministic and stochastic versions of the same world.
 
## The environment
 
<img src="images/grid_world.png" width="380" alt="6x6 grid with the agent, item, target and five obstacles">
 
The world is a custom [Gymnasium](https://gymnasium.farama.org/) environment on a 6x6 grid. The item, target and five obstacles are fixed, and the agent starts in a random free cell.
 
| | |
|---|---|
| **State** | Agent position and whether it is carrying the item (62 reachable states) |
| **Actions** | Right, up, left, down, pick up, drop off |
| **Rewards** | -1 per step, -20 for hitting an obstacle, +25 for the first pickup, +100 for delivery |
| **Episode ends** | On delivery, or after 50 steps |
 
In the **deterministic** world, every action succeeds. In the **stochastic** world, each action has a 10% chance of failing, and a failed action still costs a step.
 
## Results
 
Both algorithms used a learning rate of 0.01, a discount factor of 0.95, and epsilon decaying linearly from 1.0 to 0.1. They trained for 1,500 episodes in the deterministic world and 2,500 in the stochastic one.
 
| Deterministic | Stochastic |
|---|---|
| ![Training reward, deterministic world](images/q_learning_vs_sarsa_deterministic.png) | ![Training reward, stochastic world](images/q_learning_vs_sarsa_stochastic.png) |
 
- **Q-learning converged earlier than SARSA** in both worlds.
- **Q-learning delivered the item in all 10 greedy test episodes** in both worlds, scoring 110 to 116 in the deterministic world and 105 to 116 in the stochastic one.
- **SARSA delivered in 9 of 10** deterministic test episodes and hit the step limit in the other. It delivered in all 10 stochastic episodes, scoring 108 to 115.
- **The stochastic world took longer to learn**, with rewards levelling off after roughly 1,100 episodes.
 
## Hyperparameter tuning
 
Q-learning in the deterministic world, averaged over 10 greedy episodes with the same starting positions for every run:
 
| Discount factor | Episodes | Average reward |
|---:|---:|---:|
| **0.95** | **1,500** | **112.5** |
| 0.40 | 1,500 | -0.4 |
| 0.75 | 1,500 | 48.1 |
| 0.98 | 1,500 | 112.5 |
| 0.95 | 500 | -37.5 |
| 0.95 | 1,000 | 96.0 |
| 0.95 | 2,000 | 112.5 |
 
A low discount factor makes the agent undervalue the distant delivery reward. Going beyond 0.95 or 1,500 episodes gave no further gain.
 
## Files
 
| File | Contents |
|---|---|
| `warehouse_robot.ipynb` | Both grid worlds, Q-learning, SARSA and tuning |
| `q_table_deterministic_best.pkl`, `q_table_stochastic_best.pkl` | Trained Q-learning tables |
 
## Run it
 
```bash
pip install -r requirements.txt
jupyter notebook
```
 
Open `warehouse_robot.ipynb` and run all cells. Training is not seeded, so results will vary slightly between runs.
 
## Credits
 
The agent classes follow the structure of Gymnasium's [Blackjack Q-learning tutorial](https://gymnasium.farama.org/tutorials/training_agents/blackjack_q_learning/). The environments, training and analysis are by Aria Orni.
 
