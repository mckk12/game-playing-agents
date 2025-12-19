# 🎮 Game Playing Agents

This repository presents a collection of game-playing agents designed using classical AI techniques. It focuses on search-based decision-making supported by heuristic evaluation functions and the Minimax algorithm enhanced with Alpha-Beta pruning. The project explores how domain-specific heuristics influence agent performance across deterministic, turn-based board games. ✨🧠

## ♟️ Implemented Games

### ♔ Chess
- Alpha-Beta pruning with a multi-component heuristic.
- Evaluation includes: ⚖️ material balance, 🚶 mobility, 🧱 pawn structure, 👑 king safety, 🗺️ board control, and ⚔️ tactical threats.
- Capable of competing against a stochastic (random) opponent. 🎲

### 🐯 Jungle (Dou Shou Qi)
- Complete rule-based implementation of the traditional Jungle board game.
- Alpha-Beta search with heuristics emphasizing piece strength and proximity to the opponent’s den. 🦁🏯
- Random playout simulations to estimate move quality. 🎲

### ⚫⚪ Reversi (Othello)
- Alpha-Beta-based agent with positional and mobility-oriented heuristics.
- Evaluation considers: 📐 corner occupancy, 🧱 edge stability, 🔢 disc count, and ♟️ move availability.
- Multithreaded simulations for improved experimental efficiency and statistical reliability. ⚡🧵

## 🧠 Methods & Techniques
- Minimax decision-making
- Alpha-Beta pruning for search space reduction
- Domain-specific heuristic evaluation functions
- Game state simulation and forward modeling
- Comparative analysis between random and heuristic-based agents

## 🛠️ Technical Requirements
- Python 3.x 🐍
- Standard Python libraries 📦
- python-chess library (required exclusively for the Chess agent) ♟️

## 🎯 Project Motivation
The goal is to explore classical AI approaches to game-playing agent design without machine learning or data-driven training. Emphasis is on heuristic construction, search optimization, and strategic reasoning within well-defined game environments.

## ▶️ Execution
Run each game module independently using the Python interpreter:

```bash
python chess_agent.py
python jungle.py
python reversi.py
```

## 📝 Additional Notes
- Heuristic parameters were selected empirically and may be further refined. 🔧
- Agents are deterministic unless randomness is explicitly introduced for evaluation. 🎲
- The project deliberately avoids learning-based methods in favor of interpretable, search-driven solutions. 📖
