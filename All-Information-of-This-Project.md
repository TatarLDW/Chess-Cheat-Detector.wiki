# Welcome to Chess Cheat Detector Wiki

This wiki provides detailed documentation for the Chess Cheating Detection System.

## 📊 Features
- Player filtering
- Time-usage analysis (bullet/blitz/rapid aware)
- 9-in-1 visualizations (including time charts)
- Move-by-move analysis
- Pattern detection

# Example: Detecting a Cheater

## What a Cheater Looks Like

Here's an example of a clear cheating case detected by the system. The visualization below shows 22 games from a player who was using engine assistance.

## Red Flags Detected
![image](https://github.com/user-attachments/assets/f3382346-e430-49ef-bbff-87c9767e9f45)

### 1. Extremely High Accuracy (98.0%)
The player achieved an average of **98.0% accuracy** in each game. For context:
- **World Champions** average 85-95% accuracy
- **Grandmasters** average 80-85% accuracy
- **Club players** average 70-80% accuracy
- **98.0%** is statistically impossible for humans

### 2. Extremely High Suspicion Score (0.70)
The suspicion score of 0.70 indicates **HIGH RISK** of engine assistance:
- 0.0-0.2: Normal human play
- 0.2-0.4: Minor anomalies
- 0.4-0.6: Concerning patterns
- **0.6-0.8: SUSPICIOUS ← This player**
- 0.8-1.0: Very high suspicion

### 3. Unnatural Consistency
Notice how all data points are clustered together:
- No variation in performance
- Humans have good days and bad days
- Engines perform consistently every game

### 4. Unnatural Time Usage
Engine users often show tell-tale timing:
- Near-identical think time on every move (low time variance)
- Very fast moves on complex, non-obvious positions
- Fast + correct + non-forced = the strongest time signal

### 5. Risk Level Distribution
- **60% of games** fell into "High Suspicion" category
- Only a few low-risk games detected
- This indicates consistent cheating across almost all games

## Comparison: Cheater vs Normal Player

| Metric | Cheater (This Example) | Normal Player | What It Means |
|--------|------------------------|---------------|---------------|
| **Accuracy** | 98.0% | 45-85% | Humanly impossible |
| **Suspicion Score** | 0.70 | 0.2-0.4 | 3x higher than normal |
| **Consistency** | Near zero variation | 10-20% variation | Too perfect |
| **Time variance (CV)** | Very low (<0.3) | 0.5-1.0+ | Too uniform |
| **Risk Level** | 60% High | <20% High | Almost all games suspicious |

## Why This is Impossible for Humans

### Statistical Impossibility
Even playing against beginners, no human can maintain 98.0% accuracy:
- **Magnus Carlsen** (World Champion) peaks at 95-97% in his best games
- **Stockfish** (World's strongest engine) achieves 99.9% against humans
- **Statistical probability** of 20 games at 99.9% is effectively zero

### Real Human Example
Here's what a strong human player looks like:

```bash
Game 1: 85% accuracy, 1 blunder
Game 2: 72% accuracy, 3 mistakes  
Game 3: 91% accuracy, 0 blunders (good day)
Game 4: 68% accuracy, 2 blunders (bad day)
Average: 79% accuracy
Suspicion Score: 0.32 (LOW)
Time CV: 0.72 (normal variance)
```

## Quick Navigation
- [Installation Guide](Installation)
- [Usage Guide](Usage-Guide)
- [Algorithm Explanation](Algorithms-Explained)
- [Detection Factors](What-the-System-Actually-Detects)
- [Troubleshooting Guide](Troubleshooting)
- [FAQ](FAQ)

# Installation Guide

## System Requirements
- Python 3.7+
- Stockfish (optional)
- 4GB RAM recommended

## Step-by-Step Installation

### Windows
1. Install Python from python.org
2. Clone the repository
3. Install dependencies: `pip install -r requirements.txt`
4. Download Stockfish from stockfishchess.org
5. Place Stockfish in `stockfish/` folder

### Linux
```bash
git clone https://github.com/TatarLDW/chess-cheat-detector.git
cd chess-cheat-detector
pip install -r requirements.txt
sudo apt-get install stockfish
```

### macOS
```bash
git clone https://github.com/TatarLDW/chess-cheat-detector.git
cd chess-cheat-detector
pip install -r requirements.txt
brew install stockfish
```

# Usage Guide

## Command Reference

**1. Deep Analysis**
```bash
python deep_analysis_report.py games.pgn --player "Username" --engine "C:\path\to\stockfish.exe"
```

**2. Generate 9-in-1 Visualizations**
```bash
python detailed_viz.py --player "Username"
```

**3. Quick Summary (incl. time-usage verdict)**
```bash
python quick_summary.py --player "Username"
```

**4. View Suspicious Moves in One Game**
```bash
python view_suspicious_moves.py games.pgn --player "Username" --game 1 --engine "C:\path\to\stockfish.exe"
```

**5. Enhanced CLI (filtering, optional JSON/viz)**
```bash
python analyze_games_enhanced.py games.pgn --player "Username" --engine "C:\path\to\stockfish.exe""
```

# Understanding Output
## Suspicion Score
0.0-0.2: Normal play

0.2-0.4: Minor anomalies

0.4-0.6: Concerning patterns

0.6-0.8: Suspicious

0.8-1.0: Highly suspicious

## Time-Usage Verdict
The console summary prints a ```TIME USAGE ANALYSIS``` block with:

Average time per move

Time consistency (CV — coefficient of variation)

Fast-move rate / Instant-move rate

Fast-on-critical rate (fast + correct + not forced)

A verdict: ```SUSPICIOUS time usage``` with reasons, or ```looks normal```

# **Algorithms Explained**

## Detection Algorithms

## Centipawn Loss Calculation

Centipawn loss measures how much "value" was lost by not playing the best move.

```Centipawn Loss = |Best Move Evaluation - Played Move Evaluation| × 100```

- < 10 cp: Perfect move
- 10-50 cp: Excellent
- 50-100 cp: Good
- 100-200 cp: Decent
- 200-500 cp: Inaccuracy
- 500-1000 cp: Mistake
- 1000+ cp: Blunder

## Time Anomaly Score

Combines four signals (0-1):

- Flat timing (low CV) — engine-like uniformity
- Fast-move rate — moves under the format's fast threshold
- Instant-move rate — moves under the format's instant threshold
- Fast-on-critical rate — fast + best/near-best + not obviously forced

### Format-Aware Thresholds
| Format | Base time | Fast | Instant |
|---|---|---|---|
| Bullet | < 180s | < 1.0s | < 0.3s |
| Blitz | 180–600s | < 3.0s | < 1.0s |
| Rapid | > 600s | < 5.0s | < 2.0s |
| Unknown | — | < 3.0s | < 1.0s |

### Forced-Move Filter (multipv=2)
A fast move is **not** counted as suspicious if it was forced:
- Only one legal move
- Forced recapture
- Only one sensible move (second-best is >2.0 pawns worse)

So "fast + correct + non-obvious" is the real signal, not just "fast".

### Suspicion Weights
| Component | Weight |
|---|---|
| Accuracy | 0.20 |
| Engine match | 0.25 |
| Blunders | 0.17 |
| Consistency | 0.13 |
| Phase performance | 0.10 |
| Time anomaly | 0.15 |

If a game has no clock data (`%clk`), the time component is skipped and the score is normalized over the remaining weights.

# What the System Actually Detects
## 1. Engine-Assisted Play Patterns
### Unusually High Accuracy
What it detects: Games where a player consistently scores >90% accuracy

Why suspicious: Even grandmasters average 80-85% accuracy

Example: A 1500-rated player scoring 95%+ accuracy in multiple games

### Perfect Engine Match Rate
What it detects: Player's moves matching the engine's top choice >70% of the time

Why suspicious: Human players typically match engine 40-60% of the time

Example: Every move matches Stockfish's top recommendation

### Minimal Centipawn Loss
What it detects: Average centipawn loss <10 per move

Why suspicious: Humans typically lose 20-50 centipawns per move

Example: Playing with computer-like precision throughout the game

## 2. Statistical Anomalies
### Unnatural Consistency
What it detects: Standard deviation of accuracy <5%

Why suspicious: Human performance varies - they have good and bad moves

Example: Every move is 92-95% accurate (no variation)

### Zero Blunder Pattern
What it detects: No blunders in games longer than 20 moves

Why suspicious: Even world champions make 1-2 blunders per game

Example: 50-move game with 0 blunders, 0 mistakes

### Perfect Endgame Play
What it detects: Endgame accuracy >95% with complex positions

Why suspicious: Endgames are hardest for humans, easiest for engines

Example: Converting a technically winning endgame perfectly every time

## 3. Time-Usage Patterns
### Flat Think Time
What it detects: Time consistency (CV) < 0.3 across moves

Why suspicious: Humans speed up on easy moves and slow down on hard ones

Example: Every move takes almost exactly 4 seconds

### Fast on Non-Obvious Critical Moves
What it detects: Fast + correct moves where there were multiple reasonable choices

Why suspicious: Humans need time to find good moves in complex positions

Example: 1-second best moves in sharp tactical positions

### Instant Moves Everywhere
What it detects: High instant-move rate across the game

Why suspicious: Suggests automated/precomputed play (e.g. autoplay bots)

Example: 80%+ of moves under 1 second in a rapid game

## 4. Selective Cheating Patterns
### Color Discrepancy

What it detects: Large performance gap between white and black

Why suspicious: Players might cheat only when playing a specific color

Example: 95% accuracy as white, 45% accuracy as black

### Critical Position Perfection
What it detects: Perfect play only in complex/tactical positions

Why suspicious: Humans struggle in complex positions, engines excel

Example: Nails every complicated tactic but blunders simple positions

# Troubleshooting

## Common Issues

### Engine Not Found
**Error**: `Engine not found at: stockfish/...`

**Solution**:
1. Download Stockfish from stockfishchess.org
2. Place in `stockfish/` folder
3. Update path in `config.py`

### All Accuracies 0%
**Error**: `Average accuracy: 0.0%`

**Solution**:
- Check Stockfish installation
- Verify engine path in config.py
- Run `python test_engine.py` to diagnose

### No Games Found for Player
**Error**: `No games found matching criteria`

**Solution**:
- Check player name spelling (case-sensitive)
- Verify PGN file contains that player
- Check if player is White or Black

### Time Analysis Skipped
**Message**: `No clock data (%clk) found — time analysis skipped.`

**Solution**:
- Make sure the PGN export includes move clocks ([Chess.com/Lichess](https://chess.com/Lichess) exports do)
- If the PGN has no `%clk` comments, time analysis can't run — the rest still works
# FAQ

## Frequently Asked Questions

## Q: Does this guarantee a player is cheating?
**A**: No. This is a screening tool. Strong players may have high accuracy. Always manually review flagged games.

## Q: Can I use this without Stockfish?
**A**: Yes, but without engine analysis, only basic game info will be shown (no accuracy data).

## Q: What PGN files are supported?
**A**: Any standard PGN file from Chess.com, Lichess, or other platforms.

## Q: Does it analyze bullet, blitz, and rapid differently?
**A**: Yes — time thresholds adapt to the game's time control (bullet/blitz/rapid), so fast moves in bullet aren't wrongly flagged.

## Q: How accurate is the detection?
**A**: The system is highly effective at detecting clear engine use, but false positives can occur with strong players. Use as a screening tool.