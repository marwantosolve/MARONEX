# Papers

> One write-up per paper I have read end to end, written so future me can rebuild the idea, use it, and code it without re-reading the PDF.

## What is in here

Each file follows the same shape:

| Section | What it holds |
|---|---|
| **1. What To Know** | The problem, the method, the setup. Enough to explain the paper to someone else. |
| **2. Results** | The actual numbers, with table and page locators, so any claim can be checked against the PDF. |
| **3. What The Evidence Supports, And What It Does Not** | The claim versus what the experiments show. Caveats are not optional. |
| **4. How To Use It** | What changes in my own work because of this paper. |
| **5. Code Samples** | Minimal, runnable-shaped code that reproduces the core idea. |
| **6. Limits** | What the paper does not test. |
| **7. Questions / Things To Revisit** | Open questions I want to answer later. |
| **8. Summary** | One paragraph, for revision. |

Rules I keep for myself here:

- Every number carries a locator (table, figure, or page) so it can be checked.
- What the paper **claims** stays separate from what the **evidence supports**.
- Hand-written exemplars are labelled as exemplars, never presented as model output.
- If a code sample is illustrative rather than tested, it says so.

## Index

| # | Paper | Year | Venue | Read |
|---|---|---|---|---|
| 01 | [sudo L7: Can Coding Agents Act Like Staff Engineers?](01-sudo-l7-2611.30517.md) | 2026 | NeurIPS 2026 Workshop (Interpreting Agent Behavior) | 2026-11-25 |
| 02 | [ReAct: Synergizing Reasoning and Acting in Language Models](02-react-2210.03629.md) | 2022 | ICLR 2023 | 2026-11-25 |
| 03 | [vSFT: Learning to Verbally Tune Agents at Test Time](03-vsft-2611.34440.md) | 2026 | Preprint | 2026-11-28 |
| 04 | [LoRA: Low-Rank Adaptation of Large Language Models](04-lora-2106.09685.md) | 2021 | ICLR 2022 | 2026-11-29 |
| 05 | [PRIOR: Pre-Call Reasoning in SFT and Its Influence on Tool-Use Retention under RL](05-prior-2611.33648.md) | 2026 | Preprint | 2026-12-01 |

## Reading order and why

**01 sudo L7** first, because it defines what good agent work looks like from the outside: a rubric with an honesty dimension, where more than half the gating criteria are not functional correctness. It is the standard I judge agents against.

**02 ReAct** second, because it is the mechanism every tool-using agent still runs: `Thought -> Action -> Observation`. Read after sudo L7, the interesting question is not "does the loop work" but "which of sudo L7's eight dimensions does the loop actually improve, and which does it leave to the harness".

**03 vSFT** third, because it picks up exactly where ReAct stops. ReAct's own best result came from fine-tuning on successful traces; vSFT asks what happens if you internalize the *feedback* rather than the traces, and it runs on ReAct's own benchmarks (ALFWorld, WebShop), so the numbers are directly comparable.

**04 LoRA** fourth, because vSFT generates exactly the object this paper defines. Reading LoRA after vSFT is what turns `θ ⊕ h_φ(c)` from notation into something concrete: the adapter is `B·A` on a frozen `W`, and everything vSFT does is a different way of producing `B` and `A`. It is also the paper that answers the question vSFT raises but never asks, namely why a rank this small is enough at all. Read it before any modern fine-tuning work, and note how narrow its evidence base is: classic single-task benchmarks, attention matrices only, and a mechanism the authors themselves call unclear.

**05 PRIOR** fifth, because it is the first paper here that treats the SFT data itself as the design surface rather than the model or the RL algorithm. ReAct gave the loop, vSFT gave the feedback signal, LoRA gave the cheap way to train; PRIOR asks what the training examples must contain for that loop to survive RL at all. Its answer is the reasoning in front of each tool call, and its evidence is a matched-budget comparison where 16% of the data beats 100% of it. Read it before curating any tool-use dataset, and keep its scope in view: two read-only tools, visual and math benchmarks, and an idealized theory.
