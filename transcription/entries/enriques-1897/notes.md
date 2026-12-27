# Notes: enriques-1897

Entry: F. Enriques, "Sulle irrazionalità da cui può farsi dipendere la risoluzione d'un'
equazione algebrica f(xyz) = 0 con funzioni razionali di due parametri", pp. 1-23 (PDF 5-27).
First entry of the volume; it ends at the foot of p. 23 (PDF 27), before Bouwman (PDF 28).

## What was done

- Pass 1: read every page image (PDF 5-27) with the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/enriques-1897.ptx`. Prose from the OCR checked line
  by line against 300-dpi zooms (every italic passage, every footnote); mathematics from the
  zooms, 600 dpi where a subscript was doubtful. Page comments `<!-- page N (PDF M) -->`.
- Pass 3: `./scan validate` clean, every reference has its target. Displays counted per page
  against the scan (34 in both); 24 footnotes in both.
- No macros added; no figures; `main.ptx` untouched.

## Structural judgments (for the reviewer)

1. **Numbered paragraphs 1.-19.** are `paragraphs` titled with the bare number (PreTeXt adds
   the period and sets it bold, as printed). They run across the four sections. The four
   printed (unnumbered) section headings are `section`s; PreTeXt numbers them 1-4.
2. **Italic statements without heading** are `theorem` blocks (or `corollary` where the text
   introduces them as a corollary or "Vale a dire:"): 13 theorems, 4 corollaries. A
   `paragraphs` cannot hold a block, so the numbered paragraph ends before each statement and
   the text that follows it until the next number is plain `p` in the section (e.g. after the
   theorem on p. 10, PDF 14; p. 19, PDF 23; p. 20, PDF 24; p. 21, PDF 25; p. 23, PDF 27).
3. Roman words inside italic statements ("(d'ordine n ≥ 2)", "(al più)", "(qualsiasi)",
   "(congiunti da una retta (2n − 6) pla)" ...) are left plain: PreTeXt sets the whole
   statement italic. Recorded in a comment before each block.
4. **p. 19 (PDF 23), § 15 c)**: the italic statement begins inside the numbered paragraph
   ("15. c) *Una varietà V ...*"), so it is kept as `em` in the paragraph, not a theorem.
   A reviewer may prefer a theorem block.
5. **p. 3 (PDF 7), statement "Se un' equazione f(xyz) = 0 è risolubile ..."**: printed in
   roman with italic phrases as part of the introduction; kept as prose, not a theorem.
   Also the roman statements on p. 5 (PDF 9) "La superficie F può essere trasformata ..." and
   p. 9 (PDF 13) "Nel procedimento di aggiunzione ...".
6. **Osservazione** (p. 14, PDF 18): `remark`; taken to end at "Deduciamo:", before the italic
   statement that follows. **Digressione** (p. 20, PDF 24): a titled `paragraphs` holding its
   first sentence (it is followed by a theorem, which a remark could not hold either way).
7. **Chapter language**: `xml:lang="it-IT"` on the chapter, so PreTeXt's own words read
   Teorema, Corollario, Osservazione (the book is `de-DE`). Validates.
8. **Title footnote** (`*)` on "parametri.", PDF 5) hangs on the first words "Nella teoria"
   of n. 1, since a title can hold no footnote.
9. **Quotation enclosing a display** (p. 3, PDF 7, „da quali irrazionalità ... (supposta
   possibile)"): `q` cannot hold `md`, so `lq`/`rq` are used.
10. List items 1) 2) 3) ... and a) b) c) inside statements are `ol` with `marker`; the two
    unlabelled indented lines of the theorem in § 11 (PDF 21) are `ul marker=""`. In running
    text, 1), 2), I), II), a) ... paragraphs stay paragraphs beginning with the label.
11. Shorttitle added (validation asked for one because the title contains math): the
    printed running head.

## Renumbered divisions

None. (The sections are unnumbered in print; the numbered paragraphs keep their printed
numbers as titles.)

## Cross-references

- Internal: "(1)" → `enriques-1897-eq-1` (p. 2) and, from p. 4 on, the second printed (1)
  → `enriques-1897-eq-1-quattro` (hand-tagged `\tag{1}`); "cfr. nº 13" (PDF 24) and "cfr. nº 8"
  (PDF 25) → `xref text="custom"` to the paragraphs; "nell' introduzione" (PDF 26, 27) →
  `xref text="custom"` to the Introduzione section.
- "dunque (vi a))" (p. 13, PDF 17): left as printed, no link; it is not clear which a) is meant.
- No references to other entries of this volume.

## Conventions to add

- Italian ordinals printed as a superscript o/a ("2º", "1ª", "nº"): written with U+00BA / U+00AA.
- Abbreviations with a superscript letter ("sigr", "sigi", "vi", "se II"): no PreTeXt superscript
  in text, written on the line ("sigr" = sig.ʳ), with a comment where unusual.
- German-style quotes „...“ in the Italian text → `q`.
- Letter-spaced personal names (Kronecker, Noether, Castelnuovo, ...) are typography: plain text.
  Letter-spaced "u n" (PDF 26, inside a theorem) is emphasis → `em`.
- Article and book titles in footnotes: article titles in `q` as printed; journal names
  `pubtitle`; a book title inside printed quotes (Clebsch–Gordan, PDF 19, 21) is
  `<q><pubtitle>…</pubtitle></q>`.

## Letters to check (v / ν and similar)

- p. 9 (PDF 13): superscript on |C^ν| and F^ν ("L' ultimo sistema aggiunto |C^ν|", "l'ultima
  superficie F^ν"). The glyph has the curved right stroke of the Greek ν; written `\nu`.
  The conventions leave v/ν unsettled: **flag for the reviewer**.
- p. 7 (PDF 11): h_σ — σ shape clear at 600 dpi (round bowl, stroke to the right).
- p. 6, 21 (PDF 10, 21): S_ϱ, ϱ > 1, ϱ + 1: Greek rho (varrho form), clear.
- p. 8 (PDF 12): π for the genus (π > 1, ∞^{π−1}, S_{π−2}, S_{π−1}), clear.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- p. 2 (PDF 6): "uua medesima" (una); "permetteramo"; "alle medesima sottoclasse";
  "f(x_1 x_2 . , . x_n)" — the dots printed as ". , ." (written \ldots, with a comment).
- p. 2 (PDF 6): the linear equation is printed "u_n = 0" and a few lines later "x_n = 0".
- p. 4 (PDF 8): "alla studio"; "piutosto". The article has two displays labelled (1)
  (p. 2 and p. 4).
- p. 5 (PDF 9): "cone avverrebbe" (come); "della spazio".
- p. 6 (PDF 10): "sistema della immagini"; "su di esse".
- p. 7 (PDF 11): "le dimensione"; the first sum has a subscript Σ_i, the others not.
- p. 8 (PDF 12): "consideriano"; "la stesso"; Castelnuovo's title printed "genere *o*" (an
  italic letter o, where the title of the paper is "genere zero"); transcribed as the glyph.
- p. 9 (PDF 13): "superficie e sezioni razionali" (a sezioni); "cure di genere due" (curve —
  a reader's pencil mark in the scan inserts the v; the pencil is not transcribed);
  "c) oppure" and "genere" are damaged letters, read normally.
- p. 12 (PDF 16): footnote "dotota" (dotate).
- p. 13 (PDF 17): "proiettata nella F_7 di S_8" (F_7 lies in S_7; S_8 confirmed at 600 dpi);
  "famiglio" (in the italic statement); "equazione dal 4º grado"; "le sezione hessiana";
  "le F_9 vien proiettata".
- p. 14 (PDF 18): "sopra di esse"; "Prendiano"; "(ad esse e)"; "involuzione dal piano";
  "radicali qaadratici" (in the italic statement).
- p. 16 (PDF 20): "ad abbia" (ed); "diramazione dal piano doppio".
- p. 19 (PDF 23): "sopra le S_3".
- p. 21 (PDF 25): "d'nna stella".
- p. 23 (PDF 27): "f(x, x_2, x_3, ax_1 + bx_2 + cx_3) = 0" — first argument printed without a
  subscript (confirmed at 600 dpi); "x_4^2 = f_4(x_1x_2x_3)" with f subscripted 4 while the text
  says "dove f è un polinomio"; "quì".

## Faint marks (kept at their sensible reading, with a comment)

- p. 7 (PDF 11): a mark like a diaeresis over "enunciata".
- p. 13 (PDF 17): a speck after "di" ("di' un punto").
- p. 16 (PDF 20): a dot before "Lievi" at the start of the page (noise; no comment in the file).

## Unreadable

Nothing.
