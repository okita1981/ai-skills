# Evidence and Model Status

## Contents

1. Claim classes
2. Model status
3. Parameter provenance
4. Calibration and validation
5. Communication rules

## 1. Claim classes

Classify each consequential relationship:

- **Observed:** directly measured in the stated population and period
- **Supported:** multiple observations or established mechanism support it
- **Plausible:** coherent but not decisively evidenced
- **Illustrative:** introduced to make the explanation operable
- **Unknown:** unresolved and potentially decision-changing

Keep source facts separate from model-derived outputs. A model can faithfully implement a false assumption.

## 2. Model status

### Explanatory

Use to show sequence, accumulation, propagation, or feedback. Parameters may be normalized or illustrative. Do not claim predictive accuracy.

### Exploratory

Use to compare assumptions, scenarios, thresholds, or interventions. Ranges may be hypothetical but must be labeled. Report sensitivity, not forecasts.

### Calibrated

Use only when parameters have been fitted or anchored to relevant observed data. Report source, period, population, estimation method, residual mismatch, and parameters not calibrated.

### Predictive

Use only after out-of-sample, holdout, backtest, or comparable validation within a stated domain. Report error, uncertainty, domain limits, and failure conditions.

Numerical output does not elevate model status.

## 3. Parameter provenance

For every important parameter, record:

| Parameter | Meaning and unit | Value/range | Source | Status | Sensitivity |
|---|---|---|---|---|---|

Use one provenance label:

- Source measurement
- Derived from source values
- Literature estimate
- User-provided assumption
- Illustrative default
- Fitted parameter

Do not silently tune a parameter until the story looks right.

## 4. Calibration and validation

Calibration asks whether the model can reproduce observed patterns. Validation asks whether it works beyond the data or cases used to construct it.

Minimum calibration path:

1. Confirm variable definitions and units.
2. Establish baseline and comparison periods.
3. Estimate or bound key parameters.
4. Compare modeled and observed behavior over time.
5. Inspect residuals and structural breaks.
6. Test sensitivity and identifiability.
7. Preserve a holdout case when prediction is intended.

If multiple parameter combinations reproduce the same behavior, state that the mechanism is not uniquely identified.

## 5. Communication rules

Always show:

- Model status
- System boundary and time basis
- Which controls are measured versus illustrative
- Material omitted mechanisms
- Whether values are absolute, indexed, or normalized
- What observation would falsify the main mechanism

Use phrases such as:

> This is an explanatory model. It demonstrates how inventory depletion and precautionary buying can amplify a supply shock; it does not estimate the actual price increase.

Avoid phrases such as:

> A 3% increase in demand will cause prices to rise by 17%.

unless the coefficient and prediction domain are empirically supported.
