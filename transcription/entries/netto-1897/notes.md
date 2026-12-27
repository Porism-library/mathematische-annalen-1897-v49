# Notes: netto-1897 (Eine arithmetische Formel)

One page, PDF 152 (printed p. 148, no page number printed on it). Text from OCR checked word by
word against zooms; all mathematics read from zooms (300 dpi, 600 dpi for the coefficient 247).
`./scan validate`: clean, every reference has its target.

## What was done
- Title, `<author>E. Netto</author>`, printed byline in a comment (conventions: Byline).
- The heading's line "(Mitgetheilt von E. Study)." is kept as a first paragraph, word for word,
  since the text is Study's, in the first person, and the line says so. Reviewer: a different
  placement (comment only, or something in the title block) is possible; there is no precedent
  in the other entries.
- Three displays on the page, three `md` in the file (the last has six `mrow`s, aligned on
  the plus signs as printed).
- The spaced "Netto" in the text is plain text, as other entries treat letter-spaced names.
- The ornament rule closing the article is left out (typography).

## Looks wrong in the original (kept as printed)
- PDF 152, the 120N formula, fifth line: "+ 247(λ+λ′)". With λ′ = 0 the formula should equal
  120·binom(λ+5,5) = λ⁵+15λ⁴+85λ³+225λ²+274λ+120, as the last sentence says; every other
  coefficient matches, so 247 looks like a transposition of 274. The page prints 247 clearly
  (zoom c247.png, 600 dpi). A comment in the file says so.

## Judgments for the reviewer
- PDF 152, "zwei anderen ϰ, ϰ′" and the equation "3ϰ", "3ϰ′": the glyph is the curly open
  kappa form (not the crossed italic x of this typeface), so written `\varkappa`. The
  conventions file lists x/ϰ as unsettled: flagged here.
- PDF 152, first display: between Σ and "(2j+1)" the print shows a small mark, like a broken
  parenthesis or speck ("Σ\(2j+1)"); read as nothing, the formula `\Sigma (2j+1)...`.
- The reference "Math. Ann. Bd. 40, S. 542" points outside this book (XREF comment);
  "Math. Ann." marked `pubtitle`.

## Conventions to add
- None needed beyond the existing ones, unless the reviewers fix a rule for a
  "Mitgetheilt von ..." line under a byline.

## Renumbered divisions
- None.
