![Cover: MiniMax Bunny: Scaling Intelligent Leverage Under Human Attention Constraints](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/172fca1f345c457a206d.png)

> Frontier models keep improving under Scaling Laws, yet human attention remains strictly finite. As agent capability climbs, how to wield scaled intelligence through a bounded human attention budget has become an increasingly urgent engineering question.
>
> Building on our own daily workflow, the MiniMax Code Agent team built **Bunny** to test a concrete answer: manage single-core human attention the same way LLM systems manage VRAM, and strip away coordination bloat so frontier intelligence actually compounds under human attention constraints.

As I write this sentence, I have a single **Bunny** thread open on my screen while three workstreams run in parallel behind it: one wrapping up an event inbox/outbox module on a staging branch, one auditing the Section 4 cost ledger for our technical report, and one indexing the core repository we just released under the MIT license to prepare the essay in front of you.

Rewind one month, and we were our own worst multi-window casualties. To get full mileage out of frontier models, I kept seven or eight coding sessions open every day and hammered `Cmd+Tab` nonstop: type out an API contract in Window A, copy-paste it into B, C, and D; switch back to find Window E stalled for twenty minutes on a permission prompt while Window F missed a single stack trace and refactored a dozen files down the wrong path. Commit counts climbed fast, yet the human in the loop had been reduced to a manual message router — relaying context, chasing status, and cleaning up half-baked diffs.

![Figure 0: The three-column Bunny workbench in MiniMax Code — projects and 90/10 coordinator-worker model pairing on the left, a single coordinator thread with 1-minute pyramid reports in the center, and My Items with a one-page brief on the right.](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/bb38b5c3a2753178b6bc.png)

Our newly released technical report, *MiniMax Code: Harness Engineering for Agent Efficiency*, along with its companion single-session write-up, answers the first half of the efficiency question: how to finish one task at roughly half the token cost. We built Bunny to answer the harder second half: **once a frontier model can work autonomously for half an hour, the bottleneck on scaled output is no longer model IQ — it is the single-core human brain making the calls.**

---

## 1. The Core Paradox: Models Have a Scaling Law; Human Attention Does Not

Compute had Moore's Law, and both model capability and concurrent agent count follow Scaling Laws — add compute and each generation gets stronger while twenty worker sessions spin up on demand. **Human attention has no Scaling Law.** Your daily hours of deep focus, the number of active threads you can hold in working memory (`3–5`), and the recovery time after a single interruption (`10–25` minutes) have been flat biological constants for decades. Saving machine tokens while forcing a developer to `Cmd+Tab` and relay context across ten windows simply shifts the compute bill into a far more expensive attention tax.

Break down the active attention *A* you spend on agents and there are only two terms:

**A = T + O**

*T* is direction, taste, and value judgment — the calls only you can make. *O* is coordination and relay overhead: switching windows to rebuild context, repeating standing rules, and scrolling through raw tool logs. Holding output quality constant, the entire design goal is to protect *T* and drive *O* toward zero.

![Figure 1: Exponential model capability and concurrency scaling vs. flat single-core human attention.](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/68b36af326373b928876.png)

**A natural question follows: with 1M-token context windows available today, why not dump every task into one giant chat so you never have to switch windows?** We tested that directly inside `MiniMax Code` across 24 mixed real-world tasks (SWE-bench Verified, Terminal-Bench 2.1, LiveSQLBench, OfficeQA, and GDPval) over 8 experimental arms — **384 native task evaluations** in total (Report §4.3). Batching 3 tasks into a shared 1M window interleaved their tool traces into one wall of text and drove first-read human burden up to **`2.06×`** the separate-window baseline (`78,781` vs. `35,927` tokens). At 5 batched tasks, forced summary merging cost 2 previously passing tasks outright. Routing through Bunny — one coordinator thread in front, isolated worker sessions in the back — brought cross-window switching down to near zero and kept modeled human attention **100% `< 1.0` (zero reversals)** across all **45 parameter combinations** of reading, writing, and context-switching rates.

**Table 1: Modeled Human Attention Burden Under Multi-Task Concurrency (Report §4.3, 24 Tasks × 384 Runs)**

| Concurrency Mode | Modeled Attention Ratio | Window Switching & Relay | Scaling from 3 to 5 Tasks |
|---|---|---|---|
| **Manual Multi-Window** (separate parallel tabs) | **`1.00×`** (baseline) | `8.03–16.83` min | Burden jumps to `1.45×–2.39×`; human acts as tab router |
| **1M Shared-Window Batching** (all tasks in one thread) | Spikes to **`2.06×`** at 3 tasks | 0 tab switches, interleaved log flood | Forced summary merging **drops 2 passing tasks** at 5 tasks |
| **Bunny Single-Thread Coordination** (isolated workers) | **`0.32×–0.80×`** (100% `<1.0` across 45 grids, 0 reversals) | **Near zero** (`0.00` in 5 of 6 concurrency × model cells) | Roughly flat across concurrency (`0.89×–1.30×`), quality holds |

*Note: Table 1 converts visible text crossing the human-agent boundary and session switches under a fixed simulated user across 45 rate grids; controlled human stopwatch trials under a fixed attention budget are our next step.*

**Conversely, why does manually juggling five or six separate windows collapse so quickly?** Because as the person reviewing and signing off, **you are the only single-threaded server in the entire concurrent pipeline.** In single-server queueing theory, the steady-state review backlog factor follows:

**Review Backlog Factor = ρ / (1 − ρ)**

At `50%` review utilization (*ρ* = 0.5), the backlog factor is 0.5 / (1 − 0.5) = 1. Push *ρ* to `95%` under multi-stream pings and the queue at your door explodes to 0.95 / (1 − 0.95) = **19×**. Unverified drafts piling up on your desktop quickly turn into double-rework IOUs — **output that does not become a verified asset is a liability.** Bunny applies the same hierarchical offloading principle LLM runtimes use to break through VRAM walls: offload `90%` of cold execution — reading repos, running commands, and trial-and-error — into isolated background workers, and reserve the "hot VRAM" of the main thread exclusively for your judgment *T*.

![Figure 2: Single-server queueing backlog ρ/(1−ρ) hitting 19× at 95% review utilization alongside A = T + O.](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/d8d01f1932b59ddd8389.png)

---

## 2. Two-Tier Economics: When NOT to Use It, and When It Saves 55%–77%

Once attention makes sense, the next practical concern is your token bill. Nothing alienates developers faster than an orchestration tool that silently spawns a swarm of subagents for a five-line edit and burns through a weekly quota in fifteen minutes.

So **let's be blunt about when NOT to use Bunny: if you have a single tightly coupled task (*K* = 1), skip the coordinator and open a standard `MiniMax M4` session directly.** We measured our own coordination floor across 63 tasks (189 runs per arm). Routing a lone task through an extra coordinator layer pays a second static system prefix plus an acceptance pass, adding **`31%–41%`** in total tokens. For single-stream work, a direct `M4` session is faster and cheaper.

**Cross into the second tier — running 3–5+ tasks in parallel, or delegating work asynchronously while away from your desk (where over half of our internal production dispatches happen) — and the economics flip completely.**

Delegated workflows exhibit a stark **90/10 role asymmetry**: background workers burn roughly **`90%`** of all tokens reading large repositories, editing files, and running tests, while the coordinator thread uses only **`~10%`** — yet that `10%` sets the ceiling on catching implicit constraints, decomposing work, and auditing deliverables. That gives one iron rule: **never cheap out on the 10% brain.** Put flagship **`MiniMax M4`** in charge of the main thread, and hand the `90%` execution heavy lifting to fast models such as `MiniMax M3.1 Flash` or `DeepSeek V4.1 Flash`.

We mapped the full pairing curve across **111 real-world engineering and knowledge tasks × 4 rounds** (Report §4.4). **To keep the comparison honest within the same multi-session delegation topology, we locked our sole `1.00×` cost baseline to all-flagship `MiniMax M4` delegation** (`M4 High + M4 Medium`, RMB `12.87`/task at undiscounted mainland China public API list prices, `Q = 0.700`):

- **The Sweet Spot (`10% M4 + 90% Flash`)**: Per-task cost drops to **`0.23×–0.45×` (saving `55%–77%`, just RMB `2.97–5.73`/task)** while quality holds tightly at **`0.676–0.689`** (`M4 High + Flash` reaches `0.688–0.689` vs. `0.700`).
- **The Dead Zone (`Flash Coordinator + M4 Workers`)**: Flipping the roles — letting a fast model manage `M4` workers — still burns over `94%` of tokens on `M4`. Worse, a weaker coordinator does not know when it has hit its own capability ceiling (across 344 internal tasks, it proactively escalated on only **`22%`** of hard problems), driving cost up to **`1.08×`** while dropping mean quality to **`0.654`**.

Plot every measured pairing on the cost-quality plane and the upper-left sweet spot separates cleanly from the lower-right dead zone:

![Figure 3: Cost-quality Pareto frontier across 111 real-world tasks × 4 rounds for coordinator-worker model pairings (Report §4.4).](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/3f1afd53bed8d29757f6.png)

Still, pairing a `10% M4` brain with `90% Flash` workers is only half the battle — if the coordination protocol itself is noisy and bureaucratic, even the best model pair will exhaust human patience through relay loss and status spam.

---

## 3. Multi-Agent by Subtraction: Four Counter-Intuitive Cuts in the Open-Source Code

**Every model generation gets stronger, which means every procedural crutch you bolted onto last generation's weaker model becomes dead weight that handcuffs the next model and floods the human screen. Only subtractions that clean up the human-agent boundary survive across model generations.** Auditing our open-source codebase, we held a strict line: trust invariants never rely on prompt wishes and are enforced in deterministic code, whereas decomposition and acceptance judgment stay free of rigid scripts and live with the `10%` `M4` brain. (I will share the full six-cut postmortem at AI Maker Summit on Dec 26; here are the four cuts you feel immediately across dispatch, review, reporting, and multi-week runs.)

### 3.1 Dispatch Without Distortion: Hard-Locking Depth = 1 and Appending Verbatim User Words in Code

Early on we tried three-level manager nesting. Layer-by-layer summarization once compressed an **`875`-line** design plan down to **`279` lines**, stripping out nearly every negative constraint along the way. And whenever the coordinator kept heavy tools like browser automation or deep-search subagents, it inevitably ran dozens of synchronous turns in the foreground and froze the main chat for half an hour.

Our open-source runtime **hard-locks dispatch depth to `1` at the protocol layer** (any nested worker spawn is rejected outright) and strips blocking execution tools from the coordinator. Bunny does not invent micromanaged step-by-step instructions for a worker that actually has the repo open — it states only the objective and done criteria, while **runtime code appends your verbatim user words unmodified at the end of the contract**, alongside current-turn attachments and standing rules.

### 3.2 Return Without Bluffing: Clean-Context Artifact Checks and One Single-Page Brief

Getting verbatim intent down to the worker exposes the next failure mode the moment a task returns: on average, a worker's verbal self-report covers only **`9.4%`** of the concrete actions it actually took. We once tried hardcoding a "must find at least one defect" rule, which promptly broke 7 out of 8 already-correct solutions. Spawning a heavy standalone reviewer session on every turn burned an extra 40% in compute and doubled wall-clock latency. We also tried a four-page project wiki — and soon couldn't tell which page owned what ourselves.

After cutting all three additions, delivery comes down to two steps. **First, verify the real artifact**: a zero-cost deterministic check validates completeness, and Bunny inspects the actual output files or test outputs from a **clean, zero-history perspective**, sending failures straight back for silent rework. **Second, keep one ledger**: the four-page wiki became a single one-page **Item Brief** that explicitly separates *ideas explored in passing* from *settled decisions*, while general corrections go into a standing rule ledger that auto-injects into future dispatches so you never repeat yourself.

![Figure 4: The minimal three-cut loop — depth-1 verbatim dispatch, clean-context artifact verification, and a compounding one-page brief.](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/0ce9177fa5e4b92a201f.png)

### 3.3 Speak Without Spamming: A 1-Minute Pyramid Report Distilled from Three Books on Explanation

Once artifacts are verified and filed, the next choke point is how the coordinator speaks to you. When we audited over 3,400 early Bunny messages, the median reply ran **`488` Chinese characters**, whereas no-follow-up messages between human teammates averaged just **`46` characters**. Prompting the model to "reply 'None' when nothing happened" even produced comical threads of a dozen consecutive "None" bubbles. We fixed that in code by physically separating background ledger writes from user-visible speech: turns with no new conclusion terminate silently at the protocol layer, bursty completions coalesce under rate limits, and Bunny interrupts only on genuine direction forks or irreversible boundaries (login, payment, or public release).

When Bunny *does* need to speak, how do you make every word earn its keep? Product lead **Xingzhu** went back to three classic books on clear communication — **Guoyuan Zhou's *McKinsey Structured Strategic Thinking*, Lee LeFever's *The Art of Explanation*, and Takashi Saito's *How to Speak Clearly*** — to work backward from human reading bandwidth and lock every status turn inside a **~1-minute reading budget** (`~450` Chinese characters at ~400 chars/min). The rewritten reporting prompt keeps a strict three-tier pyramid: **Top — answer the original question in the first sentence with a direct link to the deliverable; Middle — at most three hard judgments backed by numbers, with zero process logs and zero empty "Progress:/Risk:" labels; Bottom — one line pointing to where full traces live, plus at most one explicit decision with a recommended default when blocked, banning filler like "Let me know if you'd like me to expand."** Paired with code-level **first-paragraph preview truncation** on long worker returns, main-thread reading burden dropped by **`78.6%`**.

![Figure 5: Early 488-character raw status dumps vs. the ≤1-minute three-tier pyramid report, cutting main-thread reading load by 78.6%.](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/3e5fc91499fcfc4ee49f.png)

### 3.4 Run for Weeks Without Drifting: Async Soft Compaction at 60% Instead of the 95% Cliff

Fitting each report into a minute solves one turn — but how does an always-open coordinator thread run for days or weeks without losing the plot? The standard approach waits until the context window hits `95%` capacity and then forces synchronous truncation. That asks the model to write its own handoff summary at the exact moment its attention over early turns is most diluted, dropping side constraints while the UI freezes on a compaction spinner.

Bunny instead triggers **asynchronous background soft compaction at the `60%` capacity watermark** while model attention is still sharp. Page swaps happen with zero foreground freeze, while an on-demand full-text retrieval channel lets the coordinator pull back earlier verbatim turns whenever needed (and standing rule ledgers plus Item Briefs carry across swaps uncompressed). On the BEAM 1M long-horizon benchmark (Report §3.5), pairing `60%` soft compaction with verbatim retrieval lifted scores from **`0.47` (retrieval off) to `0.65`**, while keeping total system cost — background compactor included — at **`0.77×`** (a net `23%` saving; I will unpack the retrieval mechanics and ablations in a dedicated post next week).

![Figure 6: Legacy 95% synchronous cliff truncation vs. Bunny's 60% asynchronous soft-compaction sawtooth with verbatim retrieval.](https://coder-xieshijie-img-1253784930.cos.ap-beijing.myqcloud.com/article-images/repo-sync/2026/12/62d402d661bf576a1364.png)

From depth-1 verbatim dispatch and clean-context verification to one-minute pyramid reports and `60%` sharp paging, every cut serves one equation: **offload 90% of noisy execution and coordination tax *O* onto fast background workers and deterministic code, and give 100% of your single-core human attention back to the judgment *T* that sets direction — putting model Scaling Laws back on your side.**

---

You can try **Bunny** today from the left sidebar of the **MiniMax Code desktop app** (we recommend pairing `10% MiniMax M4 + 90% Flash` in Settings):

- **MIT Open-Source Repository**: [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)
- **Docs & Technical Report**: [Bunny Documentation](https://code.minimax.cn/docs/bunny/overview) · Technical Report: [MiniMax Code: Harness Engineering for Agent Efficiency (PDF)](https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf) · Single-Session Efficiency Companion: [MiniMax Code: Token Efficiency is all you need](https://mp.weixin.qq.com/s/0L9RHlKzCfA6CMpDa7LLLw)
- **Up Next in This Series**: Starting next week, I will unpack the engineering internals behind Bunny one piece at a time:
  - ***Infinite Context for the Coordinator Thread: 60% Soft Compaction and Verbatim Retrieval***
  - *Depth-1 Task Dispatch and High-SNR Return Channels*
  - *Bunny's Always-On Design Philosophy and Proactivity Boundaries*
