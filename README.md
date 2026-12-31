# Artificial Intelligence Lab, CYS-241L

The index of my AI lab work at UET Lahore. Each lab listed here has its own repository with code, tests and results.

**Abdullah Haider** · 2025(S)-CYS-69 · Section B · Department of Cyber Security · Instructor: Hafiz Muhammad Mubashar Imran

## Projects

| Project | What it does | Status |
|---|---|---|
| [VoiceGuard](https://github.com/Abdullah1018961/voiceguard) | Controls a Windows laptop by voice with a small CNN, with a speaker check tested against strangers and replayed audio | [![CI](https://github.com/Abdullah1018961/voiceguard/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/voiceguard/actions) |
| [Tic-Tac-Toe AI](https://github.com/Abdullah1018961/ai-project-tic-tac-toe-minimax) | Desktop game against a minimax AI that never loses, checked against every possible game | [![CI](https://github.com/Abdullah1018961/ai-project-tic-tac-toe-minimax/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-project-tic-tac-toe-minimax/actions) |

## Labs

| Lab | Topic | Status |
|---|---|---|
| [Lab 05](https://github.com/Abdullah1018961/ai-lab-05-dijkstra-astar) | Dijkstra and A*: attack paths with MITRE ATT&CK and minimum cut, malware spread, road routes | [![CI](https://github.com/Abdullah1018961/ai-lab-05-dijkstra-astar/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-lab-05-dijkstra-astar/actions) |
| [Lab 06](https://github.com/Abdullah1018961/ai-lab-06-naive-bayes-spam) | Naive Bayes spam detection, by hand and with scikit-learn | [![CI](https://github.com/Abdullah1018961/ai-lab-06-naive-bayes-spam/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-lab-06-naive-bayes-spam/actions) |
| [Lab 08](https://github.com/Abdullah1018961/ai-lab-08-greedy-search) | Greedy algorithms, and Greedy Best-First Search against A* | [![CI](https://github.com/Abdullah1018961/ai-lab-08-greedy-search/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-lab-08-greedy-search/actions) |
| [Minimax lab](https://github.com/Abdullah1018961/ai-lab-minimax-alpha-beta) | Minimax and alpha-beta pruning on a game tree | [![CI](https://github.com/Abdullah1018961/ai-lab-minimax-alpha-beta/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-lab-minimax-alpha-beta/actions) |
| [Lab 11](https://github.com/Abdullah1018961/ai-lab-11-airbnb-data-cleaning) | Cleaning 48,895 NYC Airbnb listings with pandas | [![CI](https://github.com/Abdullah1018961/ai-lab-11-airbnb-data-cleaning/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-lab-11-airbnb-data-cleaning/actions) |
| [Lab 12](https://github.com/Abdullah1018961/ai-lab-12-airbnb-machine-learning) | Regression, classification and clustering on the cleaned listings, plus an improved version with location | [![CI](https://github.com/Abdullah1018961/ai-lab-12-airbnb-machine-learning/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah1018961/ai-lab-12-airbnb-machine-learning/actions) |

Labs 1 to 4, 7, 9 and 10 are not included, and the number of the minimax lab is not recorded. Lab 06 has no full-dataset results yet, because its dataset is not available here.

## Run any of them

```bash
git clone https://github.com/Abdullah1018961/<repository>.git
cd <repository>
pip install -r requirements.txt pytest
pytest
```

Each README explains the method, the results and the limits of that lab.
