# Quiz #2 — Reverse Engineering a Small Neural Network
**Student:** Keti Shavelashvili  
**Course:** Introduction to AI  
**Date:** June 16, 2026

---

## Task 1 — Conduct Experiments

### Network Architecture

The simulator uses a **9 → 3 → 2** architecture:
- 9 input cells (3×3 matrix, values scaled to [0, 1])
- 3 hidden neurons with hidden weights and activation functions
- 2 output neurons (y1, y2)

---

### Experiment Table (All 12)

| # | Pattern | Grid (row by row) | H1 | H2 | H3 | y1 | y2 | Observation |
|---|---------|-------------------|-----|------|------|------|------|-------------|
| 1 | All zeros | `0,0,0 / 0,0,0 / 0,0,0` | 1 | 0.5 | 0 | 0.68 | 0.51 | Baseline: outputs driven purely by biases |
| 2 | All ones | `1,1,1 / 1,1,1 / 1,1,1` | 1 | 0.5 | 0.06 | 0.68 | 0.54 | H3 rises slightly; y2 increases a little |
| 3 | Center only | `0,0,0 / 0,1,0 / 0,0,0` | 1 | 0.5 | 0 | 0.68 | 0.51 | Center cell has no distinguishable effect |
| 4 | Bottom-right corner | `0,0,0 / 0,0,0 / 0,0,1` | −1 | 0.5 | 0.02 | 0.79 | 0.49 | H1 flips to −1 → y1 jumps to 0.79, y2 drops |
| 5 | First row | `1,1,1 / 0,0,0 / 0,0,0` | 1 | 0.5 | 0.02 | 0.68 | 0.52 | Top row has mild effect on H3 and y2 |
| 6 | Middle column | `0,1,0 / 0,1,0 / 0,1,0` | 1 | 0.5 | 0.01 | 0.68 | 0.52 | Very similar to top-row result |
| 7 | Last row | `0,0,0 / 0,1,0 / 1,1,1` | 1 | 0.51 | 0.02 | 0.68 | 0.52 | H2 shifts slightly with bottom row active |
| 8 | Diagonal (top-left to bottom-right) | `1,0,0 / 0,1,0 / 0,0,1` | 1 | 0.5 | 0.01 | 0.68 | 0.52 | Diagonal pattern behaves like sparse input |
| 9 | Anti-diagonal | `0,0,1 / 0,1,0 / 1,0,0` | 1 | 0.5 | 0.01 | 0.68 | 0.52 | Same result as diagonal — symmetry confirmed |
| 10 | Corners + center | `1,0,1 / 0,1,0 / 1,0,1` | −1 | 0.5 | 0.03 | 0.79 | 0.50 | H1 again flips to −1 → y1 spikes; corners drive H1 negative |
| 11 | Top-left block | `1,1,0 / 1,1,0 / 0,0,0` | 1 | 0.5 | 0.02 | 0.68 | 0.52 | Mild H3 change; outputs stable |
| 12 | Random pattern | `1,1,1 / 1,0,0 / 1,0,1` | −1 | 0.5 | 0.05 | 0.79 | 0.51 | Bottom-left and corners active → H1 goes negative |

---

### Screenshots

**Experiment 1 — All Zeros (Baseline)**

> H1=1, H2=0.5, H3=0, y1=0.68, y2=0.51

![Experiment 1 — All zeros](Experiment-1.png)

---

**Experiment 2 — All Ones**

> H1=1, H2=0.5, H3=0.06, y1=0.68, y2=0.54

![Experiment 2 — All ones](Experiment-2.png)

---

**Experiment 4 — Bottom-Right Corner Only**

> H1=−1, H2=0.5, H3=0.02, y1=0.79, y2=0.49

![Experiment 4 — Bottom-right corner](Experiment-4.png)

---

**Experiment 5 — First Row Active**

> H1=1, H2=0.5, H3=0.02, y1=0.68, y2=0.52

![Experiment 5 — First row](Experiment-5.png)

---

**Experiment 10 — Corners + Center**

> H1=−1, H2=0.5, H3=0.03, y1=0.79, y2=0.50

![Experiment 10 — Corners and center](Experiment-10.png)

---

**Experiment 12 — Random Pattern**

> H1=−1, H2=0.5, H3=0.05, y1=0.79, y2=0.51

![Experiment 12 — Random pattern](Experiment-12.png)

---

### Analysis Questions

**Q1: Which input cells seem most important for output neuron 1 (y1)?**

The bottom-right corner (x9) and the corner cells in general appear most important for y1. In Experiments 4, 10, and 12 — all of which had active corner or bottom cells — y1 jumped sharply from its baseline of 0.68 to 0.79. In contrast, activating only top-row cells, the center, or column patterns left y1 unchanged at 0.68. This suggests that certain bottom and corner positions carry large negative weights into H1, which then propagates a strong signal to y1.

**Q2: Which input cells seem most important for output neuron 2 (y2)?**

y2 is more modestly affected across experiments and responds mainly to the overall sum of active inputs. Activating all 9 cells (Experiment 2) pushed y2 to 0.54, while individual cells or sparse patterns kept it near 0.51–0.52. The most noticeable drop (0.49) occurred in Experiment 4, paired with H1 going to −1. This suggests y2 is broadly sensitive to total input activity and is also indirectly influenced by H1's output.

**Q3: Which hidden neuron has the strongest influence on each output?**

**H1** has by far the strongest influence on both outputs. It is the only hidden neuron whose value changes dramatically between experiments — from +1 down to −1 — and these shifts directly cause the largest output changes (y1: 0.68 → 0.79; y2: 0.51 → 0.49). **H2** stays constant at approximately 0.5 across nearly all experiments, suggesting its weights from the input side are near zero or perfectly balanced. **H3** varies slightly (0 to 0.06) but causes only minor changes in y2, indicating small output weights.

**Q4: Which activation function creates the most noticeable non-linear behavior?**

H1 exhibits the most dramatic non-linear behavior. Its output jumps between +1 and −1 — values consistent with a **tanh** activation function (whose range is [−1, 1]), rather than sigmoid (range [0, 1]). This sharp sign flip depending on the input pattern is a clear signature of non-linearity: small differences in which cells are active cause a large, discontinuous-feeling change in H1's output, which then amplifies through the output layer.

**Q5: What happens when very large positive or negative weights are used?**

When large weights are present (as inferred from H1's behavior), the neuron saturates — it pushes to the extreme of its activation function's range (−1 or +1 for tanh, 0 or 1 for sigmoid). This means the output becomes insensitive to further increases in input; the function "clips" at its boundary. The effect is a kind of binary switching: once enough inputs are active, the neuron fires at maximum or minimum regardless of how many more inputs are added. This is visible in H1 staying exactly at 1 across many different patterns, and jumping to exactly −1 for certain corner-heavy patterns.

**Q6: What happens when bias is changed?**

The bias shifts the activation function's threshold — essentially deciding how much total input is needed before the neuron activates. In Experiment 1 (all zeros), H1=1, H2=0.5, H3=0, and y1=0.68, y2=0.51 purely because of biases; no input is present at all. This means H1 has a strong positive bias that saturates it at 1 even with zero inputs, H2 has a bias that places it at 0.5, and H3's bias is near zero. Changing a bias would shift the neuron's resting value up or down, making it either easier or harder for inputs to push it toward the other extreme.

---

## Task 2 — Create Your Own Neural Network

### Behavior Formulation

I designed a network with the following behavior:

- **y1 should be high** when the **top row** (x1, x2, x3) is active
- **y2 should be high** when the **bottom row** (x7, x8, x9) is active
- **Both outputs should be low** when neither the top nor the bottom row is active
- **y1 and y2 respond oppositely** — when y1 is high, y2 is pulled low, and vice versa

This creates a network that distinguishes **top-heavy** patterns from **bottom-heavy** patterns.

---

### Network Design Explanation

#### Architecture Overview

```
Input (9)       Hidden (3)       Output (2)
x1 ─┐
x2 ─┼──[×2]──► H1 (sigmoid) ──[+1]──► y1 (sigmoid)
x3 ─┘                        ──[−1]──► y2 (sigmoid)

x7 ─┐
x8 ─┼──[×2]──► H2 (sigmoid) ──[−1]──► y1 (sigmoid)
x9 ─┘                        ──[+1]──► y2 (sigmoid)

               H3 (unused)   ──[0]───► y1
                              ──[0]───► y2
```

#### How Each Layer Works

**Hidden Layer:**

- **H1** receives strong positive weights (+2) from x1, x2, x3 (top row) and zero weights from everything else. When the top row is active (all three cells = 1), the pre-activation sum is 2+2+2 = 6, and sigmoid(6) ≈ 0.998 — very close to 1. When the top row is off, the sum is 0 and sigmoid(0) = 0.5. H1 is therefore a reliable detector of top-row activity.

- **H2** mirrors H1 but for the bottom row (x7, x8, x9). It fires high (≈1) when the bottom row is active and rests at 0.5 when it is not. H2 is a bottom-row detector.

- **H3** has all weights set to zero and contributes nothing. It acts as a neutral placeholder.

**Output Layer:**

- **y1** receives a **positive** weight (+1) from H1 and a **negative** weight (−1) from H2. So y1 = sigmoid(H1 − H2). When only the top row is active: H1≈1, H2=0.5 → sigmoid(0.5) ≈ 0.62. When only the bottom row is active: H1=0.5, H2≈1 → sigmoid(−0.5) ≈ 0.38. When neither is active: H1=H2=0.5 → sigmoid(0) = 0.5 (neutral).

- **y2** is the exact mirror: positive weight from H2 (+1) and negative weight from H1 (−1). It goes high when the bottom row is active and low when the top row is active.

#### Verification

| Pattern | H1 | H2 | y1 (approx) | y2 (approx) | Correct? |
|---------|-----|-----|-------------|-------------|----------|
| Top row active | ≈1 | 0.5 | 0.62 (high) | 0.38 (low) | ✅ |
| Bottom row active | 0.5 | ≈1 | 0.38 (low) | 0.62 (high) | ✅ |
| All zeros | 0.5 | 0.5 | 0.5 (neutral) | 0.5 (neutral) | ✅ |
| All ones | ≈1 | ≈1 | 0.5 (balanced) | 0.5 (balanced) | ✅ |

The network correctly distinguishes top-row patterns from bottom-row patterns. The sigmoid activation provides smooth, continuous outputs rather than hard 0/1 switching, which means the network gracefully handles partial activation — for example, if only 2 out of 3 top-row cells are lit, y1 rises but not as high as when all three are active.

The use of opposing weights (+1 and −1) between the two hidden neurons and the two outputs creates a natural competition: the two outputs are always pushed in opposite directions by the same hidden signals, making the network behave like a soft classifier between "top-heavy" and "bottom-heavy" spatial patterns.

---

### Exported JSON

```json
{
  "hidden": [
    {
      "weights": [2, 2, 2, 0, 0, 0, 0, 0, 0],
      "bias": 0,
      "fn": "sigmoid"
    },
    {
      "weights": [0, 0, 0, 0, 0, 0, 2, 2, 2],
      "bias": 0,
      "fn": "sigmoid"
    },
    {
      "weights": [0, 0, 0, 0, 0, 0, 0, 0, 0],
      "bias": 0,
      "fn": "sigmoid"
    }
  ],
  "output": [
    {
      "weights": [1, -1, 0],
      "bias": 0,
      "fn": "sigmoid"
    },
    {
      "weights": [-1, 1, 0],
      "bias": 0,
      "fn": "sigmoid"
    }
  ]
}
```

---

## Task 3 — AI Usage Analysis

### AI Use Note

I used Claude (Anthropic) as an AI assistant during this assignment in the following ways:

1. **Understanding the task:** I shared the quiz PDF with Claude and asked it to explain what each task required. Claude summarized the three tasks clearly and helped me understand that Task 1 required systematic experimentation, not guesswork.

2. **Planning experiments:** Claude suggested a structured set of 12 input patterns (all zeros, all ones, center only, corners, rows, columns, diagonals, and random) to ensure good coverage of different spatial configurations. This saved time compared to choosing patterns randomly.

3. **Interpreting results:** After I collected the 12 experiment screenshots, I shared the numerical data with Claude. It helped me identify the key pattern — that H1 flips to −1 only when corner/bottom cells are active — and formulate that observation into a coherent analysis for the six questions.

4. **Designing Task 2 network:** I described the desired behavior (top row → y1 high, bottom row → y2 high) and Claude suggested using H1 as a top-row detector and H2 as a bottom-row detector with opposing output weights. I then implemented this in the simulator myself, tested it, and confirmed the behavior matched the formulation before exporting the JSON.

In all cases, the final understanding, the experiments themselves, and the verification in the simulator were done by me. Claude was used as a tutor and thinking partner, not as a replacement for my own engagement with the material.