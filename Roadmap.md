### Welcome to the Quantum Katas roadmap!

This page contains a rough outline of the topics we'd like to cover in this project, and tracks the status of work on them. In the long run we intend for the Quantum Katas to be a proper companion for any introduction to quantum computing course, but there is a lot of work to be done to get there. The list is by no means final, and we welcome any contributions to the project!

| Topic | Status |
| :---- | :----: |
| **Introduction to Q#** |
| Classical language features | :white_large_square: |
| Defining quantum operations *(includes adjoint and controlled syntax)* | :white_large_square: |
| Debugging and testing (tutorial) | :white_large_square: |
| | 
| **Quantum Computing Concepts: Qubits and Gates** |
| [Complex arithmetic (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/ComplexArithmetic) | :heavy_check_mark: |
| [Linear algebra (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/LinearAlgebra) | :heavy_check_mark: |
| [Qubit (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/Qubit) | :heavy_check_mark: |
| [Single-qubit gates (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/SingleQubitGates) | :heavy_check_mark: |
| [Basic gates (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/BasicGates) | :heavy_check_mark: |
| [Multi-qubit systems (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/MultiQubitSystems) | :heavy_check_mark: |
| [Multi-qubit gates (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/MultiQubitGates) | :heavy_check_mark: |
| [Superposition (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/Superposition) | :heavy_check_mark: |
| | 
| **Quantum Computing Concepts: Measurements** |
| Probability theory (tutorial) | :white_large_square: |
| Measurements (tutorial) | :white_large_square: |
| [Measurements (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/Measurements) | :heavy_check_mark: |
| [Joint (parity) measurements (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/JointMeasurements) | :heavy_check_mark: |
| |
| **Simple Algorithms** |
| [Random number generator (tutorial)](https://github.com/microsoft/QuantumKatas/tree/master/tutorials/RandomNumberGeneration) | :heavy_check_mark: |
| [Teleportation (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/Teleportation) | :heavy_check_mark: |
| [Superdense coding (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/SuperdenseCoding) | :heavy_check_mark: |
| |
| **Quantum Oracles and Simple Oracle Algorithms** |
| Introduction to quantum oracles (tutorial) | :white_large_square: |
| [Deutsch-Jozsa algorithm (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/ExploringDeutschJozsaAlgorithm) | :heavy_check_mark: |
| [Deutsch-Jozsa and Bernstein-Vazirani algorithms (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/DeutschJozsaAlgorithm) | :heavy_check_mark: |
| [Simon's algorithm (in progress)](https://github.com/microsoft/QuantumKatas/pull/327) | :hourglass_flowing_sand: |
| [Simon's algorithm (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/SimonsAlgorithm) | :heavy_check_mark: |
| |
| **Grover's Algorithm** |
| Implementing Grover's algorithm (tutorial) | :white_large_square: |
| [Implementing Grover's algorithm (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/GroversAlgorithm) | :heavy_check_mark: |
| [Exploring Grover's algorithm (tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/tutorials/ExploringGroversAlgorithm) | :heavy_check_mark: |
| [Using Grover's algorithm for solving SAT problems (kata)](https://github.com/Microsoft/QuantumKatas/blob/master/SolveSATWithGrover) | :heavy_check_mark: |
| [Using Grover's algorithm for solving graph coloring problems (kata)](https://github.com/microsoft/QuantumKatas/blob/master/GraphColoring) | :heavy_check_mark: |
| Using Grover's algorithm for solving cryptarithms | :white_large_square: |
| Using Grover's algorithm for database search (and why it is not a good idea) | :white_large_square: |
| Using Grover's algorithm for solving knapsack problem [(discuss)](https://github.com/microsoft/QuantumKatas/issues/416) | :hourglass_flowing_sand: |
| |
| **Tools and libraries/Building up to Shor's algorithm** |
| [Quantum Fourier transform (kata)](https://github.com/microsoft/QuantumKatas/blob/master/QFT) | :heavy_check_mark: |
| QFT-based quantum arithmetic | :white_large_square: |
| [Quantum phase estimation (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/PhaseEstimation) | :heavy_check_mark: |
| Iterative phase estimation | :white_large_square: |
| Quantum counting [(in progress)](https://github.com/microsoft/QuantumKatas/pull/168) | :hourglass_flowing_sand: |
| Shor's algorithm [(discuss)](https://github.com/Microsoft/QuantumKatas/issues/37) | :hourglass_flowing_sand: |
| |
| **Reversible computing** |
| [Truth tables (kata)](https://github.com/microsoft/QuantumKatas/blob/master/TruthTables) | :heavy_check_mark: |
| [Quantum ripple-carry adder (kata)](https://github.com/microsoft/QuantumKatas/blob/master/RippleCarryAdder) | :heavy_check_mark: |
| |
| **Entanglement Games** |
| [CHSH game (kata)](https://github.com/Microsoft/QuantumKatas/blob/master/CHSHGame) | :heavy_check_mark: |
| [GHZ game (kata)](https://github.com/Microsoft/QuantumKatas/blob/master/GHZGame) | :heavy_check_mark: |
| [Mermin-Peres magic square game (kata)](https://github.com/Microsoft/QuantumKatas/blob/master/MagicSquareGame) | :heavy_check_mark: |
| |
| **Quantum Cryptography** |
| [Quantum key distribution - BB84 protocol (kata/tutorial)](https://github.com/microsoft/QuantumKatas/blob/master/KeyDistribution_BB84) | :heavy_check_mark: |
| Quantum key distribution - E91 protocol | :white_large_square: |
| |
| **Quantum Error Correction** |
| [Bit flip code (kata)](https://github.com/Microsoft/QuantumKatas/tree/master/QEC_BitFlipCode) | :heavy_check_mark: |
| Sign flip code [(discuss)](https://github.com/microsoft/QuantumKatas/issues/412) | :hourglass_flowing_sand: |
| Shor code [(discuss)](https://github.com/microsoft/QuantumKatas/issues/412) | :hourglass_flowing_sand: |
| Steane code | :white_large_square: |
| |
| **Bonus Topics** |
| [Distinguish several unitaries (kata)](https://github.com/microsoft/QuantumKatas/blob/master/DistinguishUnitaries) | :heavy_check_mark: |
| [Implement a unitary with a certain pattern of zero/non-zero elements (kata)](https://github.com/Microsoft/QuantumKatas/blob/master/UnitaryPatterns) | :heavy_check_mark: |
| Hidden shift problem [(in progress)](https://github.com/Microsoft/QuantumKatas/pull/83) | :hourglass_flowing_sand: |
