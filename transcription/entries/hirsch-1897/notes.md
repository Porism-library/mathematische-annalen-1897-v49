# Notes: hirsch-1897

Arthur Hirsch, "Ueber eine charakteristische Eigenschaft der Differentialgleichungen der
Variationsrechnung", printed pages 49–72, PDF 53–76. The whole article is transcribed, from its title
(top of PDF 53) to "Zürich, Mai 1896." (PDF 76). No page is shared with hoyer-1897 or baur-1897.

## What was done

- Pass 1: read the OCR of PDF 53–76 and every page image; wrote `manifest.md`.
- Pass 2: prose from the OCR, checked against zooms of every paragraph; all mathematics read from
  zooms (300 dpi, and up to 600 dpi for dense subscripts and exponents). Page comments
  `<!-- page N (PDF M) -->` mark where each printed page begins.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on every page against the scan; all match. On PDF 75, V(S′·y₁·y₂₃) and
  V(T′·y₁·y₃₃) are one `md` of three rows.

## Structure

- §§ 1–10 are `section`s with an empty `title`. PreTeXt's numbers 1–10 equal the printed § numbers, so
  nothing is renumbered. References "§ 3", "§ 5", "§ 9" are `xref`s with custom text.
- Sätze I–IV are `theorem`s with titles I, II, III, IV. For Satz I, the sentence after the display
  ("Die Differentialgleichung F = 0 ist mithin …") is italic and part of the statement (PDF 56).
- The three unheaded italic results introduced by "Resultat" (PDF 66, 72, 76) are `proposition`s,
  following the standing rule for unheaded theorem-like statements. PreTeXt will print a heading
  ("Proposition") the original does not have. **Reviewer: check this choice.**
- Shorter italic passages that run on inside a sentence or close a section are `<em>`, not blocks:
  PDF 57 ("dem in (7) gegebenen Ausdruck …"), PDF 60 ("Die Relationen (9′) stellen also …"),
  PDF 69 (the conditions "wenn ∂Φ/∂y′ ein exacter Differentialquotient ist …", "Ist dieselbe
  erfüllt …", "Wenn letztere befriedigt wird …"), and PDF 70 ("Satz und Beweis lassen sich …").
  Equation numbers and math inside them are left outside the `em`, since they are upright in print or
  are math.
- Equations: (1)–(61) are `number="yes"` on their first occurrence. Labels printed a second time,
  or outside the run, are written with `\tag`: (6) on PDF 57; (3), (4), (9) on PDF 58; (9′), (9″) on PDF 58;
  (17′) on PDF 62; (23) on PDF 64; (32′) on PDF 65; (a), (b) on PDF 68; (43′), (44′) on PDF 70; (56′) on PDF 73.
  Ids for these: `-eq-6b`, `-eq-3b`, `-eq-4b`, `-eq-9b`, `-eq-9p`, `-eq-9pp`, `-eq-17p`, `-eq-23b`,
  `-eq-32p`, `-eq-a`, `-eq-b`, `-eq-43p`, `-eq-44p`, `-eq-56p`.
- The sub-labels (α)–(δ) inside the braced systems (48), (53), (55), (59), (61) are part of the array.
  A reference to one, such as "aus (β)", is an `xref` with custom text to the whole system.
  Which system each one means: PDF 72 "(β)" → (53), "(α)" → (55); PDF 75 "(α) und (β)" → (61);
  PDF 76 "(β) und (γ)" → (61); PDF 75 "(59γ)" → (59).
- Footnote on PDF 56: the mark "*)" stands after "q. e. d." on the line of a display. PreTeXt allows no
  footnote inside math, so the `fn` comes right after the display.
- Byline: `<author>Arthur Hirsch</author>`, and a comment holds the full printed byline "Von Arthur Hirsch in Zürich."

## What looks wrong in the original (kept as printed)

- PDF 56, Satz I: the display ends with `∂f/∂y^k`. The brackets of `y^{(k)}`, used everywhere else, are missing.
- PDF 58: the Kronecker symbol line reads "δ_{μμ} 1, =" (for "δ_{μμ} = 1,").
- PDF 70, § 9: the first term of δF is printed "F_z" with no factor u, in both lines of the display.
  The subscript glyph is tiny and could also be s, though the sense requires z.
  **Reviewer: confirm.**
- PDF 74: V{S·y₂₃} has no sign before ∂²S/∂y₁², where the neighbouring formulas have "−".
  It is kept unsigned, and a `\phantom{-}` keeps the space.
- PDF 66: the exponent is printed as a single fraction, "ν·ν+1" over 2, without brackets. Kept as
  `\frac{\nu \cdot \nu + 1}{2}`.

## Readings a reviewer should check

- **ν against v** (the conventions leave this open). The index of §§ 2–5 and § 10 (ν-ten, (2ν−2λ),
  ν < n, δ_{μν}, y_{μνi}, the indices ν₁ … νₙ on PDF 57) is read as Greek ν. It appears among
  λ and μ, and its glyph has a curved right stroke. The second variation function of §§ 1 and 8
  (v·P(u), δ_v, u + v) is read as Latin v. Places: PDF 55, 57–66, 69–70, 73.
- PDF 75: the denominators in V(T′·y₁·y₃₃) and V(T″·y₃₃) are read as ∂y₂ and ∂y₂². At this scan
  resolution the subscript 2 is hard to tell from 3. The S′ line clearly has both y₂ and y₃.
- PDF 70: in "F_x = ∂F/∂x, F_{xy} = …" the subscript looks much like the tailed z, but the denominators
  are ∂x, so it is read as x.
- PDF 76: "x₁, x₂, x₃; y, y₁, y₂, y₃". The mark after x₃ looks like a semicolon and is kept as one.
  PDF 74 has a comma in the same list.

## Small marks read at their sensible value (no question for a reviewer)

- PDF 56: the mark after the F = V(f) display of Satz I is a raised dot, read as a full stop.
- PDF 60: the dot after the brace of (13) is kept as a full stop.
- PDF 61: "F_k : u^{(k)}" has a blurred multiplication dot that looks like a colon, read as `\cdot`.
- Low "full stop" multiplication dots (M.Φ, R.r, φ.s, F_k.u^{(k)}, u.δ_vF, and others, on PDF 68–76) are all
  written `\cdot`, the same as the centred dots elsewhere.

## Conventions to add

- The relation ∽ ("differs by an exact derivative", PDF 54 onward) is written `\sim`.
- Names printed in spaced type (J a c o b i, F r o b e n i u s, D a r b o u x, Z ü r i c h) are
  plain text. The letterspacing is typography.
- The multiplication dot, printed either centred or low like a full stop, is always `\cdot`.
- In footnotes, quoted titles of papers are `<q>`; a book or journal title is `<pubtitle>`. The quoted book
  title on PDF 68 (Darboux) is `<q><pubtitle>…</pubtitle></q>`, so that both the quotes and the title markup show.
- Old binomial coefficients written as subscripts, (2n)_λ, ν_λ, λ₂, are kept in that form.

## Renumbered divisions

None.

## References outside the entry

None to other entries in the book. The footnotes cite Jacobi (Werke V and IV; Vorlesungen über
Dynamik), Frobenius (Crelle 85), and Darboux (Théorie générale des surfaces III), all outside the
book, as plain text.
