# Notes: staeckel-1897-2

Stäckel und Engel, *Gauss, die beiden Bolyai und die nichteuklidische Geometrie*, printed
pages 149–206 (PDF 153–210). Written to `source/entries/staeckel-1897-2.ptx`; 53 figure crops
in `assets/staeckel-1897-2-figure-1` to `-53` (.pdf/.svg); two macros added to `source/main.ptx`.
`./scan validate` is clean, and every reference has its target.

## What was done

- Pass 1: read the OCR of all 58 pages and wrote `manifest.md` (divisions, figures,
  notation).
- Pass 2: transcribed page by page. Prose comes from the OCR, checked against each page
  image. Every formula, bold letter label and figure label was read from zooms (300 dpi, and
  600 dpi wherever α/*a*, ϰ/*x* or a prime was in doubt). Every printed page has a
  `<!-- page N (PDF M) -->` comment.
- Pass 3: `./scan validate` is clean. I did not build HTML or PDF (the job reserves that for
  others).

## Structure

- The printed sections 1.–4. are `section`s with empty titles; PreTeXt numbers them 1–4, as printed.
- Unnumbered printed headings are titled `section`s, which PreTeXt numbers 5–10:
  5 *Mittheilungen aus dem Briefwechsel …* (the letters), 6 *Theoria Parallelarum*
  (Latin), 7 *Theorie der Parallelen* (German), 8 *Ad Theoriam parallelarum supplementum*,
  9 *Nachtrag zu der Theorie der Parallelen*, 10 *Briefwechsel zwischen Gauss und W. Bolyai* (the table).
- **Facing texts.** The Latin text is printed on the even pages and the German translation on the
  odd pages facing it. Each text is transcribed whole, one after the other: Latin
  168–190, then German 169–191, then the Latin supplement 190–204, then the German Nachtrag
  191–205. The page comments follow each text's own pages, so they are not in numerical
  order through the file. A reviewer comparing with the scan should read the Latin pages,
  then the German pages.
- Letters 1.–7. and the "Anhang" are `subsection`s (5.1–5.8). The Anhang's bold subheading
  (W. Bolyai an Sartorius, 13. Juli 1856) is a titled `paragraphs`.
- Bolyai's labelled items (Problema/Aufgabe, Theorema/Lehrsatz, Corollarium/Zusatz,
  Scholium/Anmerkung) are titled `paragraphs` with the printed label as title, e.g.
  "Th[eorema]. 3", "Lehrsatz I". I did not make them theorem blocks: the build's shared counter
  would renumber them (problems and theorems interleave, and each is printed twice).
  **Reviewer: this departs from the standing rule that a statement set as a theorem is marked
  up as one.** I chose it because Bolyai's numbering (Problema 1–4 alongside Theorema 1–8,
  Corollaria restarting under each) cannot be reproduced by a counter, and Roman-numeral titles
  only work for I, IV, … If the reviewer wants blocks, each needs its printed label written by hand.
- Gauss's steps in letter 6: IV., V. and VII. "Lehrsatz" are `theorem` blocks and VI.
  "Corollarium" is a `corollary`, each with the bare Roman numeral as `title`, so the build
  shows "Satz IV" and so on. Steps I.–III. are plain paragraphs, as printed (no heading).
- The Roman-numbered steps I–XIII (Theoria/Theorie) and XI–XX (supplementum/Nachtrag) are
  `p` elements with ids (`-la-step-N`, `-de-step-N`, `-sup-step-N`, `-nach-step-N`). Every
  internal reference to them ("(V.)", "(VI.)", "per 1)") is an `xref` with the printed text.
- Fig. 1, 5⁰ and the German copies of every figure are printed several times. Each printed
  occurrence is cropped and given its own `figure`, with the printed caption ("Fig. 5‴").
  The 7 uncaptioned figures in letters 3, 4 and 6 have empty captions.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Mittheilungen aus dem Briefwechsel … (unnumbered) | 5 | staeckel-1897-2-section-letters |
| letters 1.–7. | 5.1–5.7 | staeckel-1897-2-letter-1 … -letter-7 |
| Anhang (unnumbered) | 5.8 | staeckel-1897-2-letter-appendix |
| Theoria Parallelarum | 6 | staeckel-1897-2-section-theoria |
| Theorie der Parallelen | 7 | staeckel-1897-2-section-theorie |
| Ad Theoriam parallelarum supplementum | 8 | staeckel-1897-2-section-supplementum |
| Nachtrag zu der Theorie der Parallelen | 9 | staeckel-1897-2-section-nachtrag |
| Briefwechsel zwischen Gauss und W. Bolyai (table) | 10 | staeckel-1897-2-section-table |

## Conventions to add

- **Bolyai's labels**: lines and points are printed in bold italic (Latin and Greek). Written
  `\bly{...}` (new macro, `\boldsymbol`). A point is a letter with a slanted stroke above
  ("virgula"), written as a prime: `\bly{d'}`. Ordinary math letters stay plain: *x, y, z, b, q, Q, R, T*.
- **𝔏** (Fraktur L, the generated line): `\mathfrak{L}`.
- **The polygon "TT"**: the print shows a sans-serif Π-shaped glyph (OCR "TT"). Written `\Pi`.
  **Reviewer: confirm.** The German text names it with the same glyph.
- **τȣ** (Greek article with the ȣ ligature, in the Latin): kept as the characters τȣ (U+03C4
  U+0223); the editors' footnote glosses it "[τȣ = τοῦ.]". **Render risk**: U+0223 needs a font
  that has it. Plain το, των are kept as printed.
- **Gauss's parallel sign** ///: new macro `\gaussparallel` (three slashes, `\mathrel`).
- **Ditto marks** in the table (PDF 210): written ″.
- **Triangle**: printed Δ, written `\Delta`; the Latin plural endings ("Δⁱ", "Δᵃ",
  "ΔΔ^lorum") are written `\Delta^{i}`, `\Delta^{a}`, `\Delta\Delta^{\mathrm{lorum}}`.
- **Superscript ordinals** in prose ("9ᵗᵉˢ Stück", "1ᵗᵉⁿ Band", "IIᵗᵉⁿ Bandes"):
  `<m>9^{\text{tes}}</m>`, as other entries do.

## ϰ / x (conventions: flag every occurrence)

The point labelled κ in Fig. 14 (open ϰ form) is written `\varkappa` throughout: Latin Problema 3,
its Corollarium, Problema 4 and Theorema 7 (PDF 190, 192, 194); German Aufgabe 3, its Zusatz,
Aufgabe 4 and Lehrsatz 7 (PDF 191, 193, 195); and both Fig. 14 descriptions. At 600 dpi the bold
glyph has the curled ϰ ends; it is distinct from the plain italic *x* (an angle) printed in the same lines.

## v / ν

Th. 5 / Lehrsatz 5 and Fig. 11 (PDF 188, 189): the angle *v* is written Latin `v`. It is a plain
italic beside *x, y, z*, with no Greek company. Flagged per the conventions.

## Looks wrong in the original (kept as printed, each with a comment in the file)

- PDF 157: "schreibt Gauss am 9. Dec. 1799"; the letter itself is dated 16. Dec. 1799 (PDF 161, 210).
- PDF 161: "In dem folgenden Briefe vom 6. Januar 1832"; letter 5 is dated 16. Jan. 1832.
- PDF 159: "Zweke"; the quotation "Als ich ihm … folgendermassen [Brief fehlt]. …" opens but is never closed (written with `<lq/>` and no closing mark).
- PDF 164: "fkg = ψ × dke" (a geometric progression would need ψ² here). Kept as printed.
- PDF 176: "dcA > recto"; the German (PDF 177/179) has "deA". Confirmed *c* at 600 dpi.
- PDF 176/177: "dy^I": a small raised upright I after *y*, not the point stroke; also in Fig. 4.
- PDF 184: "cum DG = dγ": Latin *d* where δ is meant (δ in the same sentence and in Fig. 7).
- PDF 186: "Sie duas parallelas" (for "Si"). Confirmed at 600 dpi.
- PDF 192: "extremum n crure" (for "in").
- PDF 198: "duo puncto habebunt" (for "puncta").
- PDF 202: "Cum atera ef" (for "latera").
- PDF 206: "angulus qui apud d′ est = **o**": a bold italic o, which the German renders "gleich Null".
- PDF 181: German XII "Fällt jedoch **f** zwischen": no point stroke (the Latin has f′).
- PDF 188: Latin Fig. 12: the label at the foot of *de* on *bc* is broken in the print (the German Fig. 12 prints *e*).
- PDF 210: "13. April 1800": the 0 is broken in the print; read as 1800.
- PDF 210: the table spells "Clausenburg" (the text has Klausenburg); kept.

## Judgments for the reviewer

1. **Footnotes moved** (PreTeXt allows no footnote in a title or a caption):
   - footnote on the heading of letter 1 (PDF 161) → on the first words of the letter;
   - "Fig. 5‴*)" caption footnote (PDF 200, Latin) → on the reference "Fig. 5‴" that opens 3).
     The German caption (PDF 201) prints no footnote mark, and none was added there.
2. **Footnotes of several paragraphs joined** (a footnote holds no `p`): Kant footnote (PDF 170),
   the Latin Corollarium footnote (PDF 182–184), the "Anmerkung" footnote (PDF 172/173, items
   1.–4. run together), and the Axioma intervalli footnote (PDF 208, with its centred heading
   *Axioma intervalli.* run in as `em`). Each footnote that runs onto the next page has a page
   comment inside it.
3. **Quotation with a footnote inside** (PDF 154): written `<lq/>…<rq/>`, since a `fn` cannot sit inside `q`.
4. **Italic in quoted letters**: the editors say italic words are missing from Schering's
   printing (PDF 154) or are passages corrupt in the copy (PDF 172). These are set as `em`:
   "und welches Du erreicht zu haben versicherst" (PDF 154), "ut supra" (PDF 174), "eousque" (PDF 178),
   "similium" (PDF 184), "casum" (PDF 202), "instar" (PDF 204), "ter" (PDF 206).
5. **Spaced type**: names letterspaced in print (Gauss, Bolyai, Kant …) are plain text, as in other
   entries. Spaced ordinary words in Gauss's letters ("dass ich solche nicht loben darf",
   "nur Form", "zuerst sah", "der erste Mathematiker in Europa", "noch nicht", "Gruppe",
   "übrigen", "nicht", "Nichts", "beweisen", "subjectiv", "Begriffe") are `em`. "NICHTS" (PDF 161) is printed in capitals and kept so.
6. **Book titles** in the prose (Theorie der Parallellinien, Tentamen, Appendix, Disquisitiones
   circa superficies curvas, Göttingische Theorie der Parallelen, Generalis Conspectus
   Geometriae, etc.) are `pubtitle`, whether printed italic or roman (standing rule).
7. The Latin text's run-in heads keep the editors' brackets in their titles ("Th[eorema]. 3").
8. Letter 6: Gauss's Lehrsatz IV/V/VII and Corollarium VI headings are printed spaced and
   run in. The build shows the block name in German.
9. The figure descriptions were written from the crops. I did not draw the figures again.
10. In Fig. 5‴ of the German text (PDF 201) the point where the circle meets *of* is labelled *u*,
    though the text says μ′. The editors' footnote (Latin page, PDF 200) says μ is missing from the
    original figure. Noted in the description.

## Unreadable

Nothing.

## Advice for the authors

None.
