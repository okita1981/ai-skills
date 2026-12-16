---
name: explain-dynamic-mechanisms
description: "Turn complex social, economic, operational, scientific, policy, market, or business phenomena into evidence-bounded dynamic explanations and interactive simulations. Use when a user wants to understand how a mechanism unfolds over time, why a small change becomes amplified, where a system jams or crosses a threshold, how stocks and flows interact, what feedback loops or delays matter, or what happens when assumptions and intervention variables are adjusted. Produce an animated step-through explanation, an adjustable mechanism lab, or both; distinguish explanatory, exploratory, calibrated, and predictive models; expose assumptions and uncertainty rather than presenting illustrative coefficients as forecasts."
---

# Mechanism Lab

Turn hard-to-read prose into a mechanism that people can watch, manipulate, and question. Model only the minimum structure needed to explain the phenomenon; do not convert every noun into a node or every correlation into causality.

Read [references/model-construction.md](references/model-construction.md) for every substantive task. Read [references/evidence-and-model-status.md](references/evidence-and-model-status.md) whenever claims, coefficients, source material, or prediction are involved. Read [references/interaction-and-output-contract.md](references/interaction-and-output-contract.md) before creating the final interactive output.

## Establish the learning question

Identify:

- What phenomenon the user wants to understand
- What change, propagation, bottleneck, threshold, delay, or intervention is confusing
- Who will use the explanation and what they should be able to see or decide afterward
- Whether the goal is explanation, exploration, calibration, or prediction
- What evidence, source material, or data is available

Ask at most three questions only when the answers materially change the model. Otherwise proceed with explicit assumptions.

## Separate reality from the model

Classify consequential statements as:

- Observed fact or measured relationship
- Supported causal mechanism
- Plausible causal hypothesis
- Simplifying assumption
- Adjustable scenario input
- Derived model output
- Unknown or omitted factor

Never make a polished animation hide weak evidence. Preserve alternative mechanisms when they imply different system behavior.

Assign one model status:

- `Explanatory`: simplified mechanism for understanding
- `Exploratory`: scenario model for testing assumptions
- `Calibrated`: parameters adjusted to observed data
- `Predictive`: validated for a stated prediction domain

Use the least ambitious status supported by the evidence. A model can have two statuses, such as `Explanatory / Exploratory`, but never inherit `Predictive` merely because it produces numbers.

## Build the dynamic mechanism

Identify only the elements that drive behavior:

- Stocks: quantities accumulated over time
- Inflows and outflows: rates changing a stock
- Capacity and bottlenecks
- Delays and lags
- Thresholds and regime changes
- Reinforcing and balancing feedback loops
- Buffers and slack
- External shocks
- Decision rules and behavioral responses
- Intervention points

Define the unit and update rule for every numeric variable. Use dimensionally coherent relationships. If coefficients are illustrative, label them and keep outputs relative or indexed unless absolute values are justified.

Create at least one materially different scenario or competing mechanism when the issue is consequential. State which observation would distinguish them.

## Choose the smallest useful experience

Use one or both:

### Animated explanation

Use when the main need is to understand sequence and propagation. Provide play/pause or step controls and update one dominant visual as the mechanism unfolds. Highlight the current cause, state change, and downstream consequence without filling the screen with prose.

### Adjustable mechanism lab

Use when the user wants to ask “what if,” find a tipping point, compare interventions, or learn sensitivity. Expose only decision-relevant inputs. Show the resulting stock, flow, congestion, price, wait, conversion, or comparable outcome directly in the mechanism.

Do not add controls for variables that do not materially change the behavior. Do not imply that the slider range is a verified real-world range unless sourced.

## Create the interactive output

Prefer an interactive HTML experience when motion, time, or adjustable inputs matter. Use a static diagram only when labeled nodes and edges fully explain the request.

The output must make visible:

- What is changing now
- What caused that change
- Where the effect travels next
- Where accumulation or congestion occurs
- When the system crosses a threshold or changes regime
- Which inputs are user-controlled
- Which outputs are modeled
- The model status and material assumptions

Keep methodological detail outside the dominant visual unless it is needed to interpret the result.

## Verify behavior

Before returning:

1. Test baseline, low, and high settings.
2. Confirm every control changes the intended variable.
3. Check conservation or accounting identities where relevant.
4. Confirm delays, thresholds, and feedback directions behave as described.
5. Test one counterintuitive case and one intervention case.
6. Check that displayed claims match the model status.
7. Confirm the experience remains usable at narrow widths and by keyboard.

If the model behaves implausibly, fix the model or narrow its claim; never disguise the problem with presentation.

## Return the result

Keep the response concise. Provide:

- The interactive explanation or simulation
- One sentence describing what it helps the user observe
- Model status
- Material assumptions and omitted factors
- What data would be required to calibrate or validate it

For a requested concept only, return a mechanism specification rather than pretending an implementation was created.

## Guardrails

- Do not turn correlation or temporal order into causality without qualification.
- Do not invent precise coefficients, thresholds, elasticities, probabilities, or time lags.
- Do not present illustrative outputs as real-world forecasts.
- Do not hide uncertainty to make the story cleaner.
- Do not overfit a phenomenon into one elegant causal chain when competing explanations remain material.
- Do not expose every variable; preserve cognitive clarity.
- Do not confuse a buffer being depleted with the original shock.
- Do not omit units, time basis, population, or system boundary from numeric models.
- Do not use animation decoratively; motion must encode sequence, propagation, accumulation, or state change.
- Do not recommend policy or business intervention solely from an uncalibrated explanatory model.
