# Contrasts

Rejected and accepted versions of the same figure, with the reader's reason. All come from one review of a hardware datapath figure series, with names and values made generic, so carry over the principle, never the layout or the domain. Add pairs from other subjects as they arise; varied pairs teach the principle better than pairs from one domain.

## 1. Toy overview → real structure (concept 2)

- **Rejected:** six plain boxes in a column: memory → prep → multiply → collect → post-process. Reader: "too simplified; I want the exact design."
- **Accepted:** the elements that answer the question, drawn as they exist: every compute unit, the one input port into the first unit, the forwarding chain to the others with the delay each stage adds.

## 2. Many questions in one figure → one question (concept 1)

- **Rejected:** one panel holding a spec card, a simulator, a diff toggle, a map strip, captions, and "kept / added" tags on every part. Reader: "too much info, no clear direction; what am I supposed to look at?"
- **Accepted:** one figure, one question: "How is the compute array built?" Every unit drawn, blocks and sub-blocks labeled, a one-line key, nothing else.

## 3. Coined labels → source terms (concept 3)

- **Rejected:** labels the drawer made up, such as "Block 0", "rows M 0–15", slot "(x4, z0)". Reader: "don't invent new terms; use the names we use."
- **Accepted:** the team's own symbols and unit names, index ranges in its notation, addresses in hex as the team writes them.

## 4. Supporting machinery → only what the question involves (concepts 2, 4, 5)

- **Rejected:** the input path with every buffer, converter, and queue it passes, all as same-looking boxes. Reader: "Are the queues even relevant? I can't tell data from module."
- **Accepted:** the main data (dashed) on the left; the compute units (solid) inside their array on the right; the side input (dashed) directly above the array, entering the first unit only, passed down the chain.

## 5. Motion for structure → static structure, motion for order (concept 6)

- **Rejected:** a cycle-by-cycle animation of input chunks entering units. Reader: "Why animate? A simple block diagram of the path is enough."
- **Accepted:** the static chain diagram for who-feeds-whom; animation kept only for the result writes, where the order of writes over cycles is the point.

## 6. Full table and greyed history → current write in place (concepts 7, 8, 9)

- **Rejected:** a full address table per memory bank, earlier writes faded to 35%, and a rule paragraph above the figure. Reader: "earlier writes greyed too much; do we need the full table?"
- **Accepted:** each unit directly above the memory group it writes; this cycle's data as a chip showing its index ranges; the size on one side of the arrow, "write / address" on the other; earlier state at 65%; the address formula below the figure.

## 7. Narration → layout that leads (concepts 1, 8)

- **Rejected:** "Look at the middle column" lines above each step. Reader: "no need for that."
- **Accepted:** no narration; the question in the title and the left-to-right flow tell the eye where to go.
