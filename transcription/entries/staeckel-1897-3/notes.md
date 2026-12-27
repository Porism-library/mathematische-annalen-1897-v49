# Notes: staeckel-1897-3, Stäckel, "Biegungen und conjugirte Systeme"

Printed pp. 255–310, PDF 259–314. Whole article transcribed, from the title on PDF 259 to "(Schluss folgt.)" on PDF 314 (the next entry, ahrens-1897, begins on PDF 315). `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: OCR text of all 56 pages read; structure (Parts I–III, § per Part, articles 1–45, equations (1)–(73)) recorded in `manifest.md`.
- Pass 2: every page viewed in two half-page zooms (≈270–300 dpi), with closer zooms (up to 600 dpi) on every doubtful subscript, exponent, sign and letter. Prose taken from the OCR and checked against the zooms; all mathematics typed from the images.
- One macro added to `source/main.ptx`: `\Chr{#1}{#2}` (Christoffel symbol {ik over l}).
- Pass 3: `./scan validate` clean. Not built (left to worker/reviewer).
- Counts: 387 `md`; equations (1)–(73) all present, in order, `number="yes"`; 45 numbered articles; 27 footnotes; 5 theorems; no figures.

## Structure decisions

- Introduction (PDF 259–260) → chapter `introduction`.
- Parts I, II, III → `section` with the printed heading as title. § 1, § 2 … (restarting in each Part) → `subsection` with `<title/>`. Numbered articles 1.–45. → `paragraphs` titled with the bare number (as in enriques-1897).
- Italic statements in quotation marks introduced as "der Satz" / "das Theorem" (PDF 268, 270 twice, 306–307, 310) → `theorem`. Where the quotation contains displays (PDF 270 second Satz, 306–307, 310) the quotation marks are `<lq/>`…`<rq/>`, since `q` may not contain `md`. Other italic sentences that state results without being introduced as a Satz (e.g. PDF 261, 262, 266, 297, 299, 305, 312) are `em` in the prose.
- The "Gesammtergebniss" on PDF 298–299 is printed in roman, without quotation marks: kept as ordinary paragraphs.
- Hand-labelled displays use `\tag{…}`; re-statements of an already labelled display (II.), (F.), (A.), (U.), (D.), (D'.), (E.), (M'.), (26), (29), (45), (46), (I^b) are tagged again with the printed label but carry no `xml:id`; references go to the first occurrence.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | Section 1 | staeckel-1897-3-part-1 |
| II. | Section 2 | staeckel-1897-3-part-2 |
| III. | Section 3 | staeckel-1897-3-part-3 |
| I, § 1–§ 4 | 1.1–1.4 | staeckel-1897-3-p1-s1 … p1-s4 |
| II, § 1–§ 6 | 2.1–2.6 | staeckel-1897-3-p2-s1 … p2-s6 |
| III, § 1–§ 3 | 3.1–3.3 | staeckel-1897-3-p3-s1 … p3-s3 |

References in the text to "Abschnitt II." / "Abschnitt III" are `xref`s with the printed numeral as custom text. "Nr. N" references are `xref`s to staeckel-1897-3-nN with custom text N.

## Cross-references outside the entry

- "in dem Abschnitte IV dieser Abhandlung" (PDF 268): Part IV belongs to the continuation ("Schluss folgt"), not in this book → printed text + `<!-- XREF: … not in this book -->`.
- "Ueber Abbildungen (diese Annalen, Bd. 44 …)" (PDF 259, 288): another volume, plain text.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 261, (3): last term `Q^2G\,dp^2` (should be dq²).
- PDF 269, (F.) first line: `K(EG) - F^2)` (bracket closed after G and after F²); third line ends `\Chr{11}{2}N` where the restatement on PDF 276 has `\Chr{12}{2}N`.
- PDF 270: the first Satz has an opening quotation mark but no closing one.
- PDF 274, (27) second line: `\partial u/dq` (roman d).
- PDF 277, footnote **): "E. Bianchi" (elsewhere L. Bianchi).
- PDF 278: footnote **) (Journal für Mathematik Bd. 19, 1839) has no mark in the text; hung on "im Jahre 1839" (see judgments).
- PDF 285, (S'_{a,b}.): second line has cos instead of sin.
- PDF 287, (B.): last entry `b_2^2 - a_2^3U^3U''` (a₂³).
- PDF 288, (C.) third line: `(\mu U'^2 + UU'')` without ν; also "so müsen alle sechs Coefficienten" (müsen).
- PDF 289: "vorausgesetzt dass μU'² + UU' nicht identisch verschwindet" (UU', no ν); same on PDF 294 ("μU'² + νUU'", single prime).
- PDF 292: `(\mathfrak{h}'\beta + \mathfrak{i}\beta^2)^2` (no prime on 𝔦).
- PDF 293: "gegen die Voraussetzung U'' = 0" (as printed).
- PDF 294: `\frac14\mathfrak{h}^4U^2U'^4` in the solution for μ = 0, where (55) has 𝔥².
- PDF 295: "Ist nämlich μU'² + μUU'' = 0" (μ twice).
- PDF 305, (𝔖_I.): the sine argument's denominator lacks the factor 2; the rotation surface has `\sqrt{u - \frac{1}{r}}` (600-dpi zoom: an italic r, not a broken 4; the mathematics would give 1/4).
- PDF 306, (68): `\cos^4` in the first term (as printed).
- PDF 308, (𝔖_II.): second line `\sin\frac{u - \varphi(u)}{a}` (u for v); φ(u) has denominator `u + b'^2` (no square on u).
- PDF 309, (M.): second line cos instead of sin.
- PDF 310: the theorem cites "die Gleichungen (68)" (perhaps (71) meant); PDF 311 "vermöge der Gleichungen (70)" (perhaps (72) meant). Linked to the printed numbers.
- PDF 312: the display of Σ is labelled (M'.) like the one on PDF 311; first line ends with a full stop.
- PDF 313: `(2\varkappa^2\operatorname{sn}^2(p_1+q_1) + c - 1))` (extra bracket) and `g''(\sigma) = cg(\sigma)` (σ for τ).

## Judgments for the reviewer

1. **ϰ vs x** (conventions: not settled, flag each). Read as Greek kappa `\varkappa` throughout PDF 290–313 (constant ϰ, 4ϰ², ϰ', 2iϰ, tn(…, ϰ)). On PDF 291 and 297 the glyph is clearly the open ϰ form; on PDF 290 (𝔟 = 4ϰ²) it looks more like a plain x but is the same symbol by context. Pages: 290, 291, 295, 297, 299, 305–313.
2. **ν vs v** (conventions: flag each). ν read as Greek in "Fall μ = ν" (PDF 284) and in λ, μ, ν throughout PDF 288–296 (always in Greek company, in the same formulas as Latin u, v, which have a different shape).
3. **Fraktur 𝔟 vs 𝔡** (PDF 289, 293, 295, 296, 297, 298): told apart by the top of the letter (closed loop = 𝔟, open curl to the left = 𝔡). Doubtful places: (49) on PDF 293 (𝔤 = −𝔡/𝔠², 𝔥 = −2(𝔞𝔡 + 𝔟𝔠)/𝔠³, 𝔦 = (𝔡² − 𝔠²𝔢)/𝔠⁴), (55'') and (60'') on PDF 296, (62)/(64) on PDF 298.
4. **Footnote with no mark** (PDF 278, **)): attached after "im Jahre 1839", the year its reference cites; no mark printed anywhere on the page.
5. **Catenary exponents** (PDF 308): tiny, blurred; read as z (the axis variable). Mathematically consistent.
6. **(S_a.)** (PDF 303): the radical bar runs on over "dp"; dp set outside the root (typography).
7. **(S'_{a,b}.)** label (PDF 285): marks over "a,b" look like a second prime or dots; read as S'_{a,b}.
8. **Upright Λ, M, N, K, P** for Σ's quantities: printed upright (sans-like); written `\Lambda`, `\mathrm{M}`, `\mathrm{N}`, `\mathrm{K}`, `\mathrm{P}`.
9. Faint marks kept at their sensible reading: "können" PDF 264 (broken letter), "oder" PDF 261 (broken r), colon-like end mark of (49) PDF 293 read as a full stop.
10. Displays inside footnotes (PDF 277 **), 291 *)) are set inline with `m`, since `fn` holds no `md`; footnotes of several paragraphs (PDF 266–267, 269, 277) are joined into one.
11. Article titles inside footnotes are left plain (not quoted in print); journal and book titles are `pubtitle`. "diese Annalen" left plain.
12. "8°" (octavo, PDF 259) written `<m>8^0</m>`.

## Conventions to add

- Christoffel symbols: `\Chr{ik}{l}` (macro added), subscript for the surface after it.
- Upright capitals used by Stäckel for the quantities of a second surface: `\mathrm{M}`, `\mathrm{N}`, `\mathrm{K}`, `\mathrm{P}`, and `\Lambda`.
- Jacobian elliptic functions sn, cn, dn, tn: `\operatorname{sn}` etc.
- Labels with sub/superscripts in `\tag`: `\tag{I$^{\text{a}}$.}`, `\tag{S$_{a,b}$}`, `\tag{$\Sigma_a$.}`.
- Quotation containing displays: `<lq/>`…`<rq/>` instead of `<q>`.

## Process note

A few early helper calls used `grep` through Bash to count tags and locate an unbalanced closing tag; everything else was done with `./scan`.
