# Notes: loewy-1897 (A. Loewy, Zur Theorie der linearen Substitutionen. II)

Printed pages 448–452, PDF 452–456. Model: claude-opus-5-5.

## What was done

- Pass 1: read all five page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose taken from the OCR and checked line by line against 300-dpi zooms of every
  paragraph; every display and footnote read from zooms (600 dpi for γ and ρ on PDF 455).
  Written to `source/entries/loewy-1897.ptx`. No macros added, no figures.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts in the file: 6 `theorem`, 23 displays (`md`), 10 footnotes, page comments for 448–452.
Displays per page, checked against the scan: PDF 452: 2; 453: 16 (the R⁻¹U₁R display has
three lines); 454: 3 (the R′SR chain has five lines); 455: 2; 456: 0.

## Judgments for the reviewer

- **Theorem blocks** (standing rule): six italic statements set off in the text with no heading are
  `theorem`s, so PreTeXt prints "Satz 1" etc. where the original prints nothing:
  PDF 452 (the theorem of part I, with its display U₁ = RU₂R⁻¹ inside the statement), 454,
  455 (three), 456. The argument after them stays plain paragraphs (no "Beweis" printed).
  On PDF 455 "Ferner gelten folgende Sätze:" is followed by a single italic statement; the next
  paragraph ("Das zuletzt angeführte Resultat …") is upright and is not part of it.
- **Multiplication dot**: the print uses a baseline period between factors
  ("(P⁻¹)′ . S . P⁻¹U₁P"), written `\,.\,` (PDF 453, 454).
- **½ exponents**: printed as stacked fractions; written `^{\frac{1}{2}}`, `^{-\frac{1}{2}}`.
- **ρ**: the curly-tailed ρ of the typeface; written `\rho` (clarity rule). PDF 454–456.
- **Exponents δ, γ, α**: read on zooms as Greek (δ on PDF 454–455; γ at 600 dpi, PDF 455; α on PDF 456).
- **"2m + 1^te Potenz"** (PDF 456): the "te" is a superscript in the print; written `<m>2m + 1^{\text{te}}</m>`.
- **Taber's title** (PDF 452), printed italic inside „…“: `articletitle`, which supplies the quotation
  marks (the italic is lost). Frobenius's paper titles in the footnotes are plain in the print
  and are left plain; journal names are `pubtitle`.
- **Letterspaced names** (Taber, Frobenius, Rawitsch; German Sperrdruck) are set as plain text.
- **"Taber-schen"** hyphenated at a line end (PDF 455, in theorem 4): written "Taber'schen", the entry's
  spelling elsewhere (PDF 455).
- **Closing matter** (PDF 456): the date line "Rawitsch, im August 1896." is a paragraph; the correction to part I,
  printed after the article between two short rules, is kept as two closing paragraphs with a comment.
- **References to part I** (Math. Ann. 48: p. 97 ff., p. 106, § 3, § 4, pp. 107–108, p. 104) and to Taber
  and Frobenius are outside the book: printed text plus `<!-- XREF: …; not in this book -->`.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 453: the last exponent in (PS⁻¹P′S)^½U₁ = U₁(PS⁻¹P′S)^½ is broken (its 2 looks like "|2′"); read ½.
- PDF 453, footnote: "16. Januar 1896": the mark after 16 is heavy and could be a comma; read as the period.

## Looks wrong in the original

Nothing confirmed. Spellings that vary within the entry are kept as printed: "kogredient" (PDF 452) and
"cogredient" (PDF 454–456); "Funktion" (PDF 453) and "Function" (PDF 454–456); "Wert" and "Werth(e)".

## Unreadable

None.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- Baseline multiplication period between factors: `\,.\,`.
- Letterspaced (gesperrt) names in German prose: plain text, not `<em>`.
- ρ in its curly-tailed form: `\rho`.
- Ordinal superscripts after a formula ("1^te"): inside the math as `^{\text{te}}`.
