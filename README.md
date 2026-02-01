# 🚇 London Underground Journey Planner & Network Optimizer

A comprehensive graph-based system designed to optimize pathfinding and analyze network redundancy for the London Underground. This project demonstrates advanced proficiency in **Graph Theory**, **Algorithm Analysis**, and **Data Analytics**.

---

## 📌 Project Overview

This system utilizes real-world London Underground data to solve complex routing and infrastructure problems. Developed as a collaborative effort for the **Advanced Algorithms and Data Structures (COMP1828)** module at the **University of Greenwich**.

### 🔍 Core Functionalities
* **Shortest Path Calculation:** Finds the most efficient route between any two stations based on journey duration (minutes) or the number of stops.
* **Network Redundancy Analysis:** Identifies non-essential line sections that can be closed while maintaining 100% station connectivity.
* **Scalability Testing:** Measures performance across artificial networks of up to 2,000 stations to verify theoretical time complexity.
* **Commuter Analytics:** Processes over 78,000 unique journey combinations to visualize network-wide travel patterns.

---

## 🛠️ Algorithmic Implementation

### 1. Dijkstra’s Algorithm (Shortest Path)
* **Objective:** Find the quickest route or the path with the fewest transfers.
* **Optimization:** Used an **Adjacency List** data structure for fast access to neighbors in sparse tube networks.
* **Validation:** Programmatic results were verified against manual pen-and-paper executions to ensure 100% accuracy.

### 2. Kruskal’s Algorithm (Minimum Spanning Tree)
* **Objective:** Identify redundant line sections for potential closure using a Minimum Spanning Tree (MST).
* **Impact:** Identified that closing redundant edges can increase the maximum network journey time from 111 to 124 minutes.

---

## 📊 Technical Insights

* **Empirical Complexity:** Time-complexity graphs confirm performance patterns aligning with theoretical Big-O expectations.
* **Network Trends:** Histograms reveal a peak journey duration of 25–35 minutes, supporting the network's design for quick urban transit.
* **The "Longest" Path:** Identified the longest unique route: **Upminster to Chesham** (111 minutes).

---

## 👥 Authors & Collaboration
This project was successfully completed by **Group 76**:
* **Hamza Ali Khan**
* **Jazmyne Hisole** (Group Leader)
* **Hanzla Ilyas**
* **Panagiotis Petsallari**
* **Landa Saeed**
* **Ravi Teja Pingili**

---

## 📂 Repository Structure
* `/Source_Code`: Python implementations for Tasks 1–4.
* `/Data`: London Underground dataset (Excel).
* `/Report`: Full technical PDF documenting proofs and performance metrics.

---

## 🔗 Connect with Me
🚀 **GitHub:** [https://github.com/hamza-ali-khan](https://github.com/hamza-ali-khan)  
💼 **LinkedIn:** [https://www.linkedin.com/in/hamza-ali-khan-69116820b/](https://www.linkedin.com/in/hamza-ali-khan-69116820b/)

---
*Note: This implementation strictly adheres to the CLRS (Cormen et al., 2022) algorithmic framework.*
