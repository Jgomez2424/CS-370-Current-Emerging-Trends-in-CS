# CS 370: Current and Emerging Trends in Computer Science

This repository contains my work from CS 370 at Southern New Hampshire University. The featured artifact is **Gomez_Joseph_ProjectTwo.ipynb**, a Jupyter Notebook in which I trained a pirate intelligent agent to find the treasure in a maze using deep Q-learning.

## Project Overview: Pirate Intelligent Agent

&emsp;&emsp;The goal of this project was to create a non-player character (NPC) for a treasure hunt game. The pirate agent had to learn to navigate an 8 × 8 maze of open paths and walls and reach the treasure before the human player. This is a pathfinding problem, and I solved it with deep Q-learning, which combines reinforcement learning with a neural network.

### What code was I given?

&emsp;&emsp;I was given two Python classes and a starter notebook. **TreasureMaze.py** defined the environment: the maze as a matrix, the four actions (left, up, right, down), the reward system, and the rules for winning or losing a game. **GameExperience.py** stored the agent's past experiences (state, action, reward, next state, and whether the game ended) and produced training batches from them. The starter notebook included the maze, a function to display the maze, the `play_game()` and `completion_check()` functions for testing the agent, the `build_model()` function that creates the neural network, a `train_step()` function, and the exploration hyperparameters.

### What code did I create?

&emsp;&emsp;I wrote the body of the `qtrain()` function, which is the deep Q-learning algorithm that trains the pirate. In each epoch, my code starts the pirate on a random free cell so it learns to reach the treasure from anywhere in the maze. It then uses an epsilon-greedy strategy: the agent takes a random valid action to explore, or picks the action with the highest predicted Q-value to exploit what it has already learned. Each move is stored in experience replay, and the network is trained on random batches of past experiences. A target network is updated every 50 epochs to keep the learning targets stable. My code also tracks the win rate over recent games, reduces exploration once the pirate wins consistently, and stops training once the win rate reaches 100% and the agent passes the completion check from every free cell.

&emsp;&emsp;Along the way, I found and worked around a subtle bug. The game status string `'not_over'` is truthy in Python, so treating it as a "done" flag would have marked every move as the end of a game. I stored a true/false `game_over` value instead, so the Bellman equation would correctly add future rewards. I also set random seeds so the results can be reproduced, recorded the loss and win rate for each epoch, and added a chart that shows the agent's training progress. The agent reached a 100% win rate and passed the completion check at epoch 448.

## Reflection

### What do computer scientists do, and why does it matter?

&emsp;&emsp;Computer scientists turn real problems into models that a computer can solve, and then they design, build, and test the algorithms that solve them. In this course, that meant turning a maze into states, actions, and rewards that an agent could learn from, and doing the same for image classification and the cartpole balancing problem. This work matters because the same techniques reach far beyond games. Reinforcement learning and neural networks are used in robotics, medical imaging, logistics, recommendation systems, and the discovery of faster algorithms. As AI shapes more of the decisions that affect people's lives, the people who build these systems have a large influence on whether the technology is accurate, efficient, and fair.

### How do I approach a problem as a computer scientist?

&emsp;&emsp;I start by defining the problem clearly and identifying what I am given, what I need to produce, and how I will measure success. For the pirate agent, success had a precise definition: a 100% win rate and a passed completion check from every free cell. Next, I break the problem into smaller parts, such as exploration, memory, training, and evaluation, and build each one step by step. I then test, read the output carefully, and adjust. This project taught me that a result can look successful before it truly is. The win rate reached 100% before the agent could actually solve the maze from every starting point, which is why a thorough final check matters. When results don't make sense, I investigate the cause, as I did with the `'not_over'` bug, instead of only adjusting settings until the numbers look right.

### What are my ethical responsibilities to the end user and the organization?

&emsp;&emsp;My responsibility to end users is to build systems that are safe, fair, and transparent and that respect their privacy. In this course, I studied how biased training data can lead a model to treat groups of people unfairly, how laws like the GDPR protect personal data, and how a poorly designed reward can teach an AI system to satisfy its goal in a harmful or unintended way. That means I should collect only the data a system truly needs, test models for bias before deployment, explain how they make decisions, and keep humans involved in high-stakes outcomes. My responsibility to the organization is to be honest about what a system can and cannot do, to document my work so others can maintain and audit it, and to raise concerns early instead of shipping something that could harm users or the organization's reputation. Ultimately, protecting users and serving the organization are the same goal, because trustworthy technology is what keeps both people and businesses safe.
