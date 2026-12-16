# Interaction and Output Contract

## Contents

1. Experience selection
2. Animated explanation
3. Adjustable lab
4. Visual encoding
5. Verification
6. Handoff format

## 1. Experience selection

Choose the smallest experience that answers the learning question.

| Need | Output |
|---|---|
| Understand sequence | Step-through animation |
| See propagation or accumulation | Time-based animation |
| Find sensitivity or threshold | Adjustable lab |
| Compare interventions | Shared-scale scenarios |
| Explain a static dependency | Static diagram |

Use animation plus adjustable inputs only when both are needed. Start with the explanation, then allow exploration.

## 2. Animated explanation

Use one dominant mechanism view. Provide play/pause or previous/next controls. At each step, update:

- Active cause or decision
- State or stock being changed
- Direction and timing of propagation
- Current bottleneck, threshold, or feedback response

Keep step labels short. Motion must encode process, not decoration.

## 3. Adjustable lab

Limit controls to the variables that answer the user's question. Each control requires:

- Clear label and unit
- Baseline value
- Justified or explicitly illustrative range
- Immediate visual effect
- Accessible current value

Show intervention controls separately from environmental assumptions when that distinction matters.

Avoid a dashboard of disconnected metrics. Put results on the mechanism, time plot, queue, inventory, or flow marks. Use at most three compact numeric summaries when changing metrics are essential.

## 4. Visual encoding

Use consistent encoding:

- Nodes or containers for stocks
- Moving particles or directional marks for flows
- Narrowing channels for capacity
- Accumulation density for queues or inventory
- Faded or offset propagation for delays
- Explicit boundary line for thresholds
- Loop arrows for feedback
- Distinct outline or label for user-controlled inputs

Pair color with labels, position, or shape. Do not rely on color alone.

Design for desktop and mobile widths. Use native controls and keyboard interaction. Provide accessible text that summarizes the current state.

## 5. Verification

Test these cases:

- Baseline equilibrium or expected steady state
- One small shock absorbed by buffer
- One shock that crosses a threshold
- One delayed intervention
- One strong intervention
- Minimum and maximum control values
- Reset or return to baseline if a reset control is present

Check for impossible negative stocks, flows above capacity without explicit overflow, unit mismatch, runaway loops caused by coding errors, and controls that change labels but not the model.

## 6. Handoff format

Return:

```text
Learning question:
Model status:
System boundary and time basis:
Main mechanism:
User-controlled inputs:
Modeled outputs:
Material assumptions:
Competing mechanism or falsifier:
Data needed for calibration:
```

Keep this handoff concise and place it outside the interactive visual when possible.
