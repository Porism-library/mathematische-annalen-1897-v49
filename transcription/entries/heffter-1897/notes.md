# Notes: heffter-1897, "Ueber Tripelsysteme" (printed pp. 101-112, PDF 105-116)

## What was done

- Pass 1: read all twelve pages (each page image once, then zooms at 300-400 dpi of every
  display and number table); manifest in `manifest.md`.
- Pass 2: the whole entry in `source/entries/heffter-1897.ptx`. The prose comes from the OCR
  checked against zooms. All mathematics and every number table were read from zooms. Each
  table in §§ 2, 3, 5, 6, 7 was checked arithmetically: every column sums to 0 mod n (tables
  (10), (11)), or else each group of three has sum n, or one number is the sum of the other
  two (forms Ia / IIa). Every column passes, so the digit readings are consistent.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted per page against the scan. The counts match: PDF 107: 3, 108: 5,
  109: 4, 110: 6, 111: 5, 112: 5, 113: 8, 114: 5, 115: 6.

## Structure and judgments for the reviewer

- **Opening text** (PDF 105-106) before § 1 is the chapter's `introduction`.
- **§ 1-§ 7** are `section`s with titles, `heffter-1897-section-N`. The printed § numbers
  match PreTeXt's section order, so nothing is renumbered. The references "§ 1" (PDF 111)
  and "§ 2" (PDF 116) are `xref text="custom"`.
- **Problems I, Ia, II, IIa** (PDF 107, 111) are set in italic with their label and no
  heading word. They are marked up as `problem` with the bare label as `title`, and every
  later "Problem I", "Form Ia" and so on is an `xref text="custom"`. The naming sentence
  "das wir als *Differenzenproblem* I. bezeichnen" (PDF 107, and II on PDF 111) is left as
  plain text. PreTeXt sets example-class blocks upright, so the italic runs inside the
  statements are kept as `<em>` (the mathematics stays outside the `em`, as printed).
  A reviewer may prefer a different block or no `em`.
- **Theorem, PDF 112** ("Ist g so bestimmt, so stellt ... (17) ... eine Lösung des
  Differenzenproblems II dar."): an unheaded italic statement, so it is a `theorem` (German
  "Satz" heading added by PreTeXt). The proof that follows has no "Beweis" heading and is
  left as plain paragraphs.
- **PDF 109, "Somit ist gezeigt, dass ..."**: italic clauses inside a sentence of
  prose, not a free-standing statement. They are kept as `<em>`, not as a theorem. A
  reviewer should confirm this.
- **Display labels**: (1)-(21) run consecutively and use `number="yes"`; (5)-(9) and
  (19)-(20) are numbered `mrow`s. (G) (PDF 108) is hand-labelled `\tag{G}`.
- **a), b) on PDF 112 and α), β) on PDF 113** are written inside their displays as printed.
  The prose references to them ("Fall a)", "nach α)") are plain text, not links.
- **(2) on PDF 108** is printed on two lines, broken after "; . ."; it is one line here.
- **Number tables** are `md` arrays. The headings "n = 49", "6m + 3 = 27" and so on are the
  first `mrow` of their display. Column gaps follow the page (`@{\qquad}` between the
  printed blocks). The rule in the n = 25 table (PDF 110) and the rules of the
  Tripelsystem (PDF 114) are `|`.
- **"mod."** is written `\text{mod.}` with spaces, as printed. **g′** (PDF 112) is printed
  with an acute-like prime and is written `g'`.
- **α / a**: the exponents in (3)-(9) and (18)-(20) have the open Greek α form (compare
  the label α) on PDF 113). The differences "a, a, 2a" on PDF 114 have the closed Latin
  a. Both follow the book's a/α convention.
- **Footnotes**: book titles and journal names are `pubtitle`. Netto's book title is
  printed in quotation marks and is a `pubtitle` here. Heffter's article title "Ueber das
  Problem der Nachbargebiete" (PDF 106) is an `articletitle`.
- **References to Netto's §§ 4, 5** (PDF 108, 111, and the footnote on PDF 111) are outside
  the book: plain text plus an `XREF` comment saying so.
- The byline "Von Lothar Heffter in Giessen." is kept in a comment, following the
  conventions file.

## Looks wrong in the original (kept as printed)

- PDF 108, display (1): the last term is printed `g^{2m-1}` without the minus sign that the
  pattern (and the same arrangement as (14) on PDF 111) has. A 600-dpi zoom confirms no
  minus.
- PDF 105, footnote ***): "S, 220ff." has a comma after S. PDF 106 footnote: "Math. Ann,"
  has a comma.
- PDF 111, (12): "0, 2m + 1 4m + 2": no comma after 2m + 1.

## Faint marks, kept at their sensible reading (no question raised)

- PDF 107: "0, 1, 2, . . ,, 6m" (two dots, two commas) is written `0, 1, 2, \ldots, 6m`, and
  "1, 2, . . . . 6m" in Problem I is written `1, 2, \ldots\ 6m`. Comments say what the page
  shows.
- PDF 111: "2m+2,,..,4m+1, 4m+3,.. ..,6m+2" in Problem II is written with `\ldots`.
- PDF 108 (G): ",..," in the middle row is written `\ldots`.
- PDF 109: "ungeraden" has a speck over the n (the OCR read "urigeraden"). There is also a
  speck after "8" in "2, 8, 49".
- PDF 110: a speck after 27 in the n = 91 table. PDF 115: a speck after 19 in the
  6m + 3 = 81 table.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- "mod." in congruences: `\ \text{mod.}\ ` (upright, with the period as printed).
- Labelled problems printed as "I.", "Ia." with no heading word: `problem` with the bare
  label as `title`; references `xref text="custom"`.
- Number tables set as displays: `md` with an `array`; the printed heading line of a table
  ("n = 49") is the first `mrow`.
