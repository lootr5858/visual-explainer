---
name: visual-explainer
description: "Visual explanations: figures, diagrams, animations, and explainer pages that a reader understands on first read, with every needed detail and nothing extra. Use when drawing how a system, process, structure, or change works, when building a brief, review, or report page, or when refining a figure from feedback."
---

# Visual explainer

Goal: **first read**. The reader understands each figure on first look, without asking anyone or opening another document, and finds every detail the figure's question needs and nothing else.

## Concepts

Each concept is a principle, then the reason it holds.

1. **One question per figure.** The title states the question or its answer; a second question gets a second figure. A figure that serves several questions gives the eye no place to start.
2. **Needed detail, all of it.** Draw the real elements the question involves (the actual parts, connections, sizes, and timings) and leave out machinery it does not involve (supporting queues, helpers, bookkeeping). Readers reject the toy version and the cluttered version alike.
3. **Source terms and notation.** Use the names, symbols, and number formats of the source and its team (for example its own variable names, its numbering, hex where it writes hex), defined where each first appears. A coined label is one more thing to decode and can collide with an existing meaning.
4. **Kinds look different.** Give each kind of thing one consistent style, such as things that move dashed and things that act solid, and name the styles in a one-line key. The reader must tell what moves from what does the work.
5. **Layout follows the flow.** Inputs on the left, the component that uses them on the right, a side input directly above the part it feeds, a producer directly above its consumer. Position then carries the relationship and arrows stay short.
6. **Motion only for time order.** Animate when the order of events is the point (the steps of a request, writes cycle by cycle); draw static when structure is the point (who feeds whom). Motion spends attention and hides structure.
7. **Now strong, history readable.** Highlight the current step and keep earlier steps visible at reduced strength, about 65%. The reader needs what just changed and its context.
8. **Words in their place.** One line of context or reason above the figure, labels on the elements, the key or formula below. Values that describe one arrow sit on its two sides (size on one, destination on the other). A caveat that changes how the figure reads (an inferred value, a disputed fact) sits on the figure beside the element it qualifies; the source line carries only citations. Text beside what it names gets read.
9. **Concrete values.** Show the actual values of one real case (the indices, sizes, or addresses of one step) alongside the rule. Values make the rule checkable.
10. **Small steps from the last accepted version.** Change only what the feedback names and keep everything the reader already accepted. Redesigns swing between extremes and lose what worked.

## Steps

1. **Question and source.** Write the figure's question and find its source (code, spec, data, team document). When two sources disagree on a fact, put both versions to the user with what each would change in the figures, and draw the one they choose. Done when every value you plan to show has a source location or an "inferred" mark and every disagreement is settled.
2. **Plan.** List the elements the question needs and run the necessity check on the list. Several questions become a sequence of figures, each adding one concept to the one before.
3. **Draw.** Use the host's inline visual tool for a figure in a reply; build an artifact or HTML page for a sequence of figures or anything wider than about 680px.
4. **Check**, then show.
5. **Refine** from feedback, following concept 10.

## Checks

- **Sufficiency:** a reader can answer the figure's question from the figure alone and trace every value to its source. Add whatever is missing.
- **Necessity:** each element, if removed, would leave the question unanswerable or a value untraceable. Remove every element that fails.
- **Cold reader** (pages and key figures): give a fresh `sonnet` subagent only the figure's screenshot and code, ask what it shows plus 3 questions with gold answers, and redraw what it misses. A cold reader cannot tell a coined label from a source term on its own, so also give it the source's terms and ask which labels are not among them. For an animated figure, give screenshots of the frames that carry its point: the opening frame, the frame where the key relationship shows (such as the delay between two parts), and the final state.
- **Legibility:** labels in the reader's language; text at least 12px, 11px only for secondary labels; the figure fits 680px or scrolls sideways.

## Contrasts

Read [reference/contrasts.md](reference/contrasts.md) before drawing or refining: rejected and accepted versions of the same figure, showing where the balance sits. They illustrate the concepts; build each figure fresh from its own question.

## Pages

- A brief, review, or record is an explainer: this skill's style replaces the host's default document style and line budget.
- A page is a sequence of figures in data-flow order, each answering one question; long tables and sources go last in a collapsed drawer.
- Keep the page in a folder the host can preview and publish from; some hosts refuse files outside the session's folders.

## Basis

Anthropic context engineering (right altitude; diverse canonical examples) and skill best practices (high freedom for judgment work); Show and Tell 2025 (instructions plus examples beat either alone); Gentner et al. (comparing cases transfers a principle); Mayer (coherence, signaling, pre-training); Malik et al. 2026 (checking with code plus rendered image). Sources are not bundled; attribution is not independently verified here.
