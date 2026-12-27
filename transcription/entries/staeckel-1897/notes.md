# Notes: staeckel-1897

Stäckel, "Ueber die Integration der Hamilton'schen Differentialgleichung mittelst
Separation der Variabeln", printed pp. 145–147, PDF 149–151.

## What was done

- Read the OCR (`./scan pagetext 149 151`), looked at each page image, and checked prose and
  every display on 300–600 dpi zooms (`zoom/`).
- Transcribed into `source/entries/staeckel-1897.ptx`: title, author, 7 paragraphs of prose
  with 16 unnumbered displays (PDF 149: 5, PDF 150: 10, PDF 151: 1, the same as the page counts),
  the closing italic sentence, and the dateline.
- `./scan validate`: clean; every reference has its target.
- No macros added, no figures, no changes to main.ptx.

## Judgments for a reviewer

- **Title (PDF 149)**: the scan prints "mittelst"; the job/survey had "mittels". I used
  "mittelst", as printed. The running head on PDF 151 is the short form "Ueber die
  Hamilton'sche Differentialgleichung." (not transcribed).
- **ϰ in ds² = (ϰ(q₁) + λ(q₂))(dq₁² + dq₂²) (PDF 149)**: the conventions leave x/ϰ unsettled
  and ask for each case to be flagged. At 600 dpi the glyph is small, with curled ends, and
  stands next to λ. It is the Greek κ (open ϰ form), not an italic x, so I wrote `\varkappa`.
  Please confirm.
- **"Typus IIᵃ)", "Typus IIᵇ)" (PDF 150, 151)**: printed as II with a small superscript
  upright a/b, followed by a full-size ")". Written as `<m>\mathrm{II}^{\mathrm{a}}</m>)`.
  They are labels from Stäckel's earlier paper (Math. Ann. 35), not in this book, and have
  XREF comments.
- **Italic paper title containing a display (PDF 149)**: the cited paper's title, "Eine
  charakteristische Eigenschaft der Flächen, deren Linienelement ds durch [display]
  gegeben wird", is set in italics around a displayed formula. An `articletitle` cannot
  hold a display, so the two italic runs are `<em>`. I did not use `pubtitle` or
  `articletitle`.
- **"Π₁ . Π₂ = 0" (PDF 149)**: the page prints a baseline full stop between the factors.
  I kept it as `\Pi_1 \,.\, \Pi_2`. Elsewhere (PDF 150, ψ(q₂) · φ(q₁)) the dot is centred,
  and there it is `\cdot`.
- **Last display (PDF 150)**: the big bracket closes after the ω′/ω fraction and carries the
  exponent 2: (Π+α)(𝔡(q₂,α) + 2 ω′(q₂)/ω(q₂))². Transcribed as printed. The next sentence
  speaks of "der zweite Factor".
- **Fraktur letters (PDF 150)**: 𝔡(q₂,α), 𝔣(q₂,α), 𝔤(q₂,α) are `\mathfrak{d,f,g}`. The
  fractions d/b, f/b, g/b on the left are italic Latin letters.
- **Italic "Fall"/"Falle" (PDF 150)**: only the word is italic, not the number that
  follows; the number keeps its printed full stop ("Fall 1.").
- **References outside the book**: "diese Annalen, Bd. 35, 1889, S. 91–103", "Nr. 2", and
  the Typus labels all point to Stäckel's 1889 paper, which is not in this volume (XREF
  comments say so).

## Looks wrong in the original

Nothing found. "integrirt", "Function", "Werthe", "Thatsache", "Grössen" are period spellings,
checked on the image.

## Conventions to add

- Text superscript labels like "IIᵃ)" are written `<m>\mathrm{II}^{\mathrm{a}}</m>)`.
- Fraktur lower-case function letters are written `\mathfrak{..}`.

## Renumbered divisions

None.
