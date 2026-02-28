CS 370 – Pirate Intelligent Agent (Reinforcement Learning)

Project Overview

In this project, I implemented a Deep Q-Learning (DQN) agent to solve a pathfinding problem in a treasure hunt game environment. The goal of the intelligent agent (pirate NPC) was to navigate a maze-like environment and locate the treasure before the human player.

I was provided with starter code that defined:
The maze environment
The reward structure
State representation
A partially implemented training framework

I developed and modified:

The Q-learning training loop
The neural network model for approximating Q-values
The experience replay mechanism
The epsilon-greedy exploration strategy
Performance tracking and convergence logic
This project required debugging model instability, tuning hyperparameters (epsilon decay, epochs, memory size), and ensuring the agent learned an optimal policy rather than memorizing movements.

Connecting to Computer Science

What Do Computer Scientists Do and Why Does It Matter?
Computer scientists design systems that solve complex problems through structured logic, algorithms, and computational models. In this project, I applied artificial intelligence principles to create an autonomous decision-making system capable of learning from experience.
This matters because intelligent systems are used in real-world domains such as:
Robotics navigation
Game AI
Autonomous vehicles
Resource optimization systems
Decision-support tools
Reinforcement learning enables systems to adapt dynamically rather than relying on rigid, rule-based logic.

How I Approach Problems as a Computer Scientist

This course strengthened my ability to:
Break large problems into smaller components (state, action, reward, policy)
Identify algorithmic strategies (Q-learning vs. policy gradient methods)
Analyze training behavior and model convergence
Debug systematically using performance metrics
Iterate through experimentation rather than guessing
Instead of focusing only on code syntax, I learned to think in terms of:
State spaces
Reward optimization
Model generalization
Exploration vs. exploitation tradeoffs

Ethical Responsibilities

As an AI developer, I have responsibilities to both end users and organizations:
Ensure transparency in how models make decisions
Prevent biased or harmful training data from influencing outcomes
Avoid overfitting or deploying unreliable systems
Consider unintended consequences of autonomous systems
Reinforcement learning systems act based on reward signals. Poor reward design can lead to unintended behavior. Developers must carefully evaluate how objectives are defined and validated before deployment.

Skills Demonstrated

Deep Q-Learning implementation
Neural network design for function approximation
Experience replay memory
Hyperparameter tuning
AI debugging and performance analysis
Ethical evaluation of intelligent systems
