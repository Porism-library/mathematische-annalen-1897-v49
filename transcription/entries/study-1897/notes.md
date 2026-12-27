# Notes: study-1897, "Das Apollonische Problem" (E. Study), PDF 501–546

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), the book's conventions.md, and a finished
  neighbouring entry (horn-1897-2) for the house style.
- Pass 1: manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading on PDF 501 to the end of the "Inhalt"
  on PDF 546 (the next entry, weber-1897-2, begins on PDF 547). Prose comes from the OCR, checked
  against the page images; every display and formula comes from zooms (300–600 dpi). Page comments
  for every printed page 497–542.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to main.ptx. No figures.

## Structure and markup decisions (please check)

- **Byline footnote** (PDF 501): the footnote *) on "E. Study in Greifswald*)" is hung on the first
  word of § 1 ("Die"). The full byline is kept in a comment (per conventions).
- **Theorems without headings.** Study sets his results as italic paragraphs, usually introduced by
  "… Satz:". Following the standing rule, each italic *paragraph* (or run of italic paragraphs)
  stating a result is a `theorem` with no title (33 of them). PreTeXt will print "Satz N" headings
  the original lacks. Italic sentences *inside* an ordinary paragraph stay `em` (e.g. PDF 508, 511,
  515, 539 "Also: …", 543). Borderline cases, a reviewer may prefer the other markup:
  - PDF 515, "Alle diese Invarianten … dass (27) sein soll": italic but runs into the display and
    "sein soll (i = 0,1,2,3)"; kept as a paragraph with `em`.
  - PDF 541–542, the three italic paragraphs "Man bezeichne nun …", "Jetzt construire man …
    (58)", "Dann sind die Punkte …": construction instructions plus a result; made one theorem.
  - PDF 530, theorem-22 ends with the upright sentence "(Im Besonderen kann sich die Zahl auf
    sechs erhöhen). —", kept inside the statement since it is in the same paragraph.
  - PDF 518, "(31a, b.)" is printed upright inside the italic theorem-4.
- **Quoted problem statements** (PDF 505, 534–537, 544): `q` with `em` inside where italic. Where
  the quotation spans displays (PDF 505, 536), the marks are `lq`/`rq`, since a `q` cannot hold an
  `md`. The problem on PDF 537 (indented) is in a `blockquote`.
- **Postulates I, II, III** (PDF 532, 535): narrow `dl`s with titles I, II, III, cited by
  `xref text="title"`.
- **"Inhalt"** (PDF 546): a `conclusion` of the chapter holding a `tabular`; its heading is a
  paragraph (`alert`), since a `conclusion` takes no title. The page numbers link to the sections.
  The Inhalt's titles differ from some section headings (§ 3, § 4, § 5, § 13, § 16): each kept as
  printed in its place.
- **Footnote displays** (PDF 503, 511): set inline as `\displaystyle` `m`, as in other entries.
- **Footnote mark printed twice** (PDF 524): "**)" stands after "berührt" and again after
  "nennen", with one note "**)" ("Der im Texte angeführte Hart'sche Satz …"). The note is attached
  to "berührt" (Hart's theorem, which it discusses); the second mark is recorded in a comment.
- **Equation labels.** (1)–(6) and (7)–(20) are `number="yes"`. "(6)" is printed twice: on PDF 504
  (the identities, referred to later as "(6)") and on PDF 506 (R = |F11 F22 F33|); the second is
  `\tag{6}` with id `study-1897-eq-6-bis`. From (21a) on, all labels are `\tag`. References
  "Nr. 9", "Nr. 11", "Nr. 15", "Nr. 34", "Nr. 41", "Nr. 42", "Nr. 44" are xrefs to the equations.
  "(31)" on PDF 517 and "(48)" on PDF 529 point to (31a) and (48a). Multi-line displays put the
  number on the line PreTeXt chooses (the original centres the label on the group); recorded in
  comments.
- **(37)** spans PDF 519–520 with its label printed on both pages: kept as one display, one tag.

## Glyph readings to check

- **x / ϰ (conventions: not settled, flag each).** The index of F_{iκ}, R_{iκ}, a_{iκ} etc. is an
  open-kappa form clearly unlike the italic x of x_1 (PDF 503); written `\varkappa` throughout.
  Occurrences: PDF 506 (F_{iκ}, R_{iκ}), 512 (F_{κκ}, Δ_κ), 515 (𝔜_κ in (28), (29)), 516 (a_{iκ}),
  519 (F_{iκ}, R_{iκ}), 522 (F_{iκ}, P_{iκ}, F_{κκ}), 524 footnote ***) (F_{κκ}, F_{iκ}), 526
  ("2κπ"), 540 (Y_κ, Y_κ'), 541 (Φ_κ, Y_{iκ}, X_{iκ}, Z_{iκ}). PDF 524 footnote ***) prints a Latin
  "Φ_k" in its first line: kept as k.
- **v / ν (conventions: not settled, flag each).** The index ν always appears with λ, μ
  (R_{λλ}, R_{μμ}, R_{νν}; F_{μν}; ω_ν; ε_ν; Ψ_ν): written `\nu`. PDF 509, 511 (footnote), 513,
  514, 517, 519–520, 527, 539–541, 542.
- **The sign ≌** (tilde over a double bar) of the "Uebertragungsprincip" (PDF 519–520, 544–545) is
  written `\backcong`.
- **(37) exponents, PDF 519–520**: the small fractional exponents of (ε√(e−e)) are at the limit of
  the scan. Read as −2/3, 1/3, 2/3, 2/3, −1/3 in each group of five lines and 1/3, 1/3 in the last
  line; the last of each group (−1/3) is the least certain (could be −1/2). The roots in the
  denominators read ∜ (lines 1–2 of each group and the last line), √ otherwise; ⁶√ and ∛ of −R on
  PDF 520. The subscript λ of e_λ, τ_λ is sometimes shaped like a 2; read λ throughout.
- **(40), PDF 522**: the last entries of the first row and last row read F_44 (√−F_44, F_44); the
  second digit is faint in both and might be taken for a 1. Mathematics changes: please check.
- **PDF 504 (5)**: a speck between Φ_γ and Φ_δ looks like a comma; taken for a blemish.
- **PDF 535**: "dàs" (speck over the a) read "das". **PDF 543**: "dei" (broken r) read "der";
  footnote "man'" (speck) read "man".

## Looks wrong in the original (kept as printed)

- PDF 504: no full stop after "hinzutreten" at the foot of the page.
- PDF 506: the label (6) is used a second time.
- PDF 514: "√+F_11" under the first radical (elsewhere √−F_11).
- PDF 515, (25b): the middle radical is √−R_22 in all four lines, beside √R_11, √R_33.
- PDF 516, (32): a_11 = 2√−F_22 √−F_22 √R_22 √R_33 (F_22 twice).
- PDF 525: the label is printed "(43))".
- PDF 528: "X_3''" in the list of points (the display has X_3'); footnote "von den Falle".
- PDF 531, (52): the first line opens "{𝔄_0 − 𝔄_1 − 𝔄_2 − 𝔄_3) X_0" without a round bracket.
- PDF 536: "S J_1 = J_2 S'," (prime on the first right-hand S).
- PDF 537: "(F_ii > 0)" for real points, where PDF 509 has F_ii < 0.
- PDF 541: "Berührungkreise".
- PDF 542, (58): the last bracket is {Y_31 Y_23 / Z_31 Z_21}.
- PDF 543: footnote "au die Spitze" (turned n).
- PDF 519, (37): the middle factor of the second numerator is printed σ_1 where its neighbours have
  s_1.

## Renumbered divisions

None (§§ 1–19 are sections 1–19).

## Conventions to add

- The barred equals sign → `\neq` (as the skill says); ≌ → `\backcong`; "ctg" → `\operatorname{ctg}`.
- Fraktur coefficient/covariant letters → `\mathfrak{…}`; the article's heavy (bold) mathematics
  face → ordinary math letters.
- An article's own closing table of contents ("Inhalt") → `conclusion` with a `tabular`, page
  numbers as xrefs to the sections.
- Quotations spanning a display → `lq`/`rq`.
- Letter-spaced common words (Anfangs, einziges, einer, vier, erster, Bonn) as well as names →
  plain text (or `em` where also italic), with a comment.
