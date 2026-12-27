# Notes: beke-1897-2, "Ueber die Einfachheit der alternirenden Gruppe"

Printed pp. 581–582, PDF 585–586. The whole entry is on these two pages: the heading opens PDF 585 and the dateline ends PDF 586. Nothing from the neighbouring entries appears on either page.

## What was done
- Pass 1: manifest written (`manifest.md`).
- Pass 2: prose from `./scan pagetext`, checked line by line against 300-dpi zooms. All mathematics read from zooms, and the subscripts in the page-582 displays from 600-dpi zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: PDF 585 has 3 and PDF 586 has 5, total 8. The file has the same 8. (1) is numbered `beke-1897-2-eq-1`; "Elemente (1)" is an `xref` to it.
- One footnote, attached at "F. Klein": Klein, *Vorlesungen über das Ikosaeder* p. 18. That work is outside the book, so there is no XREF comment.

## OCR errors corrected (not misprints)
"Abzühlung" → Abzählung, "direete" → directe, "solehe" → solche, "Cireularsubstitutionen" → Circularsubstitutionen, "redueiren" → reduciren, "Trausformation" → Transformation, "Elementeu" → Elementen, "and" → und. In the first paragraph the OCR has "sämtliche", but the page prints "sämmtliche" (PDF 585).

## Looks wrong in the original (kept as printed)
- PDF 585: "Subsitutionen" ("diejenigen Subsitutionen der Gruppe J"). Confirmed on the zoom.
- PDF 586, last display: the page prints `s = (x_1 α_{α_2})(x_i x_k)`. At 600 dpi the second letter is clearly a Greek α (open, with no hook; compare the x's beside it), and its sub-subscript looks like 2. The argument suggests (x_1 x_{α_1})(x_i x_k), i.e. s = σ. **Reviewer: please confirm this reading of the sub-subscript (2 or a broken 1).**

## Judgments for the reviewer
- PDF 586, display σ = (x_1 x_{α_1})(x_i x_k): the k is partly broken on the page and looks like an r. I read it as k, as in (x_1 x_i x_k) a few lines earlier, and left a comment.
- PDF 586, "n + 1 ≥ 5": the sign has a single bar under it, written `\geq` (conventions). The OCR read it as ">"; the zoom shows the bar.
- PDF 585, display (1): written `x_1, x_2, \ldots, x_n, x_{n+1},`. The page prints ". . .," with a comma after the dots, which is the usual list form.
- Dots in the cycle displays (PDF 586) are centred: `\cdots`.
- Γ_n, Γ_{n+1}: the group symbol is an upright, sans-like capital Gamma, written `\Gamma`.
- "1 oder Γ_n" (the identity group), written `<m>1</m>`.
- The letter-spaced "Klein" and the letter-spaced "Budapest" in the dateline are set as plain text, as in the other entries (ahrens-1897). The dateline is a paragraph of its own.
- Closing "bewiesen. —": the dash is kept as `<mdash/>`.

## Renumbered divisions
None.

## Conventions to add
None. The conventions already cover ≥ (`\geq`) and α.
