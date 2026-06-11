# **Rubik's Cube Solver**

A C++ implementation of a Rubik's Cube solver using multiple search algorithms including Korf's IDA* Algorithm.

**[Korf's Research Paper](https://cdn.aaai.org/AAAI/1997/AAAI97-109.pdf)**

## Overview
- Modeled a virtual **Rubik's Cube (3x3)** in 3 different representations using standard C++ data structures
- Achieved solving time **under 3 seconds** for a cube scrambled **8 times** using BFS, DFS, and IDDFS
- Implemented **Korf's IDA* Algorithm** with a Corner Pattern Database heuristic, solving a cube scrambled **13 times in under 10 seconds**

## Cube Representations
- **3D Array** — intuitive face/row/col indexing
- **1D Array** — flattened for better cache performance
- **Bitboard** — compact bit-level storage for fast hashing and state comparison

## Algorithms Implemented
- **BFS** — optimal solution, high memory usage
- **DFS** — memory efficient, not always optimal
- **IDDFS** — combines benefits of BFS and DFS
- **IDA\*** — heuristic-guided search using Corner Pattern Database

## Key Concepts
- Object-Oriented Design with abstract base classes and inheritance
- Custom hash functions for unordered_map with cube states
- Pattern Database precomputation and file I/O
- Permutation indexing using nibble arrays

## *Tech Stack*
C++14, CMake