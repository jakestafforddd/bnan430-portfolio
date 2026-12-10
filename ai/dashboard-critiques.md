# AI critiques of my featured dashboards

**Tool:** Claude (Anthropic) · **Date:** December 9, 2026

For each piece, I asked for a critique of the explanatory dashboard as it was published before revision, using the Storytelling with Data framework (context, visual selection, clutter, focus, aesthetics and accessibility, storytelling). The prompt asked for the five changes that would most help the decision maker, ranked by impact, without changing numbers or inventing data.

## Pt. 1: Which subcategory should go on a margin-recovery plan? (Southwest Office Solutions, VP of Merchandising)

| # | Area | Suggested change | Decision |
|---|---|---|---|
| 1 | Visual selection | Replace the waterfall with a bar chart sorted by profit. Subcategories have no natural order, so a running total implies a sequence that does not exist. | **Accepted.** It matched my instructor's comment, and a common baseline makes the ranking readable in seconds. |
| 2 | Storytelling | State the recommendation and the number in the title instead of a comparison the chart does not show. | Accepted |
| 3 | Focus | Color only Tables. Coloring all three negative subcategories splits attention across three candidates when the decision is one. | Accepted |
| 4 | Clutter | Drop the "Running Sum of Profit" axis and label the losses directly, as currency. | Accepted |
| 5 | Context | Add a second chart of Tables profit by discount level to explain why it loses money. | **Rejected.** The VP is choosing which subcategory, not diagnosing why. A second chart would compete with the one comparison that carries the decision. The 26% average discount stays in the design notes and the exploratory view. |

## Pt. 2: Which account-policy change should be funded? (Southwest Office Solutions, VP of Sales)

| # | Area | Suggested change | Decision |
|---|---|---|---|
| 1 | Context | Cost to serve as a percent of revenue makes Managed look like the problem, but Managed is the most profitable tier after service costs. Re-test the recommendation on dollars. | **Accepted.** Re-testing showed the money is lost to deep discounts, so I rebuilt the chart around profit by discount level. |
| 2 | Storytelling | Lead the title with the action, and show the title's number on the chart. | Accepted |
| 3 | Focus | Use one focus color on what you recommend changing; remove the color gradient and the average line. | Accepted |
| 4 | Aesthetics and accessibility | Name the decision maker's role, add a source line, and make the logo visible. | Accepted |
| 5 | Visual selection | Plot every order line as a scatter of discount against profit with a trend line. | **Rejected.** 9,906 overlapping marks would hide the break point. Twelve bars show exactly where profit turns negative, which is what sets the cap. |

## Pt. 3: Which cards belong in one early-replacement batch? (Bear Down Bank, Director of Card Operations)

| # | Area | Suggested change | Decision |
|---|---|---|---|
| 1 | Storytelling | Replace the topic title "Early Replacement Batch" with the count and the cost. | Accepted |
| 2 | Context | Show the cards left out of the batch, so the reader sees why it is 917 and not all 1,693 non-contactless cards. | **Accepted.** The excluded 776 cards are the evidence for the cutoff, so each card type now shows both groups side by side. |
| 3 | Focus | The blue gradient repeats what bar length already shows. Use one focus color for the batch. | Accepted |
| 4 | Clutter | Move the paragraph under the chart to the design notes; keep one line on the page. | Accepted |
| 5 | Visual selection | Replace the chart with a single large KPI tile: 917 cards, $7,336. | **Rejected.** A number alone does not show which cards are in the batch or why the others are out, and the Director asked for the evidence. |
