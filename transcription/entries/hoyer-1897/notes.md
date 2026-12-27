# Notes: hoyer-1897

P. Hoyer, "Anwendungen der Theorie des Zusammenhanges in Reihen auf die Theorie der
Substitutionengruppen", printed pages 39–48, PDF 43–52. The entry fills its pages exactly: it
begins at the top of PDF 43 and ends on PDF 52 with "Burg b./Magdeburg, 2. October 1896."

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 43 52`); manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/hoyer-1897.ptx`. Prose from the OCR checked line by line
  against 300-dpi zooms; all mathematics read from zooms (600–1200 dpi where a subscript,
  prime or relation sign was in doubt). `xml:lang="de-DE"`, as other German entries have it.
- Pass 3: `./scan validate`: clean, every reference has its target.

Structure: five sections (§ 1 to § 5, numbered 1–5 by PreTeXt as printed); three
theorem blocks titled I, II, III (italic statements headed only by the numeral, PDF 45);
seven footnotes; 12 displays (PDF 43: 1, 45: 4, 46: 2, 47: 1, 48: 1, 49: 2, 51: 1), the same
count as the page. Internal references: "III" (PDF 45), "§ 4" twice (PDF 50), "§ 1" (PDF 52),
each an `xref` with the printed text. No macros added. No figures.

## Looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 45, display in III: "(1, ((x₁x₂)(x₃x₄), …)" with an extra opening parenthesis that is
  never closed (540 dpi).
- PDF 45 and PDF 47: the same order-8 group is printed with (x₁x₄x₃x₂) on PDF 45 and
  (x₁x₄x₂x₃) on PDF 47 (800 dpi). Each kept as its page prints it.
- PDF 45: "von wesentlicher Bedeutung is, .so dürfte": "is" kept; the stray full stop before
  "so" is left out, with a comment (a misplaced point that does not change the sense).
- PDF 49, § 4: "die Buchstabencomplexe von S_β^δ aus denen von S_β": both subscripts look like
  β (590 dpi, compared with γ two lines lower); the argument suggests γ.
- PDF 51: "Substitutionen S … S_{l+1}": first S has no subscript (800 dpi).
- PDF 51: "(A₂) von S zwei": S without a subscript, a gap where one would stand (800 dpi);
  presumably S_β.
- PDF 52: "S_α″S_β′S_γ = 1 und also S_α″S_β″S_γ": the second S_β has two primes (650 dpi).
- PDF 50: "wegen S₁^δ S₂ … S_{l−1} = S_l^{−1}" is printed with S₁^δ (the case S_α = S₁, so
  probably intended); kept.

## Faint or broken marks (sensible reading kept, comment in the source)

- PDF 48, footnote: the final 3 of "g = 3" is broken; supplied (forced by α = 0, n = 3), with an
  `UNREADABLE` comment. The word after it, "muss", is blurred in the small type (OCR "muse").
- PDF 52, last group: the subscripts of (x₃x₄) and (x₁x₄) print thin, like 1s; read as 4 (the
  group is the one on PDF 48; (x₁x₁) has no sense).
- PDF 50: "S₁, · . . S_l, S_α": dots uneven, read as `\ldots`.
- PDF 51: "durch Fortlassen von S_α": the subscript is worn and could pass for σ; read as α,
  the letter used throughout that argument. **Reviewer may wish to confirm.**

## Judgments for the reviewer

- ≥ / ≤: most are printed with a double bar (≧, ≦; e.g. PDF 47 "g ≧ 10", "g ≧ O − n" at
  800 dpi), a few with a single bar (PDF 46, display). All are `\geq` / `\leq`, per
  conventions.md. Every relation sign was read on a zoom: the strict > in § 5 ("> n − 1",
  PDF 50) and on PDF 47 ("O > 12", "g > 6", "g > 10") are strict on the page.
- "α ≷ β" (PDF 43, 49) written `\gtrless`.
- The exponent on S_γ, S_α, S_{l+1} is δ (1200 dpi on PDF 51), not ϑ.
- PDF 46: the footnote mark *) stands inside the display "g = Σ e_α − (n − 1)*)."; the
  footnote hangs just after the display, since a display holds no footnote.
- PDF 48: the footnote to "ist*)" contains a formula set on its own line; a footnote holds no
  display, so it is inline `<m>` there, with a comment.
- PDF 47–48: the three group types "1.", "2.", "3." are kept as paragraphs that begin with the
  printed numeral (no list), since each holds a display and a second sentence.
- PDF 49 (§ 3, end) and PDF 52 (end): the italic conclusions are `<em>` in the prose, split
  around the displays; they are not set as theorems (no numeral or heading on the page).
- PDF 44: footnote "Math. Annalen Bd. 40" and PDF 46/49 "die zu Anf. cit. Abhandl. B § 1"
  point to Hoyer's paper in Math. Ann. Bd. 40, outside this book: XREF comments say so.
  "Programm des Victoriagymnasiums in Burg" is left as plain text (not a pubtitle).
- "S₁′ … S_l′" on PDF 43: the tiny subscript is read as l (the text's l), not i.

## Renumbered divisions

None (§ 1–§ 5 are sections 1–5).

## Conventions to add

- "≷" (greater-or-less, used for "not equal" between indices): `\gtrless`.
- The upright product capital Π (PDF 50): `\Pi`.
