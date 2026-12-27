# Notes: horn-1897-2

J. Horn, "Verwendung asymptotischer Darstellungen … Differentialgleichung. II",
printed pp. 473–496, PDF 477–500. File: `source/entries/horn-1897-2.ptx`.

## What was done

- Pass 1: read the OCR of PDF 477–500 and every page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, page by page, from the title (PDF 477) to the
  dateline "Charlottenburg, 3. Februar 1897." (PDF 500). Prose from the OCR checked against
  zooms of the page; every display read from zooms (300–600 dpi; the scan itself does not
  resolve more than about 150 dpi, so the very smallest exponents stay uncertain, see below).
  Page comments `<!-- page N (PDF M) -->` at each printed page.
- Pass 3: `./scan validate` is clean; every reference has its target. No HTML/PDF build (not
  my job).
- No macros added to `main.ptx`. No figures in this entry.

Counts: 4 sections (+ introduction), 26 labelled displays ((A), (1)–(25), (8'), (15')),
3 unnumbered theorems, 2 blockquotes, 24 footnotes. Displays were checked page by page
against the scan as they were written.

## Structure and markup choices (reviewer, please check)

- Opening text (before § 1) is an `introduction`. §§ 1–4 are `section`s with `<title/>`.
- Three italic statements without heading set as `theorem` (PDF 485, 488, 492–493); German
  `xml:lang` so they print as "Satz".
- PDF 494: the quoted theorems of Poincaré and Hadamard, printed between „ “ and each holding
  a display, are `blockquote`s (a `q` cannot hold a display). The printed quotation marks are
  therefore not shown as characters. Comment in the source.
- Footnote marks printed inside displays (PDF 477, 478, 479, 486, 490 twice, 494, 499) are
  attached right after the display (a display cannot hold a footnote); comment at each.
- PDF 486: McMahon's two-line display inside the footnote is set inline (`fn` cannot hold `md`).
- The prose's footnote mark on the first theorem (PDF 485) is inside the theorem statement, as printed.
- Short radicals ^{m+1}√n!, ^λ√n!, ^{1+δ}√n! (PDF 494, 496): the vinculum covers only n;
  written over n! as the sense requires (comment at each).

## Unreadable / supplied (UNREADABLE comments)

- PDF 491: second sum of "Ebenso ist von den Reihen …": the denominator is damaged (left bar
  and the bar over x lost against the fraction line). Supplied as |x̄_k|², which "Ebenso"
  requires. Comment `UNREADABLE` kept.
- PDF 492: "|e^{g(x)}| < e^{H|x|^λ}": the exponent of |x| cannot be told from 2 at the scan's
  resolution; written λ, which the following "höchstens λ^ten Grades" requires. Reviewer
  should confirm.

## What looks wrong in the original (kept as printed, each zoomed and confirmed)

- PDF 481: the root of (6) is called "x_k" (lower case) at the end of the page; the next page calls it X_k.
- PDF 482: "innerhalb 𝔈^k" — k as superscript, elsewhere 𝔈_k.
- PDF 484 footnote: "dem Gebiet − ω arg x < ω" — no sign between −ω and arg x.
- PDF 487: "α und β_n convergiren" — α without subscript n.
- PDF 487, (10): c̄ = (1/2i) log(− ϱ₂c̄₂/(ϱ₂c̄₁) · B₀/A₀) — ϱ₂ in the denominator too (ϱ₁ expected).
- PDF 488: the transformed equation reads "= 1 + Σ t^{ν+1}(t+ξ)^ν" — no K_ν, and (t+ξ)^ν
  where p. 476 has K_ν t^{ν+1}(1+ξ)^{ν+1}.
- PDF 488, (12): the sum runs over p+q ≧ n (≥), where (8) has ≦.
- PDF 489: "f̄(x) = … = e^{−2πiλ₁}((c₁ − c₂(e^{2πiλ₂}−1)) η̄₁ + c₂η̄₂" — brackets unbalanced as printed.
- PDF 489: "η₂' = γη₁ + βη₂" — β where δ is used in the next display.
- PDF 490: "y = e^{−(a₁/2)x}," — no factor after the exponential; and "(𝔵 − q) d𝔶/dx" with an italic x.
- PDF 492: first line of the chain "|G₁(x) ≦ …" — no closing bar.
- PDF 492, third line of the chain: exponent "… − |x|^ε" as printed.
- PDF 493: in the theorem, "y₂ = y^{−λ₁−λ₂−1} G₂(x)" — y, not x, as base (compare (13)).
- PDF 496: "y = f(x) = c₁η₁ + c₂y₂" — y₂, not η₂.
- PDF 497: "(log c + kπ)/(c + kπ)" in the sum, without brackets round c + kπ in the logarithm.
- PDF 498: "e^{ix_k'} = c^{i(c'+kπ)} …" — the base prints as c (no crossbar, beside a clear e on
  the left); e is meant. **Reviewer: confirm c rather than a worn e.**
- PDF 500: "die Wurzel x_k' der Gleichung f(x) = 0" — no prime on f.

## Broken letters read at their sensible reading (comment in source; not questions)

- PDF 477 fn **: "Slelle" (broken t) → "Stelle".
- PDF 489: "deu Formeln" (broken n, as often in this face) → "den".
- PDF 481: the sign under the sum in (5) is broken; read > (p+q > 0) as on p. 476.
- PDF 486 fn: a speck after ψ_n in McMahon's equation, not a prime.
- PDF 489: the subscript of λ in c̄₁ (first pair, for G₁) is blurred; read 2, as in c₁ above it
  and as the relation for c̄₁ on the same page gives.
- PDF 497: a stray mark after x under the first lim; not a character.
- Elsewhere the OCR's "Rechnuugen", "augenommen" etc. are the same broken n; transcribed as words.

## Glyph readings

- κ of the remainders κ_n, κ_ν (PDF 479 ff., 495): an open kappa clearly distinct from the
  italic x on the same lines → `\varkappa`. Not the doubtful Cantor case of the conventions.
- ν (the summation index ν, PDF 479 ff.): read as ν in Greek company with μ, λ; it is the index
  of A_ν, B_ν, K_ν throughout. Per conventions this v/ν reading is listed for a reviewer:
  PDF 479, 480, 483, 486, 490, 491, 493, 494, 495.
- ρ (ϱ₁, ϱ₂ PDF 487; ϱ PDF 496–497; ϱ_n PDF 499) written `\varrho`; σ (PDF 496–497) `\sigma`.
- Fraktur: 𝔓 (PDF 482) `\mathfrak{P}`; 𝔈_k (PDF 482–484) `\mathfrak{C}`; ℜ (PDF 492, 496)
  `\mathfrak{R}`; 𝔵, 𝔶 (PDF 490) `\mathfrak{x}`, `\mathfrak{y}`.
- The z of the expansions is the tailed z of the conventions → z.
- ≦ / ≧ signs are printed with a double bar throughout; written `\leq`, `\geq` (conventions).

## Conventions to add

- Double-barred ≦ ≧ (as in Horn) are written `\leq`, `\geq`, like the single-barred ones.
- A quoted statement that holds a display is a `blockquote` (the printed „ “ go unprinted).
- Fraktur capitals and lower-case letters: `\mathfrak{…}`; real part ℜ: `\mathfrak{R}`.
- "arctg": `\operatorname{arctg}`.

## Renumbered divisions

None: §§ 1–4 are sections 1–4.

## References

- "Seite 453 ds. Bds." (PDF 477) → `xref` to `horn-1897` (part I) with the printed words.
- External citations (Math. Ann. Bd. 33, 36, 42; Liouv. Journ.; Bulletin; Act. math.) are
  outside this volume; `XREF ... not in this book` comments on the Math. Ann. ones.
- The "frühere" results of part I (e.g. "Wie früher gezeigt wurde", PDF 478) cite no label, so no XREF.
