# Notes: krazer-1897

A. Krazer, *Ueber die Convergenz der Thetareihe*, printed pp. 400–416, PDF 404–420.

## What was done

- Pass 1: read every page image (PDF 404–420) beside `./scan pagetext 404 420`; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/krazer-1897.ptx`. Prose from the OCR, checked line by line
  against the page images; every formula read from 300-dpi zooms (600 dpi where a
  subscript was in doubt). Page comments `<!-- page N (PDF M) -->` at each page start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: 72 in all, and each page agrees (see manifest).
  15 footnotes, all present.
- No macros added to `main.ptx`. No figures.

## Structure

- Introduction (unheaded, before § 1) is an `introduction`; §§ 1–5 are `section`s, which
  PreTeXt numbers 1–5, matching the print. References "§ 1", "§ 5" in the introduction are
  `xref`s with the printed text.
- The two unnumbered spaced headings of § 5, "Beweise der ersten Classe." (PDF 414) and
  "Beweise der zweiten Classe." (PDF 417), are `subsection`s. PreTeXt will number them 5.1
  and 5.2, though the original has no numbers. The text of § 5 before the first of them is the
  section's `introduction`.
- Labelled displays (M), (k), (M'), (h), (z) are hand-tagged (`\tag{M}` etc.), with ids
  `krazer-1897-equation-modulreihe`, `-k`, `-modulreihe-strich`, `-h`, `-z`. The references
  "Ungleichung (k)", "Gleichung (h)", "Ungleichung (z)" (also in the footnote on PDF 419)
  are `xref text="custom"`. "Modulreihe M" / "Reihe M'" in the prose are left as math
  letters, not links: the text names the series, not the label.
- Byline in a comment above `<author>A. Krazer</author>`, as the conventions file says.
- Closing "Traunstein, im September 1896." (PDF 420) is the last paragraph of the last
  subsection. The place name is spaced in print, so it is set in `em`.

## Judgments for the reviewer

1. **Italic result statements** (PDF 406, 407 (§ 2 end), 411, 412, 413). The author runs these
   into a sentence ("Das Resultat … lautet also: *Die … Thetareihe:* [display] *convergirt …*").
   They have no heading and are not set off from the text, so they are kept as `em` in the paragraph,
   split around their displays, not as `theorem` blocks. A reviewer may prefer `theorem`.
2. **Hülfssatz** (PDF 414, "zeigt der Hülfssatz**): Man kann zu q, …") and Hurwitz's lemma
   (PDF 417) also run on in the paragraph. They are kept as prose, not as `lemma`.
3. **Relation signs ≤.** Two glyphs that both mean "less than or equal to" are written `\leq`:
   - "≦" (double bar *below* the <): PDF 408 (one inline), 409 (two inline).
   - "<" with a double bar *above* it (⋜): PDF 410 (four displays), 415 (two displays),
     416 (one display (k), one inline), 417 (one display), 420 (two in one display).
   The meaning is plain from the text ("niemals … überschreiten"). The conventions file only
   names the single-bar sign; see "Conventions to add". Every other sign (<, >, =) was read
   on a zoom.
4. **ν vs v** (conventions: "flag each occurrence"). The index letter in §§ 3–5 is read as
   Greek ν throughout: r^{(ν)}_{ρσ}, ν^{ten}, m_ν, k_ν, ρ_{νν}, y_ν, x_ν, (ν = 1, 2, …, p),
   (−1)^ν. It appears on PDF 407, 408, 410, 411, 412, 413, 415, 416, 417, 420. It is always
   in Greek company (ρ, σ, μ) and has the heavier curved right stroke. The Latin v (thinner)
   is only in w = u + vi (PDF 405) and w_μ = u_μ + v_μ i (PDF 407). It is a shape reading,
   but the context agrees with it.
5. **a vs α**: the modulus a, a_{μμ'} (PDF 404–413) is the Latin italic a with a hook (the
   conventions file's distinction), as Krazer and Prym write it.
6. **ρ**: printed in the ϱ form. Written `\rho` (the plain reading), as are ρ_{pp}, ρ_{νν} on PDF 410.
7. **P_n subscript** (PDF 419, "von denen allgemein P_n die 2^p Eckpunkte"): the subscript is
   worn and could be taken for r or ν. It is read as n, as in P_n in the lines before and after. A comment is in the file.
8. **Quotation marks.**
   - PDF 405: the two quoted theorems („Eine Reihe … ist“) each contain a display, which
     `q` cannot hold (validation refused it), so they are written with `<lq/>` … `<rq/>`.
   - PDF 417: Hurwitz's lemma has only a closing mark ("vergirt.“"). No opening mark is
     printed before "Es sei b". It is marked up as one `<q>` from "Es sei" to
     "convergirt.", which adds the opening mark the printer left out. There is a comment in the file.
   - "Gitterpunkte" (PDF 418) is a `q`.
9. **Spaced type** (Sperrsatz) for personal names (Prym, Krazer, Weierstrass, Jacobi, Clebsch,
   Gordan, Rosenhain, Krause, Stahl, Christoffel, Thomae in the footnote on PDF 416 and on PDF 419, Dalwigk,
   Riemann, Hurwitz) and "Traunstein" is set as `em`. Names printed in ordinary type stay plain,
   as on the page: "Herrn Thomae" (PDF 416 text), "Riemann'schen" (PDF 419), "Riemann benutzt" (PDF 419
   footnote), "v. Dalwigk" (PDF 420 footnote), "von Krazer" (PDF 404 footnote).
10. **Footnote titles**: book and journal titles are `pubtitle`, article titles `articletitle`.
    "Vorlesungen über die Theorie der hyperelliptischen Functionen. W. S. 81, 82" (PDF 414,
    415) is Weierstrass's lecture course (winter semester 1881/82), not a publication, and is plain text.
11. **Inline sums** printed with their index under Σ in running text (PDF 415, 416, 420) are
    written `\sum\limits_{\nu}` etc., as printed. The two-line definition of δ_{μμ'}
    (PDF 416) is an inline `array`.
12. **Dots**: `\cdots` where the page centres them and `\ldots` where it sets them on the line
    (R(m_1|…|m_p) is printed both ways). This is only typography.
13. The two series on PDF 415 (one under the other, with a comma after the first) are one
    display of two lines.
14. "2^pEckpunkte" (PDF 419) is printed with no space; a space is set.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- "Zuzammenstellung" (PDF 404, introduction) for "Zusammenstellung".
- "gemäss wählt, Dies zieht" (PDF 409): a comma, then a capital D.
- "vor Null verschieden" (PDF 412, last line) for "von Null verschieden".
- "premièe classe" (PDF 414, Rosenhain footnote) for "première".
- "Noch einfacher kann mau" (PDF 416) for "man". The n is turned.
- Hurwitz quotation without its opening mark (PDF 417): see judgment 8.
- The mathematics: √[m]{a_{±m}} = e^{rm ± 2u} (PDF 405) is printed so. The exponent one
  might expect is rm ± 2u/m. Kept as printed. (I read it on a 300-dpi zoom.)

## Faint marks (sensible reading kept, comment in the file)

- PDF 411: a speck after "der w" ("für alle Werthe der w und"). Not a stop.
- PDF 414 footnote: a speck after "quadrupliciter".
- PDF 415: a speck between "+" and "2r_{12}" in the inequality.
- PDF 416: a speck over x_p in (k).
- PDF 416 footnote: "welche". The c is worn and looks like an e. Read as "welche".

## Spellings kept as printed

"ergibt" (PDF 405, 409, 410) and "ergiebt" (PDF 415–420), as the pages print them.
"Hülfssatz", "hiebei", "hiefür", "Werth", "Theil", "Coefficienten", "convergiren" are the
spellings of the time. Line-end hyphens are removed ("Determinanten-/theorie",
"Ge-/sammelte"). Hyphens printed mid-line are kept: "Variablen-Systemen", "Theta-Reihe",
"Leop.-Carol.".

## References to other entries

None. Every reference points inside this entry or outside the book (footnotes).

## Renumbered divisions

- The unnumbered "Beweise der ersten Classe": PreTeXt 5.1, `krazer-1897-subsection-erste-classe`.
- The unnumbered "Beweise der zweiten Classe": PreTeXt 5.2, `krazer-1897-subsection-zweite-classe`.
  (Nothing in the book refers to either.) §§ 1–5 keep their numbers.

## Conventions to add

- **≦ and ⋜** (a "<" with a double bar below, or with a double bar above): write `\leq`, the
  same as the single-bar sign (PDF 408, 410).
- **Spaced type (Sperrsatz)** for names in text and footnotes: `em`.
- **A quotation that encloses a display**: `<lq/>` … `<rq/>`, since `q` cannot hold `md`.
- **ϱ-shaped rho**: `\rho`.
- **Superscript ordinals in text** ("ν^ten", "n^te"): `<m>\nu^{\text{ten}}</m>`.
