# Notes: basset-1897

A. B. Basset, "A Theory of Magnetic Action upon Light", printed pp. 247–254, PDF 251–258.
In English, so the chapter has `xml:lang="en-US"`.

## What was done

- Pass 1: read every page image and the OCR, and wrote `manifest.md`.
- Pass 2: wrote `source/entries/basset-1897.ptx`. I took the prose from the OCR and checked it
  line by line against the page image, and read every display from zooms at 400–900 dpi.
  The entry starts at the title on PDF 251 and ends with the author's address on PDF 258
  (the rest of that page is blank).
- Pass 3: `./scan validate` is clean, and every reference has a target.
  I did not build HTML or PDF.

## Structure

- Byline "By A. B. Basset M. A.; F. R. S." is kept in a comment, and `<author>A. B. Basset</author>`.
- Seven numbered articles, each a `paragraphs` titled "1" … "7" (as enriques-1897 does),
  `basset-1897-art-N`.
- Equations (1)–(24) form one run, all with `number="yes"`, `basset-1897-eq-N`. (7)–(10) are one
  display with four numbered lines. (19), (20) and (21) each have two lines with one label, on the
  first line. There are three unnumbered displays, two on PDF 254 and one on PDF 257. Displays per
  page: 252: 5, 253: 2, 254: 5, 255: 2, 256: 5, 257: 5, which is 24 `md` in all and matches the scan.
- 11 footnotes. The footnote on PDF 254 repeats the one on PDF 252 ("Larmor writes d/dθ for d/dϖ"),
  and both are transcribed.
- The author's address at the end ("Fledborough Hall, Holyport, Berks, England.", letterspaced) is
  the last paragraph of article 7.
- "as in § 2" (footnote on PDF 256) is an `xref` to `basset-1897-art-2`.
- References to Basset's earlier papers ("equations (10) of my paper", "equation (6)" of
  *Physical Optics*) are outside the book and are left as plain text.

## Judgments for the reviewer

- **ϖ, not ω** (PDF 252 eq. (3)–(4), and throughout: (6), (12), (21), (22), the conditions on PDF 254, the footnotes):
  at 900 dpi the letter in d/dϖ has a flat bar across its top, so it is ϖ (`\varpi`). Please confirm.
- **Rε^{ια}** (PDF 255, footnote): the exponent is a dotless iota followed by α (zoomed at 900 dpi).
  The base is the curly ε, written `\varepsilon`.
- **(18) dz** (PDF 256): the third differential is a broken d (its ascender is missing and a dot is
  left). It is read as dz, with a comment in the file.
- **"interesting"** (PDF 253): the page prints "interestiug" with a broken n. Transcribed as
  "interesting", with a comment.
- The stray mark in "following' Maxwell" (PDF 252) is a speck and is not transcribed.
- "*Provisional Theory of Kerr's Experiments*" (PDF 255 footnote) is the title of a paper and is set
  in italics on the page. It is marked `articletitle`, which PreTeXt sets in quotation marks.
- The second bracket of (20) (PDF 256) prints p₃g − p₂h with no dots, unlike the first bracket.
  This was checked at 650 dpi and is kept.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 252, eq. (1): dη/**δ**z (δ in place of d).
- PDF 253: "consider **there** objections"; "the two theories **an** identical".
- PDF 254: "differentiate the first of (11) **will** respect to y".
- PDF 254, eq. (12): the last term is d/d**x**(Φ + …), where analogy with (6) might suggest d/dz.
- PDF 254: "f, g, h satisfy (5)", although (5) is written in ξ, η, ζ.
- PDF 255: "so **for** from being"; "at an **interfaces**" (hyphenated inter-/faces); "modified **to** as to";
  "According **of** Maxwell's theory".
- PDF 256, footnote: "indeterminante".
- PDF 251: "through out" (two words), "Prof Fitz Gerald" (no full stop); footnote "Phil Trans." and
  "Basset's." (with a full stop).
- PDF 255: p₁ = 32π²Cα₀ on PDF 254 but p₁ = Cα₀ on PDF 255. Both are as printed.

## Unreadable

None.

## Renumbered divisions

None. The articles keep their printed numbers as titles.

## Conventions to add

- English entries: `xml:lang="en-US"` on the chapter.
- The variable written d/dϖ in Basset is `\varpi`, if the reviewer confirms it.
- Four and three integral signs are written `\iiiint` and `\iiint`.
