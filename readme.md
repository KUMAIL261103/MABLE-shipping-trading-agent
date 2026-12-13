# Cost-Aware Bidding and Optimised Fleet Scheduling for Maritime Shipping Agents

[![Course](https://img.shields.io/badge/Course-COMP6203%20Intelligent%20Agents-blue)]()
[![Simulator](https://img.shields.io/badge/Simulator-MABLE-green)]()
[![Fulfilment](https://img.shields.io/badge/Contract%20Fulfilment-100%25%20(0%20Penalties)-brightgreen)]()

An autonomous shipping company agent for the **MABLE (Maritime Shipping Trading Simulator)** environment, developed by **Group 6** for *COMP6203 Intelligent Agents* at the University of Southampton.

The agent combines **vessel-specific cost estimation**, **diversified feasible fleet routing**, **auction-scale-aware trade selection**, **route-aware bidding with future positioning discounts**, and **bounded post-auction local search** to compete in constrained pickup-and-delivery sealed-bid reverse second-price auctions.

---

## Overview

In MABLE, shipping agents must jointly solve a constrained pickup-and-delivery routing problem and a reverse auction bidding problem. Consolidating freight onto shared vessel legs reduces operating costs, but partial auction wins can break expected route synergies and expose agents to unprofitable schedules or non-delivery penalties.

Built upon the three-stage framework of the **AAMAS 2025 winning agent** (Mai et al., 2025)—*pre-auction route construction, bid selection & pricing, and post-auction scheduling*—our agent introduces several key extensions:

- **Vessel-Assignment Diversification:** Samples alternative feasible vessel assignments and insertion positions within a bounded cost slack to broaden the candidate plan pool.
- **Ballast-Aware & Quality-Weighted Plan Evaluation:** Penalises incremental empty (ballast) sailing and weights trade appearances by plan quality.
- **Auction-Scale-Aware Trade Selection:** Dynamically lowers the weighted plan appearance threshold from `0.60` to `0.45` in high-volume auctions ($\ge 30$ trades) while constraining all submitted bids to a single verified **anchor plan**.
- **Conservative Future-Positioning Discounts:** Discounts bids when a delivery repositions a compatible vessel near an announced future pickup, capped at `18%` of the base bid.
- **Bounded Post-Auction Local Search:** Refines awarded schedules via verified vessel reassignments and stop reorderings within the simulator's callback time budget.

---

## Agent Architecture & Strategy

The agent interacts with the MABLE simulator through three core callbacks:
- `pre_inform`: Records announced future trade requests for positioning valuation.
- `inform`: Runs diversified pre-auction planning, selects eligible trades, and submits bids.
- `receive`: Deploys awarded contracts and runs post-auction local search.

### 1. Vessel-Specific Cost Estimation
Operating costs vary across vessels due to differing fuel consumption rates. The cost model evaluates:
- **Standalone Trade Cost:** Laden journey fuel plus loading/unloading handling costs.
- **Total Vessel-Schedule Cost:**
  $$C_{\text{total}} = C_{\text{ballast}} + C_{\text{laden}} + C_{\text{handling}} + C_{\text{waiting}}$$
- **Incremental Insertion Cost:**
  $$\Delta C(r, v, S_v) = C_v(S_v \oplus r) - C_v(S_v)$$
  This avoids double-counting existing commitments and captures negative marginal costs when a vessel is already en route to a relevant port.

### 2. Diversified Pre-Auction Routing
Starting from a minimum-cost insertion baseline, the planner performs up to **12 construction attempts** within a **12-second bidding budget**, retaining up to **8 unique plans** (deduplicated by route signature). Each plan $P_j$ is scored by its consolidation efficiency $e_j$ minus a ballast penalty:

$$s_j = e_j - 0.25\, b_j, \qquad b_j = \min\!\left(1,\, \frac{\max(0, \Delta B_j)}{\max(1, C_j)}\right)$$

where $\Delta B_j$ is incremental ballast cost and $C_j$ is the joint plan cost.

### 3. Quality-Weighted Trade Selection & Pricing
Candidate plans are weighted exponentially by their score relative to the best plan:

$$\tilde{w}_j = \max\!\left(0.5,\, e^{-(s_{\max} - s_j)}\right), \qquad q_r = \frac{\sum_j \tilde{w}_j \,\mathbb{I}[r \in P_j]}{\sum_j \tilde{w}_j}$$

A trade $r$ is eligible if $q_r \ge \tau(|R|)$, where the threshold adapts to auction scale:

$$\tau(|R|) = \begin{cases} 0.45, & |R| \ge 30 \\ 0.60, & |R| < 30 \end{cases}$$

To avoid bidding on mutually incompatible plans, the agent selects a single verified **anchor plan** covering the maximum number of eligible trades and bids only on eligible trades within that plan.

Bids blend the standalone cost $C_{\text{abs}}(r)$ and quality-weighted shared route allocation $C_{\text{alloc}}(r)$, minus an optional future-positioning discount $\beta_r$:

$$B_r^{\text{base}} = \frac{1}{2}\big(C_{\text{abs}}(r) + C_{\text{alloc}}(r)\big), \qquad B_r = \max\!\left(0.01,\, B_r^{\text{base}} - \beta_r\right)$$

### 4. Future Opportunities & Opponent Modelling
- **Future Positioning:** Evaluates avoided repositioning fuel for up to the top 2 announced future trades, scaled by a conservative probability proxy based on distance to competitors and operating costs (capped at `18%` of $B_r^{\text{base}}$).
- **Opponent Price Diagnostic:** Tracks rolling robust summaries of opponent locations and auction outcomes to estimate market prices. This is used strictly as a diagnostic and does not override cost-based bidding.

### 5. Post-Auction Scheduling & Local Search
Upon receiving awarded contracts, the agent constructs diverse feasible insertion orders, repairs any unscheduled awards, and ranks candidates by estimated net income (falling back to fulfilment maximisation if penalty estimates are unreliable). A bounded neighbourhood search then tests vessel-to-vessel moves and stop reorderings, accepting only verified, lower-cost schedules that preserve full coverage.

---

## Experimental Evaluation

### Auction-Scale-Aware Agent (40 Trades/Auction, 13 Rounds)
Evaluated on the MABLE playground across two opponent fields (3-company and 25-company, where the 25-company field included 12 *Arch Enemy* and 12 *Scheduler* agents):

| Opponent Field | Rank | Contracts Won & Fulfilled | Revenue | Fuel Cost | Penalties | Net Income |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **3 Companies** (2 rivals) | **1 / 3** | **20 / 20** (100%) | 15,774.43 | 18,388.20 | 0 | **-2,613.78** |
| **25 Companies** (24 rivals) | **2 / 25** | **11 / 11** (100%) | 13,632.02 | 17,294.98 | 0 | **-3,662.96** |

> *All 31 awarded contracts across both evaluations were fulfilled with zero non-delivery penalties.*

### Sequential Development Progression
Earlier development checks tracking the impact of successive algorithmic additions (zero penalties across all runs):

| Configuration | Won | Revenue | Fuel Cost | Net Income |
| :--- | :---: | :---: | :---: | :---: |
| Integrated baseline | 9 | 9,267.76 | 14,241.34 | -4,973.58 |
| Income-aware / local search | 10 | 9,753.27 | 14,725.65 | -4,972.38 |
| Diversified plans | 9 | 9,872.39 | 14,241.34 | -4,368.95 |
| Future model v2 | 9 | 9,887.73 | 14,241.34 | -4,353.61 |
| Quality-weighted plans | 9 | 9,899.18 | 14,241.34 | -4,342.16 |

---

## Getting Started

### Prerequisites
- Python 3.8+
- MABLE Shipping Trading Simulator environment

### Installation
```bash
git clone https://github.com/KUMAIL261103/MABLE-shipping-trading-agent.git
cd MABLE-shipping-trading-agent
pip install -r requirements.txt
```

### Running the Agent
Update the command below to match your main entry-point script:
```bash
python main_compitition_playground.py
```

---

## Authors (COMP6203 Group 6)

- **Iqra Siddiqui** — `islu26@soton.ac.uk`
- **Adeeba Rafi** — `ar2u26@soton.ac.uk`
- **Kumail Ghadiali** — `ksg1u26@soton.ac.uk`
- **Serov Pereira** — `snp1g26@soton.ac.uk`

---

## References

1. W. Mai, X. Ou, X. Liao, and H. Zhang, *"Fast Scheduling and Robust Pricing: An Automated Agent Framework for Competitive Shipping Company Operations under Sealed-Bid Second-Price Auctions,"* AAMAS 2025 Maritime Shipping Competition Report, 2025.
2. [Maritime Shipping Competition (AAMAS 2025)](https://jbuerman.github.io/Maritime-Shipping-Competition-AAMAS2025/) — Competition overview and agent documentation.
3. *MABLE Shipping Trading Simulation Learning Guide*, COMP6203 Intelligent Agents, University of Southampton.
