<div align="center">

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=3000&pause=1000&center=true&vCenter=true&width=650&lines=Hi%2C+I+am+Aditya+Goyal;C%2B%2B+%7C+Python+%7C+Algorithms;Learning+open+source+by+fixing+real+bugs)

**C++20 • Python • Algorithms • Data Structures • Open Source**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/aditya-goyal-2ba0a13a5)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adityagoyal681@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/adityaa925)

</div>

---

## 👨‍💻 About Me

Second-year B.Tech CSE student (batch 2025–2029) at **JMIT (Seth Jai Parkash Mukand Lal Institute of Engineering and Technology)**, Kurukshetra University. I build with C++ and Python, and I like measuring how algorithms behave instead of only reading about them.

- 🔭 **Now:** fixing correctness bugs in [QuTiP](https://github.com/qutip/qutip) and [Matplotlib](https://github.com/matplotlib/matplotlib)
- 🌱 **Interests:** shortest-path algorithms (BFS, Dijkstra, A*), algorithm analysis, efficient data structures
- 🎯 **Next:** preparing for GSoC 2027
- 🔎 **Looking for:** a summer research internship in algorithms and related areas

## 🌍 Open Source

**6 pull requests** across QuTiP and Matplotlib, all currently open.

| Pull request | Contribution |
|---|---|
| [qutip#3251](https://github.com/qutip/qutip/pull/3251) | Tests for `continuous_variables` and a fix to the operator order in its docstring |
| [qutip#3244](https://github.com/qutip/qutip/pull/3244) | Fix for ESPRIT missing delayed peaks in correlation functions |
| [qutip#3233](https://github.com/qutip/qutip/pull/3233) | Fix for spectrum `pi`/`solve` solvers at zero frequency |
| [qutip#3224](https://github.com/qutip/qutip/pull/3224) | `spin_state` now raises `ValueError` for an invalid `m`, with tests |
| [qutip#3219](https://github.com/qutip/qutip/pull/3219) | Numerically safer thermal Floquet calculation using `expm1` |
| [matplotlib#32862](https://github.com/matplotlib/matplotlib/pull/32862) | Fix for `contourf` auto levels not covering the data minimum |

## 🚀 Projects

### 🎬 [AgentOS](https://github.com/adityaa925/agentos)
Local, human-in-the-loop pipeline that takes a topic to a YouTube-ready Hindi video.

**Pipeline:** Research → Hook → Script + fact check → Voice → Images → Render → Music → QA → Metadata → Upload

- **Human approval gates** for facts, hook, script, voice cost, images, final video and policy checklist
- **Resumable runs:** SQLite and LangGraph checkpoints let a crashed run continue without buying finished paid work again
- **Cost control:** budget guard, and a `STOP` file that halts workers and blocks uploads
- **LLM fallback:** Gemini → Groq → Mistral, pausing the run if all quotas are exhausted
- **Safe uploads:** never automatic, private by default, and require typing `UPLOAD`
- **Offline demo mode** with fake providers, plus a local React dashboard and a CLI

`Python` `FastAPI` `LangGraph` `SQLite` `Typer` `React` `TypeScript` `Vite` `Remotion` `FFmpeg` `Gemini` `Groq` `ElevenLabs`

---

### 🗺️ [Pathfinding Benchmarker](https://github.com/adityaa925/pathfinding-benchmarker)
Header-only C++20 study of BFS, Dijkstra and A* and the open-list data structures behind them, with 547 tests.

- **Heaps compared:** `std::priority_queue`, binary heap, 4-ary heap and indexed binary heap with decrease-key
- **Heuristics:** Manhattan, Euclidean and Octile (8-connected grids)
- **Inputs:** grids with 0–40% obstacles, sparse random graphs up to 10⁶ nodes, and DIMACS road networks
- **Metrics:** nodes expanded, runtime and peak memory, exported to CSV with Python plots

**Sample result** (1024×1024 grid, 20% obstacles, binary heap):

| Algorithm | Nodes expanded | Mean time |
|---|---|---|
| A* (Manhattan) | ~65,000 | 13.4 ms |
| BFS | ~837,000 | 34.7 ms |
| Dijkstra | ~837,000 | 119.8 ms |

`C++20` `CMake` `Python`

---

### 📊 [Sorting Benchmarker](https://github.com/adityaa925/sorting-benchmarker)
C++20 suite that compares sorting algorithms across data distributions and input sizes.

- **Algorithms:** Bubble, Insertion, Merge and Quick Sort variants (including 3-way), against `std::sort` and `std::stable_sort`
- **Distributions:** random, sorted, reverse sorted, nearly sorted and high duplicates
- **Method:** warm-up runs, then mean, median and standard deviation over repeated runs
- **Metrics:** execution time, comparison counts and swap counts
- **Output:** console tables, CSV, JSON and interactive Chart.js reports

`C++20` `CMake` `Chart.js` `HTML`

---

### 🧱 [Data Structures Library](https://github.com/adityaa925/data-structure)
Header-only containers built from scratch and benchmarked against the STL.

| Container | Design |
|---|---|
| `DynamicArray` | Contiguous raw buffer, 1.5x growth, random access |
| `LinkedList` | Doubly linked with a sentinel node |
| `Stack` | Adapter over a configurable container |
| `Queue` | Growable circular ring buffer |

- Manual memory management with placement `new`, and Rule of 5 support
- STL-compatible iterators that work with `<algorithm>` and range-based `for`
- Unit tests and sanitizer builds

`C++20` `CMake`

---

### 🛒 Durga Bartan Store
Online storefront for my family's kitchenware shop in Mathana, Kurukshetra.

- Product catalogue with categories, search, product pages and a brands page
- Cart and checkout with Cash on Delivery
- Admin panel to add, edit and delete products
- Express REST API with JSON file storage

`React` `Vite` `React Router` `Node.js` `Express`

## 🧪 Hackathon Work

- **CryptoLens (SIH 2026, Team Leader):** solution design for finding and inventorying cryptographic assets (CBOM) to plan post-quantum migration
- **LadderLens (in progress):** benchmark comparing batched Merkle Tree Ladder signing with per-record post-quantum signing for DNS

## 📄 Research

**A Lightweight GRU-Based Approach for Short-Term Traffic Forecasting in Vehicular Cloud-Based Intelligent Transportation Systems**
Corresponding author, with Er. Mukesh Kumar (JMIT). *Under review.*

## 🏆 Achievements

- 🎓 CGPA **9.27** (Sem 1: 8.9, Sem 2: 9.64)
- ⚔️ Codeforces rating **1290**
- 🥇 Winner, JMIT Hackathon 2K26
- 👥 Team Leader, SIH 2026

<details>
<summary><b>Education and more</b></summary>

- Class 12: 2nd rank in school (GMSSSS)
- Class 10: 85% (Aggarsain Public School)
- Qualified JEE Main
- AI Skills Passport (EY and Microsoft)
- Coordinator, Heritage Club and Current Mania Club

</details>

## 🛠️ Tech Stack

![Skills](https://skillicons.dev/icons?i=cpp,python,cmake,fastapi,sqlite,react,ts,vite,nodejs,express,js,html,css,git,github,arduino&perline=8)

Also: DSA, blockchain fundamentals

## 📊 GitHub Stats

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=adityaa925&show_icons=true&theme=tokyonight)
![Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=adityaa925&layout=compact&theme=tokyonight)

![Streak](https://streak-stats.demolab.com?user=adityaa925&theme=tokyonight)

</div>
