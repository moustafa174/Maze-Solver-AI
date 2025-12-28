Intelligent Systems Final Project - Maze Solver 
University: Pharos University in Alexandria (PUA) 
Course: Intelligent Systems (A1201) 
Term: Fall 2025-2026 
Student Name: Moustafa Hosny Thabet, ID: 202404045
Dr. Lamiaa Said, TAs:Eng: Asmaa Ahmed
--------------------------------------------------------------------------
1. Project Overview
This project focuses on solving the Maze Problem. The objective is to find the most efficient path from a starting point to a designated goal while navigating through obstacles (walls).
--------------------------------------------------------------------------
2. Implemented Algorithms 
I have implemented six different AI search and optimization algorithms, each in a dedicated Jupyter Notebook (.ipynb): 

  1. Depth Limited Search (DLS): A version of DFS that stops exploring at a pre-defined depth to avoid infinite paths. (https://colab.research.google.com/drive/19y4nupEgvDHjJrQWlQZ7flVGF0cnYVF4?usp=sharing) 

  2. Best First Search: An informed search algorithm that uses a heuristic to prioritize paths that seem closest to the goal. (https://colab.research.google.com/drive/1DTxY1ZzSpmjDbOlOX9LoF5iYcWL-Gwfb?usp=sharing)

  3. Hill Climbing: A mathematical optimization technique which belongs to the family of local search algorithms. (https://colab.research.google.com/drive/1FVUZ9dUKMOTqoms3lpyx8KUfCvg7qaU-?usp=sharing)


  4. Minimax Algorithm: A decision-making algorithm typically used in game theory to find the optimal move. (https://colab.research.google.com/drive/1YmLSo5f0Bxue16cG06eeH-QdM4fxoFSH?usp=sharing)

  5. Alpha-Beta Pruning: An optimization technique for the minimax algorithm that reduces the number of nodes evaluated in the search tree. (https://colab.research.google.com/drive/13nN4wTUJbtF6hc9qlMXNBShV3niJMzYc?usp=sharing)
  
  6. Genetic Algorithm: A search heuristic inspired by the process of natural selection to evolve solutions over generations. (https://colab.research.google.com/drive/162Dr6Q9LnriPWzz5mxr1h_ntf630JMia?usp=sharing).
.
--------------------------------------------------------------------------
3. Comparative Analysis 17After testing all algorithms on the same maze configuration, here is the performance summary:
![Comparative Analysis Table](image.png)

Conclusion: For this specific problem, Best First Search is the most effective because it uses domain-specific knowledge (heuristics) to reach the goal directly.
--------------------------------------------------------------------------
4. Deliverables 
6 Jupyter Notebooks: One for each algorithm with detailed comments. 
Detailed Report: Documentation of the problem-solving process and algorithm logic. 
Comparative Analysis: Performance evaluation as shown above.