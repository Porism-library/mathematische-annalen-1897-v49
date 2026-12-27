# Notes: pincherle-1897

*Mémoire sur le calcul fonctionnel distributif*, S. Pincherle, printed pages 325–382 (PDF 329–386).

## What was done

- Read every page of the entry from 300-dpi zooms of the scan (two or three per page), with
  600–900-dpi zooms wherever a subscript, sign or apparent misprint needed settling. The OCR
  text (`./scan pagetext`) was used only as a second reading; its French accents are unreliable
  and every word was taken from the image.
- Wrote `source/entries/pincherle-1897.ptx` from the heading on PDF 329 to the end of the Table
  des Matières on PDF 386 (the next entry, kneser-1897, begins on PDF 387). Page comments mark
  every printed page 325–382.
- `./scan validate`: clean; every reference has its target. No macros added to `main.ptx`.
- Pass 1 manifest in `manifest.md`.

## Structure and renumbered divisions

PreTeXt allows no title on a chapter's `introduction`, so the printed "Introduction" is a
section, and the four chapters follow it as sections. Printed parts "I., II., ..." inside each
chapter are subsections.

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Introduction (unnumbered) | 1 | `pincherle-1897-introduction` |
| Chapitre I | 2 | `pincherle-1897-chapitre-1` |
| Chap. I, parts I–IV | 2.1–2.4 | `pincherle-1897-chapitre-1-generalites`, `-racines`, `-invariantes`, `-cas-remarquable` |
| Chapitre II | 3 | `pincherle-1897-chapitre-2` |
| Chap. II, parts I–III | 3.1–3.3 | `pincherle-1897-chapitre-2-series`, `-derivation`, `-equation-symbolique` |
| Chapitre III | 4 | `pincherle-1897-chapitre-3` |
| Chap. III, parts I–IV | 4.1–4.4 | `pincherle-1897-chapitre-3-puissances-d`, `-especes`, `-puissances-negatives`, `-interpolation` |
| Chapitre IV | 5 | `pincherle-1897-chapitre-4` |
| Chap. IV, parts I–II | 5.1–5.2 | `pincherle-1897-chapitre-4-indices`, `-non-homogenes` |
| Table des Matières (unnumbered) | 6 | `pincherle-1897-table-des-matieres` |

Every reference in the entry to a chapter ("chap. I", "Chap. II", "chap. III") is an `xref`
with the printed words. The 114 numbered articles are `paragraphs` titled with the printed
number (ids `pincherle-1897-art-N`), so their numbers show as printed; "§ N" references are
`xref text="custom"`.

Equation numbers restart at (1) in each chapter, so all labels are hand-written `\tag{}`
(ids `pincherle-1897-chK-eq-N`), and references are `xref text="custom"` with the printed label.
Cross-chapter references (§ 77 cites "(19) du § 63", the Introduction's footnote cites "(18) du § 61",
footnote to (31) cites "Chap. II, formules (10) et (11)", § 114 cites "(17) du chap. III") point
to the right chapter's display.

## Conventions to add

- French-language entry: `xml:lang="fr-FR"` on the chapter.
- Ordinal superscripts in prose ("2<sup>ème</sup> éd.", "M<sup>lle</sup>", "V<sup>ve</sup>") are written
  on the line: "2ème", "Mlle", "Vve" (PreTeXt has no superscript in text). In mathematics,
  "n<sup>ème</sup>" is `n^{\text{ème}}`.
- "1º, 2º, 3º" (§ 42) are written with the ordinal indicator º.
- Reversed guillemets »...« are `<q>`.
- ϱ is written `\rho`, ϖ-shaped pi as `\pi`, upright capital Greek as `\Gamma`, `\Phi`.
- An article numbering that runs across divisions (1–114) as `paragraphs` titled with the number.

## Judgments for the reviewer (with PDF pages)

- **v / ν** (conventions: unsettled). PDF 360 (§ 66): "μ, ν sont deux fonctions arbitraires" —
  written `\nu`, by the author's rule (§ 3, PDF 337) that functions are Greek letters. PDF 373 (§ 92):
  the summation index and the factorial "v!" — written Latin `v`, by the same rule (numbers are
  Latin letters). The glyphs alone do not settle it.
- **§ 49 theorem** (PDF 353): set as a `theorem` (the reviewers' standing rule); the rest of § 49
  continues in an untitled `paragraphs` (`pincherle-1897-art-49-suite`). The statements inside
  § 66 ("Or, la condition nécessaire et suffisante ...", PDF 361) and § 28 (corollary, PDF 344)
  are run into the prose in the original and were left as prose.
- **Footnote marks inside displays** (PDF 345 (7), PDF 356 (9), PDF 385 (17)): the `fn` is
  placed directly after the display, with a comment.
- **Footnote to (17)** (PDF 385): its text is printed at the foot of PDF 385 under the Table des
  Matières; attached to the mark after (17).
- **Table des Matières** (PDF 385–386): kept as a `tabular` in its own section, titles linked to
  the divisions, printed page numbers kept.
- **Two- or three-line displays** with one hand label ((10) and (18) of chap. II, (27) of
  chap. III): the `\tag` and the `xml:id` are on the first `mrow`.
- **Wronskian (PDF 339)** and **the determinants of § 93 (PDF 374)** are transcribed with the
  rows and the gaps the page shows (the wronskian has three rows only; row 3 of the first
  determinant of § 93 prints "(h+n+1)  (h+2n)" with no dots between).

## Faint or broken marks (kept at their sensible reading)

- PDF 334: "analogues" — the n is broken.
- PDF 347: "ω, ω^{(1)}, ... ω^{(p−1|" — the closing parenthesis is printed as a bar.
- PDF 344: "c_q'" in the second display of § 27 — a small mark over the subscript, read as a prime.
- PDF 367: "|x| ≤ (r−1)/2" — the left bar is not printed.
- PDF 371: second line of the first display of § 90, the ψ of "D^{−2}ψ" is broken.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 330: "le développement de y **eu** une série" (turned n).
- PDF 338 (§ 10): "A^{−1} **et** une opération distributive" (for "est").
- PDF 338 (§ 8): "on dit que A **e** B sont permutables".
- PDF 339 (§ 11): "**V_r**(α_1, α_2, ... α_n)" where V_n is meant.
- PDF 343 (§ 27): "**quisque**" (for puisque); "**costantes**"; display "c_0μ + c_1'λ_1 + c_2'**λ_2'** + ⋯".
- PDF 344 (§ 27): "c_{q+**h**} α_1''" (subscript reads q + h).
- PDF 347 (§ 37): "T_{k_1}(ω_1^{(p−1)}, ω_2^{(**p−2**)}, ... ω_{k_1}^{(p−1)})"; "ω_{**k_2**+1}^{(1)}".
- PDF 349 (§ 38): "étant évidemment **(t − z)**," with no exponent (f(t) = h(t)(t − z)^m follows).
- PDF 349 (§ 39): "§§ **38** et 36" — the 38 is in heavier type.
- PDF 352 (§ 45): "φ_1, φ_2,, ... φ_n" (doubled comma).
- PDF 355 (§ 53, (6)): "D^{−1}(x^n) = x^{**n−1**}/(n + 1)".
- PDF 356 footnote: "l'équation linéaire non homogène **F^{−1}** = α".
- PDF 358 (§ 60 c), (8) printed again with "**α_2** D^{m−1}" for α_1.
- PDF 359 (§ 62): "R_n(φ, ψ) = ... − A'(**ψ**) Dψ − ⋯ − 1/(n − 1!) ..."; "est A^n(φψ)".
- PDF 364 (§ 75): (1) printed again as "Σ α_n **D_n** φ".
- PDF 368 (§ 84): "**ou** pourra toujours trouver" (turned n).
- PDF 372 (§ 90): "valable **sons** les conditions"; (§ 91): "maxima de **α_r**".
- PDF 377 (§ 100): "(28) numerator W(α_0, **α_2**, ... α_{i−1}, φ)"; "soit par le système **(36)**"
  (no display (36) exists; probably (26); left as plain text, not linked).
- PDF 378 (§ 103): "où la fonctions α_i sont les puissances **α_i** de la variable".
- PDF 379 (§ 106): "= **s_1** X_1 H".
- PDF 380 (§ 108): "fixons la détermination de **D^n** α_0".
- PDF 383 (13'): "F^{−1}(φ) = **−** 1/π_0 D^{−m} + ⋯" (the text says the m-th coefficient is 1/π_0).
- PDF 384 (§ 113): "1/(m **+** 1!) Φ^{(m−1)}"; g_m and g_n both used.
- PDF 385 (16): "(s = 0, 1, 2, ... **n** − 2)".
- Spellings as printed: "considerée" (329), "interessé", "celèbres" (332), "definit", "fonctionelle"
  (335 and elsewhere), "pénetrer", "géneraliser" (336), "appelerons", "nonseulement" (337),
  "nécéssaire(ment)" (339, 341, 361), "dégenerée" (341–342, 366), "a n dimensions" (340),
  "excluerons" (341), "Il en resulte" (343), "la concept" (360), "d'une siècle" (358),
  "completement" (359), "devéloppement" (365), "Cofunctional Rechnung" (335) beside
  "Cofunctionalrechnung" (363).

## Not done

No HTML or PDF build (the worker's and reviewer's job). No DOIs looked up (no network; the
references are to nineteenth-century journals).
