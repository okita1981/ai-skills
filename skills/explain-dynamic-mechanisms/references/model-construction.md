# Dynamic Model Construction

## Contents

1. System boundary
2. Structural vocabulary
3. Model-building sequence
4. Update rules and units
5. Nonlinear behavior
6. Competing mechanisms
7. Model reduction

## 1. System boundary

State the focal outcome, population, geography, process, and time scale. Include upstream or downstream elements only when they change the behavior under study.

Use this compact specification:

```text
Learning question:
Boundary:
Time step and horizon:
Focal outcome:
External inputs:
Endogenous variables:
Excluded factors:
```

## 2. Structural vocabulary

- **Stock:** accumulated quantity, such as inventory, queued vehicles, active customers, cash, or untreated patients.
- **Flow:** rate entering or leaving a stock per unit time.
- **Capacity:** maximum sustainable throughput during a period.
- **Buffer:** stock or slack that absorbs variation before visible failure.
- **Delay:** elapsed time between cause, observation, response, or effect.
- **Threshold:** level at which behavior changes discontinuously or a decision rule activates.
- **Reinforcing loop:** change that produces more change in the same direction.
- **Balancing loop:** response that opposes deviation.
- **Shock:** external change not explained inside the model.
- **Intervention:** controllable change intended to alter system behavior.

## 3. Model-building sequence

1. Define the outcome behavior over time.
2. Identify the stock whose accumulation creates that behavior.
3. Identify inflows and outflows.
4. Add capacity and buffer constraints.
5. Add delays only where timing changes the outcome.
6. Add decision rules or behavioral responses.
7. Add reinforcing or balancing feedback.
8. Add intervention points.
9. Remove any element that does not change the learning result.

For every edge, record:

| From | To | Relationship | Direction | Delay | Evidence status |
|---|---|---|---|---|---|

Relationships may be `flow`, `constraint`, `decision rule`, `causal influence`, `observed association`, or `hypothesis`.

## 4. Update rules and units

Use explicit stock accounting:

```text
stock(t+1) = stock(t) + inflow(t) - outflow(t)
```

Check that all terms share compatible units. A monthly quantity cannot be added directly to a daily rate. A percentage is not a quantity until its base is specified.

Prefer normalized indices when absolute calibration is absent:

```text
baseline supply = 100
baseline demand = 100
inventory expressed as periods of baseline demand
price response expressed as an illustrative index
```

Label all illustrative functions. Avoid false precision; round interface values to the level justified by the model.

## 5. Nonlinear behavior

Use nonlinear behavior only when the mechanism requires it:

- Capacity saturation
- Buffer exhaustion
- Queue formation
- Threshold-triggered buying or selling
- Reinforcing expectations
- Delayed replenishment
- Substitution limits
- Price or response elasticity that changes by regime

Show the regime change visually. For example, a small supply shortfall may be absorbed while inventory remains above a safety threshold, then cause rapid price or wait-time growth after the threshold is crossed.

Do not choose a nonlinear curve merely to make the output dramatic.

## 6. Competing mechanisms

When more than one explanation is plausible, implement either:

- A scenario selector with distinct mechanisms, or
- A visible assumption toggle, or
- Separate baseline comparisons using the same outcome scale.

Examples:

- Low conversion: poor lead fit versus sales-capacity saturation
- High price: physical scarcity versus precautionary demand amplification
- Congestion: demand above capacity versus disturbance propagation
- Low retention: poor value realization versus cohort mix

State what observation distinguishes them.

## 7. Model reduction

Keep a variable only if removing it changes one of:

- Direction of the result
- Timing of the result
- Threshold location
- Bottleneck location
- Intervention ranking
- Main learning outcome

Aggregate variables that behave alike. A simpler transparent model is preferable to an opaque model with more apparent realism.
