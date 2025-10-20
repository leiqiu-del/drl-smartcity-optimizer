
# RL Formulation (Multi-Domain, Multi-Agent)

- **Agents**: intersections, substations, pumps, trucks.
- **State**: per-agent observations + global context (prices, weather, events).
- **Action**: phase changes / setpoints / valve toggles / route steps.
- **Reward**: weighted sum or Pareto vector: delay, cost, emissions, violations.
- **Constraints**: safety limits, budgets, phase min/max, N-1 grid security (proxy).
