# Choosing a visual by its job

These illustrative cases show the reasoning behind a revision. The same subject may need two views.

## Why is the line growing?

Two service desks each take one visitor per minute. Three visitors arrive together.

**Weak** — Three paragraphs describe arrival, service and waiting.

**Repair** — Draw the two desks. Place one visitor at each and the third just outside, labeled “waits one minute.” Mark the order as an example. The two occupied desks explain the wait. If the question changes to when each visitor finishes, align service intervals on a minute axis.

## What does the arrow mean?

**Weak** — “Submit → Approved → Published” implies every submission succeeds.

**Repair** — Show review after submission. Label both exits with their conditions. In this example approval publishes immediately, while rejection returns the draft.

```text
Submit
  ↓ next
Review ── rejected ──► Return draft
  │
  └────── approved ──► Publish
```

The labels distinguish order from a conditional outcome.

## Which fare costs less?

**Weak** — Separate price cards make the reader remember a base fee while comparing trip costs.

**Repair** — Compare the same trip counts in the same columns. Keep each rule beside its results.

| Example fare | 2 trips | 4 trips | 6 trips |
|---|---:|---:|---:|
| $2 per trip | **$4** | $8 | $12 |
| $8 pass | $8 | $8 | **$8** |

The middle column shows the tie. Bold identifies the cheaper fare on either side. Color adds no needed distinction.

## Where did the water go?

**Weak** — A moving view of two tanks replaces the starting levels with the ending levels.

**Repair** — Draw both tanks before and after on the same scale. Keep tank A on the left. Label the transfer “3 L from A to B.” Show A falling from 8 L to 5 L and B rising from 2 L to 5 L. The unchanged 10 L total is checkable without replay. Animate only if the path or intermediate flow matters.

## Prior feedback on a detailed drawing

These observations came from one review. Transfer the reasoning to other subjects.
### 1. Toy overview → real structure

- **Rejected:** six plain boxes in a column: memory → prep → multiply → collect → post-process. Reader: "too simplified; I want the exact design."
- **Accepted:** the elements that answer the question, drawn as they exist: every compute unit, the one input port into the first unit, the forwarding chain to the others with the delay each stage adds.

### 2. Many questions in one figure → one question

- **Rejected:** one panel holding a spec card, a simulator, a diff toggle, a map strip, captions, and "kept / added" tags on every part. Reader: "too much info, no clear direction; what am I supposed to look at?"
- **Accepted:** one figure, one question: "How is the compute array built?" Every unit drawn, blocks and sub-blocks labeled, a one-line key, nothing else.

### 3. Coined labels → source terms

- **Rejected:** labels the drawer made up, such as "Block 0", "rows M 0–15", slot "(x4, z0)". Reader: "don't invent new terms; use the names we use."
- **Accepted:** the team's own symbols and unit names, index ranges in its notation, addresses in hex as the team writes them.

### 4. Supporting machinery → only what the question involves

- **Rejected:** the input path with every buffer, converter, and queue it passes, all as same-looking boxes. Reader: "Are the queues even relevant? I can't tell data from module."
- **Accepted:** the main data (dashed) on the left; the compute units (solid) inside their array on the right; the side input (dashed) directly above the array, entering the first unit only, passed down the chain.

### 5. Motion for structure → static structure, motion for order

- **Rejected:** a cycle-by-cycle animation of input chunks entering units. Reader: "Why animate? A simple block diagram of the path is enough."
- **Accepted:** the static chain diagram for who-feeds-whom; animation kept only for the result writes, where the order of writes over cycles is the point.

### 6. Full table and greyed history → current write in place

- **Rejected:** a full address table per memory bank, earlier writes faded to 35%, and a rule paragraph above the figure. Reader: "earlier writes greyed too much; do we need the full table?"
- **Accepted:** each unit directly above the memory group it writes; this cycle's data as a chip showing its index ranges; the size on one side of the arrow, "write / address" on the other; earlier state at 65%; the address formula below the figure.

### 7. Narration → layout that leads

- **Rejected:** "Look at the middle column" lines above each step. Reader: "no need for that."
- **Accepted:** no narration; the question in the title and the left-to-right flow tell the eye where to go.
