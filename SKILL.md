---
name: visual-explainer
description: "Design and refine visual explanations in any subject. Use for figures, diagrams, animations and illustrated pages that make relationships clear in one effortless read."
---

# Visual explainer

Goal: **first read**. The reader understands each figure on first look, without asking anyone or opening another document, and finds every detail the figure's question needs and nothing else.

## Concepts

Each concept is a principle, then the reason it holds.

1. **One question per figure.** Use the question to decide what the figure must explain. Choose the title according to the figure's purpose. A second question gets a second figure. A figure that serves several questions gives the eye no place to start.
2. **Needed detail, all of it.** Draw the real elements the question involves (the actual parts, connections, sizes, and timings) and omit background that cannot change the answer. Readers reject the toy version and the cluttered version alike.
3. **Source terms and notation.** Use the names, symbols, and number formats of the source and its team (for example its own variable names, its numbering, hex where it writes hex), defined where each first appears. A coined label is one more thing to decode and can collide with an existing meaning.
4. **Give the eye a starting point.** Sketch the answer in one line. Place the decisive object, difference or bottleneck where the eye enters. Give it the strongest contrast. Keep context readable and quieter. If everything competes, remove decorative borders and secondary emphasis first.
5. **Choose the layout by the question.** Show who connects to whom with paths. Show ownership with boundaries. Stack ordered steps vertically when labels need width. Use a timeline for when, aligned alternatives for what changed, and a common scale for how much. Keep causes beside effects. Read each arrow as a sentence. Label it “next”, “sends”, “blocks” or the actual relation if direction alone leaves room for doubt. Use separate conventions for different meanings.
6. **Choose what stays visible.** Keep both endpoints visible for comparisons. Use motion when a reader needs to follow a changing object or see an intermediate state. Start at the revealing moment. Provide previous, play/pause, next, reset and a position counter. Let the reader inspect a paused frame without remembering the last one.
7. **Spend visual distinctions sparingly.** Start with position and direct labels. Where similar items get confused, use shape for kind, restrained color for recurring identity, or a labeled outline for state. Give each distinction one meaning across views. Check in grayscale. If another color or shape needs a larger key, first try grouping, alignment or a second focused view.
8. **Put words where they resolve a question.** Label numbers with their subject and units. Place a short key near unfamiliar shorthand. Mark the prerequisite, capacity or exception beside the outcome it controls. Distinguish a required order from one possible order. Keep citations separate from the reading path.
9. **Concrete values.** Use source values alongside the rule. Identify invented examples explicitly. Values make the rule checkable.
10. **Small steps from the last accepted version.** Change only what the feedback names and keep everything the reader already accepted. Redesigns swing between extremes and lose what worked.

## Steps

1. **Question and source.** Write the figure's question and find its source (code, spec, data, team document). When two sources disagree on a fact, put both versions to the user with what each would change in the figures, and draw the one they choose. Done when every value you plan to show has a source location or an explicit illustration or inference label and every disagreement is settled.
2. **Plan.** List the elements the question needs and run the necessity check on the list. For a sequence, sketch one concrete case across the views. Let each result raise the next question. Retain names, relative positions and appearance. Carry the decisive fact into the next view so the reader can keep moving forward.
3. **Draw.** Use the host's inline visual tool for a figure in a reply; build an artifact or HTML page for a sequence of figures or anything wider than about 680px.
4. **Check**, then show.
5. **Refine** from feedback, following concept 10.

## Checks

- **Sufficiency:** a reader can answer the figure's question from the figure alone and trace every value to its source. Add whatever is missing.
- **Necessity:** each element, if removed, would leave the question unanswerable or a value untraceable. Remove every element that fails.
- **Cold reader** (pages and key figures). Prepare three questions and verified answers about the claim, its cause and a changed case. Where authorized, give a fresh `sonnet` reviewer the rendered view alone. For motion include opening, decisive and final frames. Withhold the source, code and answers until the reviewer responds. Then compare with the answers, inspect the code and check labels against the source vocabulary. Respect data boundaries. If review is unavailable, report the gap and perform local checks. Repair any missed link. Correct answers alone cannot establish an effortless read.
- **Continuity.** Follow the same subject through every view in order. Cover the previous view. If the reader must look back, repeat the relevant state locally. If a symbol is ambiguous, label the object before adding a legend. If a decorative panel contains only prose, draw the actual relationship or use plain text.
- **Legibility:** labels in the reader's language; text at least 12px, 11px only for secondary labels; the figure fits 680px or scrolls sideways.

## Contrasts

Read [reference/contrasts.md](reference/contrasts.md) before drawing or refining. If this skill’s optional `reference/local/` examples exist and the current agent may process them entirely on this device, consult them too. Otherwise use the shared examples alone. Compare the worked alternatives and prior feedback. They illustrate the concepts; build each figure fresh from its own question.

## Pages

- A brief, review, or record is an explainer: this skill's style replaces the host's default document style and line budget.
- Order figures by what the reader needs next. Show the explanation first, then the full requested record in plain view. Keep essential facts and requested detail accessible without clicks.
- Keep the page in a folder the host can preview and publish from; some hosts refuse files outside the session's folders.

## Evidence and limits

[Text–picture cues](https://www.sciencedirect.com/science/article/abs/pii/S1747938X15000664) can help readers connect related information. [Proximity alone](https://doi.org/10.1037/edu0000372) does not establish lower mental effort. Treat layout choices as hypotheses to check in the actual rendering.
