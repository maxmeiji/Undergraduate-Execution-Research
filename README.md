# Optimal Execution and Market Microstructure

**Internal undergraduate research project**

[Original lab project page →](https://nycufinancelab.github.io/LabWebsite/Students/IMF112%E7%BE%85%E6%98%8E%E5%BF%97/)

This overview explains how a large parent order can be divided into smaller trades while accounting for market impact, inventory exposure, available liquidity, and a completion deadline. It presents the mathematical ideas and decision logic used to study the execution problem.

## Core concepts

| Framework | Decision logic |
| --- | --- |
| TWAP | Distribute an order evenly across equal time intervals. |
| VWAP | Allocate shares according to an estimated intraday market-volume profile. |
| Almgren–Chriss | Balance expected execution cost against execution-cost variance through a chosen risk-aversion parameter. |
| Bertsimas–Lo | Use dynamic programming to choose each trade from the current state and the expected cost of completing the remaining order. |
| Resilient limit-order book | Account for liquidity consumed by a trade and the recovery of that liquidity before subsequent trades. |

### Almgren–Chriss: cost versus inventory risk

The schedule minimizes expected execution cost plus a variance penalty:

$$
\min_x \mathbb{E}[C(x)]+\lambda\mathrm{Var}[C(x)].
$$

The parameter $\lambda$ expresses a risk preference. Under the basic constant-impact, no-drift assumptions, zero risk aversion gives equal trading across equal intervals. Positive risk aversion generally shifts execution earlier to reduce inventory exposure. The efficient frontier makes that trade-off explicit.

### VWAP: follow the volume profile

The market's volume-weighted average price is:

$$
\mathrm{VWAP}=\frac{\sum_i p_iq_i}{\sum_iq_i}.
$$

An execution schedule uses estimated volume weights $w_k$ to allocate the parent order $Q$: $n_k=Qw_k$. Busier periods receive larger allocations. Spread, depth, and volatility still matter when deciding how aggressively to execute those allocations.

### Bertsimas–Lo: include future consequences

Dynamic programming evaluates each candidate trade using its immediate cost and the expected best cost of finishing afterward:

$$
V_t(s_t)=\min_{a_t}\mathbb{E}\left[c_t(s_t,a_t)+V_{t+1}(s_{t+1})\mid s_t,a_t\right].
$$

The state includes remaining inventory and relevant market information. The deadline forces completion; each earlier decision accounts for how much inventory it leaves for subsequent periods.

## Resilient limit-order book

A purchase consumes ask-side liquidity. **Depletion** describes its lingering effect on the book; **resilience** describes how that effect recovers. Remaining depletion is distinct from the shares still needed to complete the order.

$$
E_t=X_t-\int_0^t h(E_s) ds.
$$

- $X_t$: cumulative shares purchased.
- $E_t$: remaining depletion, measured in share-equivalents.
- $h(E_t)$: recovery rate of depletion.

Book shape converts depletion into price displacement, $D(E)$. The impact cost of a new purchase of $q$ shares is the area along the portion of the book it consumes:

$$
\mathrm{ImpactCost}(E,q)=\int_E^{E+q}D(u) du.
$$

### [Click here → Open the interactive board](https://maxmeiji.github.io/Undergraduate-Execution-Research/book-resilience.html)

[![Explore depletion, book shape, and resilience](order-book-preview.svg)](https://maxmeiji.github.io/Undergraduate-Execution-Research/book-resilience.html)

**[Open the interactive order-book board](https://maxmeiji.github.io/Undergraduate-Execution-Research/book-resilience.html)** · [View the standalone HTML source](book-resilience.html)

Adjust the book shape, recovery rate, waiting time, and trade stage. The board connects cumulative purchases to remaining depletion, marginal price displacement, and total purchase expenditure. Its quantities and prices are synthetic teaching inputs. GitHub's Markdown viewer displays this preview and link; the controls run on the linked page.

## Reinforcement learning: the standard decision loop

The execution problem can be expressed as a finite-horizon interaction between an **agent** and an **environment**. The diagram shows the standard loop and the reward-design logic at a conceptual level.

![Agent–environment loop with execution state, action, reward, and policy logic](rl-execution-loop.svg)

| Component | Execution interpretation |
| --- | --- |
| State $s_t$ | Remaining inventory, time to deadline, observed prices, spread, volume, and available depth. |
| Agent and policy $\pi(a\mid s)$ | A decision rule mapping the current state to a feasible child-order action. |
| Action $a_t$ | Child-order size and execution aggressiveness within the remaining order and liquidity constraints. |
| Environment | Order-book interaction: fills, execution prices, liquidity consumption and recovery, inventory updates, and elapsed time. |
| Reward $r_{t+1}$ | Feedback tied to execution cost, with optional inventory and deadline penalties. |

### Reward design and underlying logic

The reward should encourage completing the required order at favorable execution prices, while accounting for the consequences of trading aggressively or waiting. The following is a **conceptual specification**, rather than a claim about a particular historical implementation:

$$
r_{t+1}=-c_t-\beta\left(\frac{I_{t+1}}{Q}\right)^2\frac{\Delta t}{T}-\kappa\mathbf{1}_{t+1=\mathrm{terminal}}\left(\frac{I_{t+1}}{Q}\right)^2.
$$

Here $I_{t+1}$ is the inventory still to execute, $Q$ is the original quantity, and $T$ is the execution horizon. The nonnegative weights $\beta$ and $\kappa$ control the inventory-exposure and terminal-inventory penalties.

For a fixed arrival-price benchmark $p_0$, a consistent incremental execution-cost term is:

$$
c_t=\frac{d q_t(p_t-p_0)+f_t}{Qp_0},\qquad d=+1\text{ for buys},\quad d=-1\text{ for sells}.
$$

- **Execution cost:** worse fills and fees reduce reward. Spread and market impact are reflected in the fill price; they should not be charged a second time without a separate cost definition.
- **Inventory exposure:** the optional inventory penalty discourages leaving too much unfinished for too long.
- **Completion:** a defined final execution rule handles remaining inventory; the terminal penalty discourages reaching the deadline unfinished.
- **Feasibility:** cap child orders by remaining inventory and enforce the execution rules. An impossible action should be prevented rather than rewarded through unrealistic fills.
- **Policy logic:** use the resulting state and reward to improve future decisions over the full execution horizon. Minimizing one trade's immediate cost alone can leave an expensive final trade.

## What this work develops

- Translating an execution problem into states, actions, objectives, and constraints.
- Understanding the trade-off between market impact, waiting, and inventory exposure.
- Using dynamic programming and mathematical models as interpretable decision frameworks.
- Connecting order-book shape and resilience to marginal prices and execution cost.
- Designing reward feedback that aligns an adaptive policy with order completion.
