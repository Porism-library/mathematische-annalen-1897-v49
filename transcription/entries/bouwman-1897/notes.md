# Notes: bouwman-1897

W. Bouwman, *Die Plücker'schen Zahlen der Abweichungscurve*, printed pp. 24–38, PDF 28–42.

## What was done

- Pass 1: read every page image (PDF 28–42) with the OCR text beside it; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms of the page images; every
  formula read from zooms (300–1000 dpi for the dense displays (1), (2), (5)–(11) and the
  parametrizations of §§ 18–21). The whole entry is in `source/entries/bouwman-1897.ptx`,
  from the heading to the end of PDF 42 (the next entry, hoyer-1897, begins on PDF 43).
- Ten figure crops: `assets/bouwman-1897-figure-{1,2,3,4,5,6a,6b,7a,7b,8}.pdf/.svg`, the
  printed labels cut off.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts: 24 sections (articles 1–24), 11 numbered displays (1)–(11), 18 unnumbered displays,
5 footnotes, 8 figures (two of them with subfigures a, b), no macros added.

## Structure and judgments to check

- **Articles** 1–24 are `section`s with `<title/>`; PreTeXt numbers them 1–24 as printed.
  The italic run-in words that open some articles ("4. *Sextactischer Punkt* S.",
  "9. *Gewöhnlicher Contactpunkt* von l und C^n.", "13. *Spitse K auf* l.") are kept as `em`
  words of the first paragraph, not as titles, because they are partly italic, partly roman
  and partly mathematics, and in § 10, § 12 and § 14 the italic words are inside a sentence.
- **Group headings A and B** (PDF 30 "A. Nicht auf l liegende Punkte von C^n.", PDF 31
  "B. Punkte auf der Geraden l."): centred bold headings over articles 4–6 and 7–14. Articles
  1–3 and 15–24 are in no group, so they cannot be divisions; each is kept as a plain
  paragraph at the end of the article before it (§ 3, § 6), so that the order of the text is
  the printed order. A reviewer may prefer another treatment.
- **Title footnote** (PDF 28, "*) W. Bouwman, Dissert. Groningen 1896."): PreTeXt allows no
  footnote in a title; hung after "Die Form", the first words of article 1.
- **List I), II), III)** in § 3 (PDF 29–30): an `ol` with `marker="I)"`.
- **Figures 6 and 7**: the original's Fig. 6a/6b (PDF 33, in two places on the page) and
  Fig. 7a/7b (PDF 34, side by side) are each one `figure` with two subfigures, so that the
  figure numbers 1–8 agree with the printed ones; PreTeXt labels the panels (a), (b).
  Fig. 6 is placed after the first paragraph of § 8, where 6a is printed; 6b stood beside
  the third paragraph. Fig. 8 (PDF 35) is two drawings under one label, one image.
  Figures are placed between paragraphs nearest to where they are printed (several are
  printed in the middle of a paragraph; see the comment before each).
- **Page references** "s. Seite 29" (§ 8, PDF 34) and "s. Seite 30" (§ 9, PDF 35) are
  `xref`s with the printed words to Figs. 6 and 7, which are what is on those pages.
- **Displays of words**: the three lines "b und die Gerade \overline{12}, …" (PDF 30) and
  "den Büschel erster Classe K und den Büschel erster Classe \underline{1'2'}, …" (PDF 31) are
  centred on their own lines, so they are `md` with `\text`.
- **Over- and underlines on point groups**: (12\overline{345}), (2\overline{345}6),
  (\overline{345}67) and \overline{12}, \overline{26}, \overline{67} (PDF 30);
  (1'2'\underline{3'4'5'}) etc. and \underline{1'2'}, \underline{2'6'}, \underline{6'7'} (PDF 31);
  \overline{AP'} (PDF 29), \overline{A2} (PDF 31). On PDF 31 the underline of 2'6' in the text
  is printed low, under the start of the next line; read as belonging to 2'6'.
- Equation references "(1)", "(2)" … are `xref`s; PreTeXt prints the number in parentheses.

## Glyph readings a reviewer should check

- **ν or v** in (6), "ν_1 t^2 + ν_2 t^3 + ⋯" (PDF 38): written `\nu`, since it stands beside
  μ_1, μ_2; the glyph is close to the Latin v of v' in (2) (PDF 37). The shape does not settle
  it (conventions: v / ν not settled).
- **ϰ** in (11) and § 23 (PDF 41): written `\varkappa`. Here the shape is the open Greek
  kappa, clearly unlike the curled italic x of x, x' on the same and neighbouring pages
  (conventions: x / ϰ flagged).
- **ρ / ϱ**: the rho in (11), § 23 and the ρ_1 of the tangent equation in § 20 (PDF 40, 41)
  is the curly ϱ form; written plain `\rho` (clarity over typography).
- **ε**: the lunate ε throughout §§ 16–21, written `\varepsilon`.
- **ζ, η** as further coefficients (ζt^4, ηt^5 implied) in (8), the cuspidal tangent of
  § 19, § 20 (PDF 39, 40); η is the same letter as in η_1.
- **ξ** in ξ_1 is printed in a slightly unusual (Fraktur-like) form; written `\xi`.
- **Subscripts in (1)** (PDF 37) are tiny: read 5y_3^2 − 3y_2y_4 in both denominators. The
  same denominator is printed in the text of § 24 (PDF 42, "5y_3^2 − 3y_2y_4 = 0"), and N_1 of
  (5) is its value, which supports the reading.

## Looks wrong in the original (kept as printed)

- PDF 31, § 6: "der Rückkehrtangente k der Classe C^n" ("Classe" where "Curve" is meant).
- PDF 34, § 9: "Zusamenfall" (one m), beside "Zusammenfall" in the same sentence.
- PDF 36, § 13: "*Spitse*" for "Spitze"; zoomed at 600 dpi and compared with "Spitze" in
  § 6 (PDF 31): the letter has the shape of the italic s.
- PDF 37, § 15: "des Abweichungskegelschnitts x, y die Coordinaten" (no comma before x, y).
- PDF 38, (5): last line "N_1 = 5γ^2 − 4βδ + (−20βε + 28γδ) + ⋯" with no t after the bracket.
- PDF 40, § 20: the tangent's equation "(ρ_1 t^5 + ⋯)/(γ^2 + 8γδt + ⋯)." has no "= 0".
- PDF 41, (11): line N has "2k" (Latin k) where the other lines have 2ϰ.
- PDF 41, § 22: "von l_∞ und C_n" (n as subscript), elsewhere C^n.
- PDF 41, § 22: "geht ein einfacher Punkt hervor, der für drei Spitzen und drei Knoten gilt",
  where § 21 says "vierfacher Punkt"; confirmed on the zoom.
- PDF 42, § 24: "die unendlich weit entfernten Gerade" (for "entfernte").

## Faint marks (not questions)

- PDF 34, start of the first line: a speck like a full stop before "Die Anzahl": not
  transcribed (comment in the source).
- PDF 42, "in Bezug, auf C^n": a small mark after "Bezug", mid-sentence: not transcribed
  (comment in the source).
- PDF 39, "wenn β = 0·": the full stop is set high; transcribed as a full stop.
- PDF 37, "u nd" in the inline conditions: the letters of "und" are displaced; read "und".

## Other decisions

- Hyphenated line ends follow the entry's own spelling: "fünf-/punktig" → "fünfpunktig";
  "auf-/einander" (PDF 33) → "auf einander", the entry's spelling everywhere else.
- Footnote of PDF 37: "3<sup>de</sup>" written "3de" (no superscript in PreTeXt text);
  "lÿnen" kept (Dutch ij set as ÿ). Journal name as `pubtitle`; the italic "Afd. Natuurkunde",
  "reeks", "Dl IX" as `em`.
- Salmon's book title (PDF 28, roman in the print) is a `pubtitle`, by the standing rule.
- Names letter-spaced in the print (Halphen, van den Berg, v. d. Berg) are plain text.
- Long displays: (8) (PDF 39) and the unnumbered inflexion display of § 20 (PDF 40) have very
  long numerators; they may be wider than the PDF text block. Not broken, since the original
  sets each as one fraction; the reviewer's build will show whether they fit.
- The signature mark "3*" (PDF 39) and "Mathematische Annalen. IL. 3" (PDF 37) are omitted.

## Conventions to add

- Greek kappa in Bouwman (PDF 41) is clearly the open ϰ, unlike italic x: `\varkappa`.
- Curly rho ϱ: written `\rho`.
- Lunate epsilon: `\varepsilon`.
- A centred group heading that does not fit the numbered divisions (Bouwman's "A.", "B."):
  a plain paragraph in its place, with a comment.

## Renumbered divisions

None. (Figs. 6a/6b and 7a/7b keep their numbers as subfigures 6(a), 6(b), 7(a), 7(b).)

## Unreadable

Nothing.
