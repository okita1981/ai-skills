# Judgment cases

Guardrails say what must not happen. These cases show judgments — what was chosen for a particular
source, what happened, and why. Read them for the reasoning. **Never copy a layout, scene, or
composition from them**; none of the runs below reached “ready to show people.”

Each case: the source situation · the decision · the outcome · the lesson · where the lesson stops.

## From this Skill's own runs

### 1. One element changing beats pages replacing pages

- **Source situation:** a proposal deck whose own argument described one thing changing over time.
- **Decision:** the first build replaced one screen with the next. The rebuild kept a single
  persistent element on screen and changed it cue by cue.
- **Outcome:** the first build read as “a PowerPoint that moves a bit.” The rebuild was judged
  clearly better in that part, and the overall feel was received well.
- **Lesson:** continuity of one object lets the audience follow change; replacement makes them
  start again on every screen.
- **Stops at:** the source must actually describe the change. Carrying an element forward also
  asserts that it still matters.

### 2. A verbatim phrase can still become a false claim

- **Source situation:** the same deck, containing a real phrase from the document.
- **Decision:** the phrase was promoted to a headline concept and placed under a stage label the
  Skill had invented (a “before”-type word).
- **Outcome:** rejected at human review, together with other unnatural wording and overlaps. Every
  word traced to the source; the label and position added a relationship the document never made.
- **Lesson:** audit words, label, position, and size as one claim. Fidelity of the string alone
  cannot catch this.
- **Stops at:** a stage framing is fine when the source states it, the presenter states it, or a
  human approves it.

### 3. Correct restraint is not the same as a memorable result

- **Source situation:** an 18-page strategy-and-KPI document with objectives, a three-part
  strategy, a stated concept, KPI groups, and no actual values, targets, or formula.
- **Decision:** Traverse and Accumulate for the strategy path, Inspect for the KPI groups, Resolve
  back to the stated concept. Calculate and Simulate were rejected because nothing supported them.
- **Outcome:** a complete offline experience, judged acceptable and not off-target — but “so-so.”
- **Lesson:** the restraint was right; it was not enough. *Interpretation, not a recorded human
  finding:* the build had no single moment designed to be remembered. That gap is why the Skill
  now requires a signature moment and three concepts before building.
- **Stops at:** do not answer “so-so” by adding calculation the source does not support.

### 4. A shared renderer flattens every document

- **Source situation:** many documents, before this Skill existed.
- **Decision:** parse each document into a plan and draw it with common components.
- **Outcome:** structurally valid output, repeatedly not something anyone wanted to present.
- **Lesson:** a common renderer can only draw what it was built to draw; the document's own logic,
  brand, and order of explanation are what get lost. Share behaviour, not composition.
- **Stops at:** behaviour plumbing (navigation, reset, keyboard, reduced motion) is safe to share —
  see `assets/runtime/presentation-runtime.js`.

## Established techniques from outside this project

These are well-known ideas in information design, stated as techniques. Apply them only where the
source supports the relation they display.

- **Reactive numbers in explanatory text** (Bret Victor, *Explorable Explanations*, 2011): a figure
  inside a sentence can be adjusted, and the dependent figures in the same sentence update. Here it
  suits Calculate only when the source states the formula and the range.
- **Overview first, zoom and filter, then details on demand** (Ben Shneiderman, 1996): keep the
  whole visible while one part is opened. Here it suits Inspect, Reveal, and Filter, and answers
  audience questions without leaving the overview.
- **Small multiples** (Edward Tufte): the same frame, scale, and axis repeated for each option, so
  only the data differs. Here it suits Compare; change the subject, never the geometry.

## Adding a case

After every human review, add at most one case, in the same five parts. Record the reviewer's words
where possible, mark your own interpretation as interpretation, and state where the lesson stops.
Do not add a case that exists only to justify a layout.
