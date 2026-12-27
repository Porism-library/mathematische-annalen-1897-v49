# Notes: horn-1897

J. Horn, "Verwendung asymptotischer Darstellungen … Differentialgleichung. I",
pp. 453–472, PDF 457–476. From the heading on PDF 457 to "Cronberg, 4. Januar 1897." on
PDF 476; part II (horn-1897-2) begins on PDF 477.

## What was done

- Pass 1: read every page, OCR text beside page image; manifest in `manifest.md`.
- Pass 2: `source/entries/horn-1897.ptx`, prose from the OCR checked against the page image,
  all mathematics read from zooms (300–800 dpi where subscripts were in doubt). Page comments
  at every printed page start.
- Eleven figures cropped (`assets/horn-1897-figure-1` … `-11`, PDF + SVG), with descriptions;
  not redrawn.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays counted page by page against the scan: body displays agree on every page.

Counts: 3 sections + introduction; 35 labelled displays ((A), (1)–(34)); 4 theorem blocks;
11 figures; 28 footnotes.

## Kept as printed (checked on zooms; reviewer may wish to confirm)

- PDF 459, the display after "so gewählt wird, dass": exponents printed
  `(z − i)^{λ+1}_1 (z + i)^{λ+1}_2`, the subscripts 1, 2 set under the λ at the foot of the
  brackets (a typesetting slip for λ₁+1, λ₂+1). Kept in that placement, with a comment.
- PDF 466: "da auch der Factor e^{ix} x^{λ₁}" — exponent printed λ₁ (no minus sign, no −1),
  where the formula just before has x^{−λ₁−1}. Kept, comment.
- PDF 467: "arg z = ω, arg (z + 2i) = ω" at the start of the path of (10), which has (z − 2i).
  Zoomed at 600 dpi: the page prints +. Kept, comment.
- PDF 467: "x^ν d^νβ_n/dx^n" — denominator printed dx^n, not dx^ν. Kept, comment.
- PDF 474, (28): the last fraction of each line printed α_n/x_n and β_n/x_n (subscript n),
  where every other line has x^n. Confirmed on a 600-dpi zoom. Kept, comment.

## Judgments for the reviewer

- **Footnotes with displays** (PDF 457 footnote *), three displays; PDF 473 footnote *), a
  determinant): PreTeXt's `fn` allows no `md` (validation refused it), so these are
  `<m>\displaystyle …</m>` inline, with a comment.
- **Footnote marks inside displays** ((A) on PDF 457; displays on 461, 462, 464, 467; (23) on
  473): the `fn` follows the display, with a comment each time.
- **Footnote marks printed twice with one note**: PDF 469 ***) after e^{2πiλ₁}η₁ and after
  e^{−2πiλ₂}η₂ (note attached at the first); PDF 473 **) after "Nach (21) ist" and after
  "xz = u" (note attached at the first). The other mark is a comment.
- **Unheaded italic statements** marked up as `theorem` (PreTeXt adds a heading):
  PDF 468 ("Wir fassen das Bisherige in den Satz zusammen:"), PDF 471 (the statement on η̄₁,
  η̄₂, introduced by no words — set italic like the others), PDF 471 ("In § 1 und § 2 ist noch
  der folgende Satz enthalten:"), PDF 475–476 ("… in den folgenden Satz zusammen:").
- **Lines of narrow columns beside figures**: formulas set centred on their own lines there
  are displays: PDF 468 "−2π + δ und π − δ." (with `\text{und}`), PDF 471 the two ranges in the
  η̄ statement, PDF 472 "arg (z−i) = π, arg (z+i) = π," and "arg (z−i) = 3π/2, arg (z+i) = π/2."
  and "y₂ = η₂ + e^{2πiλ₂}η₁." Lines that fill the column width and run on in the sentence are
  inline: PDF 467 "arg z = ω, arg (z + 2i) = ω" and "arg z = ω, arg (z − 2i)" (the second is
  indented a little; judged a text line), PDF 472 "arg (z−i) = π, arg (z+i) = π" before
  "beginnende".
- **Display (S₁ in the theorem, PDF 468; e^{2πiλ₁}S₁ and S₂, PDF 471)** broken over two lines
  in the narrow column: kept as two `mrow`s.
- **Fig. 1 vs text**: the figure labels the junction point P (capital), the text writes p.
  Both kept as printed.
- **Page references**: PDF 471 footnote **) "Vgl. die zweite Fussnote auf der vorletzten
  Seite" → `xref` to `horn-1897-fn-zeros` (footnote **) on PDF 469), printed words as link text.
- **References to part II**: "im zweiten Theil" (PDF 458, footnote PDF 469, PDF 476) linked to
  the entry `horn-1897-2` with the printed words.
- **λ subscripts** on PDF 470 (e^{−2πiλ₂}η₂ = η₂' − (1 − e^{2πiλ₂})η₁', and the next line),
  PDF 473 (24) and PDF 475 (31): tiny subscripts read at 800 dpi; each reading also agrees with
  (15)/(18) worked through. Reviewer may look again at the x^{−λ₂−1} of (31) (subscript a blob).
- **Integral subscripts G / 𝔊, C / ℭ, G'**: read at 600 dpi (PDF 462, 463, 464): first line
  of α_n' has Latin C, the rest Fraktur ℭ; on 463 the left integral G, the right 𝔊; α_n''' on
  464 has G', then G.

## Faint marks (sensible reading kept)

- PDF 475: a speck before "dar-" at a line end ("asymptotisch ‚dar-"); not transcribed, comment.
- "Cronberg" on PDF 476 is letterspaced; plain text, comment.

## v / ν (conventions flag)

ν is the Greek running index in x^ν d^ν/dx^ν (PDF 465, 467, 468), read from the glyph (same
heavy curved form as other Greek letters here) and from use (ν = 0, 1, 2, …). No Latin v occurs
in the mathematics of this entry.

## Conventions to add

- **∽ (asymptotic sign)**: Horn's "η₁ ∽ S₁" (PDF 465 ff.) is a tilde-shaped sign; written
  `\sim`.
- **≦ / ≧ printed with two bars** (PDF 461, 462, 464): written `\leq`, `\geq` per the existing
  convention (the convention's note says single bar; this entry's print has double bars).
- **Upright sans-serif coefficient letters** (𝖠_μ, 𝖡_μ, Horn PDF 461, 467), distinct from
  italic A_μ, B_μ: `\mathsf{A}`, `\mathsf{B}`. Upright sans Γ: plain `\Gamma`.
- **Ditto marks** in a formula table („ under "für"): `\text{,,}` (PDF 475).
- **Displays inside footnotes**: inline `<m>\displaystyle …</m>` with a comment (schema refuses
  `md` in `fn`).

## Renumbered divisions

None (§ 1–§ 3 are sections 1–3).

## Unreadable

Nothing.
