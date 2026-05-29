# Reinforcement Learning Course

This workspace contains a full set of standalone Python notebooks for learning reinforcement learning end-to-end.

Each notebook is a complete module with theory, code, experiments, and practical exercises.

Notebooks:

1. `01_RL_Fundamentals.ipynb` - RL concepts, MDPs, rewards, policies, and basic Gym interaction.
2. `02_Tabular_Learning.ipynb` - Dynamic programming, Monte Carlo, TD(0), SARSA, and Q-learning.
3. `03_Policy_Gradients.ipynb` - Policy parameterization, REINFORCE, baselines, and advantage estimation.
4. `04_Actor_Critic_and_DQN.ipynb` - Actor-Critic, A2C, DQN, replay buffers, and target networks.
5. `05_OnPolicy_OffPolicy.ipynb` - Comparison of on-policy vs off-policy algorithms, PPO overview.
6. `06_Continuous_Actions.ipynb` - DDPG, TD3, SAC, and continuous control environments.
7. `07_Model_Based_RL.ipynb` - Dyna-Q, model learning, planning, and a simple world model.
8. `08_Advanced_Topics.ipynb` - Exploration, intrinsic reward, multi-agent RL, transfer learning.
9. `09_Practical_Projects.ipynb` - Project templates, training pipelines, evaluation, and custom environments.

## How to use

Open each notebook in order and run the cells sequentially. The notebooks are self-contained and include setup, explanations, and exercises.

## LinkedIn post automation

This repo includes a helper script and a scheduled GitHub Action to generate LinkedIn post drafts from each notebook:

- `generate_linkedin_post_drafts.py`: extracts notebook titles and generates `linkedin_post_drafts.md`
- `.github/workflows/generate_linkedin_post_drafts.yml`: runs weekly and commits refreshed drafts back to the repo

To use it locally:

1. Open a terminal in the repo root.
2. Run `python generate_linkedin_post_drafts.py`.
3. Update the generated `linkedin_post_drafts.md` with your GitHub repo link and LinkedIn messaging.
4. Schedule the posts through your preferred LinkedIn scheduler using the draft text.

## First contribution
This repository is designed around `01_RL_Fundamentals.ipynb` as the foundational notebook. It includes:

- a learner-friendly introduction to RL concepts
- a complete CartPole example with exploration and visualization
- a tabular FrozenLake Q-learning workflow
- evaluations that compare learned and random policies

The notebook is ready to be shared as the first contribution in `RL_fundamentals`.
