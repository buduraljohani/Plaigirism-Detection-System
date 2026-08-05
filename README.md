<div align="center">

# 🕵️ Plagiarism Detection System

### Detecting textual similarity to identify possible plagiarism using Naive & Rabin-Karp string matching algorithms

[![Python](https://img.shields.io/badge/Python-100%25-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Course](https://img.shields.io/badge/CS315-Algorithm%20Design%20%26%20Analysis-blueviolet)]()
[![Status](https://img.shields.io/badge/status-completed-brightgreen)]()
[![License](https://img.shields.io/badge/license-MIT-lightgrey)]()

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Algorithms](#-algorithms)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [How to Use](#-how-to-use)
- [Complexity Comparison](#-complexity-comparison)
- [Sample Output](#-sample-output)
- [Team](#-team)
- [Course Information](#-course-information)

---

## 📖 Overview

This project detects **how similar two texts are** in order to identify possible plagiarism. It works by **comparing a submission file against a selected reference document** across three subject domains — **Scientific**, **Literature**, and **Academic** — and reports a similarity score between them.

Two different string-matching strategies are implemented and benchmarked against each other to compare **correctness vs. performance** as input size grows.

---

## 🧮 Algorithms

| File | Approach | Description |
|---|---|---|
| `algorithm1.py` | **Naive Approach** | Brute-force substring/pattern comparison — checks for matches character by character across the text |
| `algorithm2.py` | **Optimized Approach — Rabin-Karp** | Uses rolling hash values to compare substrings in average-case linear time, making it significantly faster on large documents |

Both implementations solve the same problem — measuring textual overlap between a submitted document and a reference document — but are used to demonstrate the real-world impact of algorithmic optimization taught in **CS315 (Algorithm Design & Analysis)**.

---

## 🗂️ Dataset

Located in the [`/DataSet`](./DataSet) folder, texts are organized by **size** and **subject** to test the algorithms under different conditions:

| Size | Approx. Character Count |
|---|---|
| **Small** | ~1,200 – 1,700 characters |
| **Medium** | ~4,000 – 5,000 characters |
| **Large** | ~22,000 – 30,000 characters |

**Subjects covered:**
- 🎓 Academic
- 📚 Literature
- 🔬 Science

This combination of 3 sizes × 3 subjects allows both algorithms to be tested and timed across 9 distinct scenarios, from short excerpts to full-length documents.

---

## 📁 Project Structure

```
Plagiarism-Detection-System/
│
├── DataSet/
│   ├── Academic/      -- small / medium / large academic text samples
│   ├── Literature/     -- small / medium / large literature text samples
│   └── Science/        -- small / medium / large scientific text samples
│
├── algorithm1.py        -- Naive plagiarism detection approach
├── algorithm2.py         -- Optimized approach (Rabin-Karp)
└── README.md
```

---

## ▶️ How to Use

1. **Choose the algorithm** you want to run — `algorithm1.py` (Naive) or `algorithm2.py` (Rabin-Karp).
2. **Set the desired dataset size** by changing the `DataSet_Size` variable in the code to one of:
   ```python
   DataSet_Size = "small"    # ~1200-1700 characters
   DataSet_Size = "medium"   # ~4k-5k characters
   DataSet_Size = "large"    # ~22k-30k characters
   ```
3. **Set the desired subject** by changing the `Subject` variable to one of:
   ```python
   Subject = "Academic"
   Subject = "Literature"
   Subject = "Science"
   ```
4. **Run the chosen program:**
   ```bash
   python algorithm1.py
   # or
   python algorithm2.py
   ```
5. The program compares the submission file against the selected reference document and outputs a similarity/plagiarism result.

---

## ⚡ Complexity Comparison

| Aspect | Naive Approach | Rabin-Karp Approach |
|---|---|---|
| **Core idea** | Direct character-by-character comparison | Rolling hash comparison of substrings |
| **Average time complexity** | O(n·m) | O(n + m) *(average case)* |
| **Worst-case time complexity** | O(n·m) | O(n·m) *(with hash collisions)* |
| **Best suited for** | Small text samples | Medium to large text samples |

Where `n` = length of the reference text and `m` = length of the pattern/submission being checked.

> 📊 Running both algorithms across the small/medium/large datasets makes the performance gap between the naive and optimized approaches clearly visible as input size increases — the core learning objective of this project.

---

## 📊 Sample Output

> Add a short example of the program's console output here, e.g.:
> ```
> Comparing submission.txt against reference_academic_large.txt...
> Similarity Score: 78.4%
> Possible Plagiarism Detected: YES
> Execution Time: 0.032s
> ```

---

## 👥 Team

- Sarah
- Marah
- Budur
- Elaf
- Lama

## 🎓 Course Information

- **Course:** CS315 — Algorithm Design & Analysis
- **Section:** #5262
- **Instructor:** Dr. Renad

---

If you found this project useful, consider giving it a ⭐!
