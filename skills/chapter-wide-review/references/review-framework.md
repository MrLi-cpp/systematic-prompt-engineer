# Review Framework Reference

This reference supports the `chapter-wide-review` Skill. The Skill file defines the required behavior; this document provides a reusable planning and quality framework.

## 1. Chapter map template

| Layer | Guiding question | Expected output |
|---|---|---|
| Purpose | What problem does the chapter solve? | One-sentence central problem |
| Position | Where does it sit in the course? | Prerequisite / next-chapter links |
| Foundations | What must be understood first? | Key definitions and assumptions |
| Mechanisms | How does it work? | Processes, algorithms, state transitions |
| Quantitative tools | How is it calculated? | Formula sheet, units, conditions |
| Applications | When is it useful? | Examples and engineering context |
| Limitations | Where can it fail? | Trade-offs and failure modes |
| Assessment | What should the learner demonstrate? | Problem types and checklist |

## 2. Concept explanation template

Use this compact structure for a major concept:

- **Intuition:** explain it in ordinary language.
- **Problem:** identify the limitation or need that led to it.
- **Definition:** state the exact technical meaning.
- **Mechanism:** walk through the steps.
- **Example:** make the mechanism concrete.
- **Boundary:** state what the concept does not mean or solve.
- **Connection:** link it to nearby concepts.
- **Pitfall:** name a likely misconception.

## 3. Formula-sheet template

| Formula | Symbols and meanings | Units | Conditions | Typical use |
|---|---|---|---|---|
| `...` | Define every symbol | SI / other / dimensionless | State assumptions | State the unknown being solved |

Rules:
- Keep units consistent through every calculation.
- Mark counts, probabilities, ratios, and indices as dimensionless where appropriate.
- State whether a formula is exact, approximate, empirical, or protocol-specific.
- If a textbook uses a convention that differs from common practice, preserve the textbook convention and explain the distinction.

## 4. Comparison template

| Dimension | Concept A | Concept B | Why the difference matters |
|---|---|---|---|
| Goal | ... | ... | ... |
| Mechanism | ... | ... | ... |
| Inputs / state | ... | ... | ... |
| Output | ... | ... | ... |
| Strength | ... | ... | ... |
| Limitation | ... | ... | ... |
| Typical confusion | ... | ... | ... |

## 5. Assessment blueprint

A balanced chapter test can sample these capabilities:

| Capability | What the question tests |
|---|---|
| Recognition | Identify a term, component, or mechanism |
| Explanation | Explain why a mechanism is needed |
| Calculation | Apply a formula with correct units |
| Procedure | Execute an algorithm or protocol sequence |
| Comparison | Distinguish similar concepts |
| Integration | Connect several concepts to solve one scenario |

The weighting should follow the chapter and the instructor's stated assessment outline, not a generic fixed percentage.

## 6. Error diagnosis

Classify mistakes before reteaching:

- **Recall gap:** the learner does not remember a definition or parameter.
- **Concept gap:** the learner remembers the words but misunderstands the idea.
- **Procedure gap:** the learner knows the idea but applies steps in the wrong order.
- **Calculation gap:** arithmetic, units, or formula substitution is wrong.
- **Boundary gap:** the learner applies a rule outside its assumptions.
- **Integration gap:** isolated concepts are understood but their relationship is not.

Fix the underlying category rather than simply repeating the original explanation.


## 7. Interactive visualization design

Use an interactive artifact when the learner can gain insight by changing an input and observing a system response.

| Design element | Requirement |
|---|---|
| Learning question | State exactly what the learner is trying to discover |
| Model | Define variables, formulas, units, assumptions, and boundaries before coding |
| Controls | Expose the parameters that materially change the result |
| Live metrics | Show the key derived values and their units |
| Visual response | Use a chart, state diagram, timeline, or animated schematic that updates from the model |
| Scenarios | Provide useful presets and a reset button |
| Interpretation | Explain why the output changed and what cannot be inferred |
| Delivery | Prefer a self-contained, responsive HTML file for interactive chapter examples |

### TCP sliding-window model

For an idealized continuously backlogged sender with timely ACKs and no loss:

- Effective in-flight data: (W = \min(rwnd, cwnd)).
- Bandwidth-delay product: (BDP = C \times RTT).
- Throughput upper bound: (T = \min(C, W/RTT)).
- Link utilization: (U = \min(1, W/BDP)).

Use consistent units. For example, with C in Mbps and RTT in milliseconds:
- BDP in decimal KB = C × RTT / 8.
- Throughput in Mbps = min(C, W_KB × 8 / RTT_ms).

The teaching model should make the saturation point visible: throughput rises as the effective window approaches BDP, then plateaus at the bottleneck link bandwidth. Explicitly disclose that real TCP performance also depends on packet loss, ACK dynamics, protocol overhead, receiver application behavior, and the congestion-control algorithm.
