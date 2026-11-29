# mahagri: fixes found in review

Found while reviewing mahagri's scorecard (November 26). Each fix is for the template (build_doc_'s
`src/flow.yml`, `mahdept` scorecard) or docflow, so it reaches every department; nothing is changed yet.

## 1. A heading ending in a visarga, "शासन निर्णयः", is not seen

**Done** (Nov 26, template 894c0db, decision 46): with "शासन पूरक पत्र" and "शासन ज्ञापन शुध्दीपत्र :-" (seen in review).

- **Seen in:** MH_GR_202010261601508001: the heading "शासन निर्णयः" (page 3, block r4.b28) is labelled preamble, and
  so is everything after it up to the signature (r4.b28–r4.b51). The GR is in "no decision section".
- **Why:** the decision's start pattern (roles, `gr:decision` `start`) checks that the kind word ends there with
  `(?![ऀ-ॿ])`, no Devanagari after it. The visarga ः (U+0903), used as a colon, is Devanagari, so "निर्णयः" fails
  before the separators, which already allow "ः", are reached. The order-kind field pattern (`kind`, within
  `gr:decision`) has the same check.
- **How many:** 318 of mahagri's 438 "no decision section" GRs have a block starting with "<kind word>ः"
  ("शासन निर्णयः", "शासन आदेशः", "शासन परिपत्रकः", …).
- **Fix:** `(?![ऀ-ॿ])` → `(?!(?!ः)[ऀ-ॿ])` after the kind word in both patterns; "शासन निर्णयः" and "शासन आदेशः"
  added to `src/patterns_test.yml`'s matches.

## 2. The order kind is missed when its word is not at the start of a block

**Done** for items 1 and 2 of the fix (Nov 26, template 894c0db): a heading at the end of a masthead block, then the
closing line. Item 3, the running header, **not done**: not every GR prints one. The lines of a block are joined with
spaces, so "the start of a line" is matched as the end of a masthead block instead. The layout split (a heading on a
masthead block's last line) is left: it would change block ids.

- **Seen in:**
  - MH_GR_202008101308441301: "शासन आदेशः" is a block of its own after the masthead (r4.b7), but with the visarga
    (fix 1) it starts no decision: it and the next two blocks are left as list items; the decision starts later.
    The masthead's line has only "क्रमांक : क्र. पसंप्र -२०२०/…", no kind word. Kind: none.
  - MH_GR_202008101259108101: "शासन आदेशः" is the second line of the masthead's date block ("दिनांक : ०७ . ०८.२०२० |
    शासन आदेशः", r4.b6), so a pattern anchored at the block's start never sees it. Kind: none.
- **Why:** the kind is read only from the start of a block (`^`) within the masthead or the decision, and the order
  line's own kind word. Both GRs say what they are three more times: the heading, page 2's running header "शासन
  आदेशः क्रमांकः पसंप्र -२०२०/…", and the closing "सदर शासन आदेश महाराष्ट्र शासनाच्या … संकेतस्थळावर …".
- **How many:** 124 of mahagri's 7,801 GRs have no kind. Over each GR's whole text (an estimate, not yet limited to
  the sections the flow would look in):
  - a kind word at the start of any **line**, with fix 1: 54
  - the closing line "सदर <kind> (महाराष्ट्र) शासनाच्या …": 57
  - either: 68; most of the 56 left are 2002 GRs (scans, legacy fonts: to look at separately)
- **Fix (proposed):**
  1. the kind pattern at the start of any line (`(?m)^`), not only of a block, within the masthead and the decision
     (and the block just after the masthead);
  2. then, when still none, the closing line "सदर <kind> … संकेतस्थळावर" as a fallback (it names the kind in almost
     every GR since about 2010);
  3. the running header "<kind>ः क्रमांकः …" on later pages as a last source.
- **Also:** a heading on the masthead's last line (MH_GR_202008101259108101) should start the decision, not stay in the
  masthead: the layout keeps the two lines in one block; to look at with the roles step.

## 3. "characters not converted" counts GRs with nothing to see

- **Seen in:** MH_GR_202002171316252701, MH_GR_202002171323239001: nothing wrong; each has one warning, "Times New
  Roman has no converter and 1 of its 1 characters look like a legacy encoding; its text is passed through".
- **Why:** the scorecard counts a GR when it has any `unipdf:no_converter` or `unipdf:unconverted_char`.
- **How many:** of the 856 GRs in the cell: 817 have 1–3 such characters, 37 more than 3, 2 characters actually left
  unconverted. Fonts: Times New Roman (458 warnings), Cambria (325), Symbol (83), Wingdings (61).
- **Fix (proposed):** the scorecard counts `unconverted_char`, and `no_converter` only above ~10 characters (about 39
  GRs left); perhaps pdftext not warning for symbol fonts (Symbol, Wingdings) at all (a docflow version bump).

## "A section found without its heading" (reviewed November 26)

All five **done** (template c662047, decision 46); each GR below rerun on mahagri and checked.

### 4. Other headings ending in a visarga: "प्रस्तावनाः"

- **Seen in:** MH_GR_202001151634060901 (r8.a4): "प्रस्तावनाः" not seen, so the preamble and the decision were one
  decision found without its heading. MH_GR_202001141727431301 (r8.a6) and MH_GR_202001171706442701 (r8.a6): "शासन
  निर्णयः" left in the preamble (fix 1).
- **Fix:** the visarga allowed after every section's heading word: references, preamble, copy list, annexures.

### 5. "(रु.लाख)" taken for a signatory's name in brackets

- **Seen in:** MH_GR_202001141727431301, MH_GR_202001171706442701: a table's unit "(रु.लाख)" in the decision matched the
  signature's "name in brackets with initials" ("( सु. भा. बलमे )"); everything after it became a copy list and annexures
  found without their headings, and the real signature an annexure.
- **Fix:** not when the brackets hold "रु." or "रुपये", or "लाख", "कोटी", "हजार".

### 6. References the layout put in one block

- **Seen in:** MH_GR_202001161459381301 (r8.a4): references 3–7 printed as numbers in one column and their text in
  another; the numbers became blocks of their own ("३.", "४.") and the five texts one block of 452 characters, over the
  references' 400-character limit, so it was taken for a decision without its heading, overlapping the references.
- **Fix:** a block with four or more "क्र." or "दि." goes on in the references up to 1,500 characters.
- **Not fixed:** the layout splitting the numbers from their text (the references' entries still not one each).

### 7. A digital signature's block ends the signature

- **Seen in:** MH_GR_202001221637588601 (r8.a7): "Suhas Madhusudan Digitally signed by … DN: CN = …" after the
  Governor's line is longer than the signature's 150-character blocks, so it and the name below became a copy list.
- **Fix:** the signature goes on through a block with "Digitally signed" or "DN:".

### 8. An annexure at "विवरणपत्र "अ"" read as the copy list's

- **Seen in:** MH_GR_202003021728480701 (r8.a8): "विवरणपत्र "अ" | शासन निर्णय …" after the copy list's 23 numbered entries
  stayed in the copy list.
- **Fix:** an annexure starts at "विवरणपत्र" followed by a letter or number ("विवरणपत्र "अ"", "विवरणपत्र-१").
- **Proposed, not built:** "since 2020 the copy list's entries are numbered", as a rule: a copy list whose entries are
  numbered ends at the first block without a number. The rules look at one block at a time; this needs one that
  remembers the entries before (a docflow change, for every department).

### 9. A bold run inside a paragraph splits it, and its line becomes a "heading" (proposed, not built)

- **Seen in:** MH_GR_202001141727431301: paragraph 3 ("३. तसेच, संदर्भाधीन …") is three blocks: r4.b31 (two lines),
  r4.b32, a "heading" (the line "देण्यात आलेला राज्य हिस्स्याचा निधी ₹ ३२.७९२ लाख (रुपये बत्तीस लाख … दोनशे", most of its
  words bold: the amount in words), and r4.b33. Studio shows r4.b32 bold all through, being a heading. Paragraph 2
  (r4.b26) is a "heading" for the same reason.
- **Why:** docflow's layout step (`pdftable_finder`, docflow `tasks/pdftables.py`) calls a line bold when more than half
  its words are, and starts a new block whenever a line's boldness differs from the line before; an all-bold block of up
  to 4 lines is a heading. GRs bold the amounts and the key phrase in the middle of a sentence.
- **How many:** in mahagri's 3,587 GRs from 2020, 1,080 "headings" over 60 characters following a line that does not
  end a sentence, in 717 GRs (an estimate). These also break the sections' rules (a heading is looked at for a
  section's start) and the translation units (half a sentence each).
- **Fix (proposed):** a change of boldness starts a new block only where a block could end anyway: the line before ends
  a sentence or is short (does not reach the right margin), or the new line starts with a marker; a bold run inside a
  justified paragraph stays in it. The same for joining a paragraph across pages.
- **Cost:** a docflow change of the layout step (its version bumped): every department's layout, tables, roles and the
  rest run again (no text or OCR, nothing paid), and block ids change; mahfin's translations are by block, so mahfin's
  translate_ must not be paid again for it (keep the old translations, or hold mahfin back).

### 10. The references' heading spelt without its anusvara, "सदर्भ:-" (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202002051225046701: the heading "सदर्भ:-" (r4.b5) for five references (r4.b6–r4.b10) between the
  masthead and "प्रस्तावना :-"; labelled `gr:decision` with confidence 0.5 (an inferred section), not references.
- **Why:** the references' start pattern lists संदर्भ and the legacy-font spellings संदभव, संदभभ, संदभण, but not
  सदर्भ. With no heading seen, the blocks after the masthead form a section without one, and roles infer it as the
  decision (what an unheaded section after the masthead usually is).
- **How many:** in mahagri, 2 of about 2,240 references' headings: 202002051225046701 ("सदर्भ:") and 20080617103339001
  ("सदर्भ").
- **Fix (proposed):** the anusvara optional, `सं?दर्भ`, in the references' start pattern, with a patterns_test case;
  perhaps also: an inferred section whose blocks each start "<n>." and hold "क्र." and "दि." is references, not the
  decision.

### 11. An annexure's title on the next page kept in the copy list (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202002261525496001: the copy list ("प्रति," r4.b14, entries १)–५) to r4.b19, page 1) takes in page
  2's first block, the annexure's title "दुग्धव्यवसाय विकास विभागातील सुरक्षा गट-ब … दिनांक १.१.२०२० ची स्थिती …
  अंतरीम ज्येष्ठतासूची" (r4.b20, all bold, a "heading"); the table after it (r4.b21) starts an annexure found without
  its heading (confidence 0.5). The signature names it: "सोबत:- अंतरीम ज्येष्ठतासूची".
- **Why:** the copy list goes on through any block that is not a long sentence (250 characters or more ending "… आहे.",
  "… यावी.", …); the title is 197 characters and no sentence. The annexure has no "परिशिष्ट" heading, so only the table
  starts it.
- **How many:** in mahagri, 227 GRs whose copy list goes on to a later page and ends where an annexure without its
  heading starts on that page (an estimate; some may be a copy list that does go on).
- **Fix (proposed):** the copy list ends at an unnumbered block that starts a page and is a heading (or comes just
  before a table); it starts the annexure instead, as its title.

### 12. Pages of prose inside a ruled frame read as tables, so no section is seen (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202509221649410701: from the preamble on, pages 1–3 are ruled (the GR typed in a bordered Word
  table, it seems); the layout made them tables of one used column, a line per cell: r4.b10 (27 cells: "प्रस्तावना -",
  the preamble, "शासन निर्णय :-", paragraph 1), r4.b13, r4.b16 (paragraphs 2–5), r4.b17 (the copy list's entries
  1–14). The roles step looks for a section's heading only in a block's first line, and a table's first cell is not
  read as one: after the references everything is one decision found without its heading (confidence 0.5), copy list
  entries 15–19 on page 4 included; no preamble, signature or copy list. (The digital signature, r4.b15, is in no
  section.)
- **Why:** see fix 14: the "rules" are white rectangles drawn behind each line (38 on page 1, 38 on page 3), not
  lines anyone sees; pdftable_finder takes their edges for a grid.
- **How many:** in mahagri, 117 GRs have a section's heading ("प्रस्तावना", "शासन निर्णय :-", "प्रत", …) inside a
  table cell; 19 from 2025, 14 from 2024, 23 from 2018.
- **Fix (proposed), in docflow's layout (version bump):** a ruled grid whose text is all in one column, a line per
  cell, wrapping to the cell's width, is prose in a frame, not a table: its lines go to paragraphs as on any page. To
  look at with the 117 to make sure real one-column tables (lists of names) keep their table.

### 13. References printed in columns end early; the rest becomes a decision near them (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202506241456485001: the references ("वाचा -", eight entries) are printed in three columns (the
  number, "कृषि व पदुम विभाग, शासन निर्णय,", the order number and date). The layout cut them up: the numbers are blocks of
  their own ("१.", "२.", "४."–"८."), entries 1–2 and 4–8's text became tables (r4.b10, r4.b11, r4.b18, the columns
  side by side), entry 3 a paragraph. The references stop at the first table (r4.b10); from there to "प्रस्तावना -"
  (r4.b10–r4.b18) is a decision found without its heading (confidence 0.5), between the references and the preamble.
- **Why:** a table block does not go on in the references (their `continues` is for text blocks), and nothing but a
  heading starts the preamble, so what is left over after the references is inferred as the decision. The layout's
  part is fix 6's: a reference's number split from its text, here with the text taken for a table.
- **How many:** in mahagri, 70 GRs have an inferred decision between the references and the preamble or the decision's
  heading; 16 of them with a table in it; spread over 2002–2025 (8 in 2024, 5 in 2025).
- **Fix (proposed):**
  1. roles: the references go on through a table, and through a block that is only a number ("४."), up to the
     preamble's or the decision's heading;
  2. roles: an unheaded section between the references and the preamble is the references', not a decision
     (a decision never comes before the preamble);
  3. layout (with fix 6 and 12): references in columns read as one entry per line, not a table.

### 14. White backgrounds behind lines taken for a table's rules (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202001161455576401: references 1–3's text (r4.b9) is a table of one column, a line per cell; the
  numbers "१.", "२.", "३." are blocks of their own. On page 1 the PDF draws a white, filled, unstroked rectangle behind
  each line of the references (Word's paragraph shading, white): seven abutting rectangles of 19 points, sharing a left
  edge, some reaching the right margin. Nothing shows on the page, but their edges are a grid. The same in
  MH_GR_202509221649410701 (fix 12: 38 white rectangles on page 1, 22 on 2, 38 on 3, 5 on 4) and
  MH_GR_202506241456485001 (fix 13: 14 on page 1); their real tables are drawn with stroked or dark lines.
- **Why:** docflow's `page_edges` (tasks/pdfgeom.py) takes the edges of every path the page draws, whatever its
  colour and whether it is filled or stroked; a white fill on a white page draws nothing visible.
- **How many:** not counted yet (needs each GR's PDF: only the reviewed GRs are copied here); fix 12's 117 and fix
  13's 16 are its likely share.
- **Fix (proposed), docflow layout (`ruled_lines` and `pdftable_finder`, versions bumped):** a path that is only
  filled (not stroked) with white (or near-white) is not a rule: its edges are left out. A filled dark or coloured
  rectangle (a thin bar, a shaded cell) still counts. Every department's layout runs again (no text, nothing paid);
  block ids change where a table goes away (mahfin's translations kept, not paid again).

### 15. A paragraph cut by a page break and the running header (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202008101351031501: paragraph ३ ends page 1 unfinished ("… व तसा अहवाल शासनास", r4.b10); page 2
  starts with the running header "शासन आदेशः क्रमांकः पसंप्र -२०२०/प्र.क्र. ९५ (भाग-१०) /पदुम-१" (r4.b11, typed
  heading, labelled decision), then the rest of the sentence "तात्काळ सादर करावा. …" (r4.b12).
- **Why:** pdftable_finder already takes running headers out of the flow, and `continue_pages` looks past them, but
  only a header whose letters repeat exactly on another page or in a page-1 line: page 1's line here is "क्रमांक : क्र.
  पसंप्र -२०२०/…", without "शासन आदेशः", and a two-page GR prints the header once.
- **How many:** in mahagri's GRs from 2010, about 176 breaks in 164 GRs (a block of 80+ characters ending a page with
  no stop, the next page's first block in its top 9%); most headers are "शासन निर्णय क्रमांकः …". An estimate.
- **Idea:** the layout marks furniture before joining pages: a line in the page's top or bottom band that repeats
  the masthead's order line (numbers compared as digits), or repeats on two pages or more, or matches the
  collection's patterns (page numbers "पृष्ठ २ पैकी ४", "-2-"); its block is `in_flow: false` with `core:header`,
  and `continue_pages` looks past it. An annexure's title at a page's top ("विवरणपत्र 'ब'") is not furniture: the
  band alone is not enough. With §D4b in one layout rerun.

### 16. A heading word at a line's start cuts a sentence: "परिशिष्ट-ए मध्ये …" (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202110201647007901: the preamble's paragraph is two blocks, r4.b10 ending "… प्रकरणातील ०७
  रोजंदारी" (a full line, no stop) and r4.b11 starting "परिशिष्ट-ए मध्ये तक्रारदारांच्या नावासमोर …". (r4.b11 then goes
  on to page 2 past the running header, which is furniture here: it repeats exactly on pages 2 and 3; fix 15's GR has
  two pages, so its header is printed once.)
- **Why:** the layout's `markers` hold the section headings (§D4: "परिशिष्ट", "वाचा", "प्रस्तावना", …) so that a heading
  starts its own block even when run into the paragraph before; a line starting with one starts a block wherever it
  is, and here the sentence only wrapped before "परिशिष्ट-ए मध्ये" (in annexure A).
- **Also:** MH_GR_202402011816248301 (page 2, r4.b13 / r4.b14): "… आदिवासी विकास विभागाने" | "वाचा क्र.०५ अन्वये या
  विभागास …" (by reading no. 5): "वाचा क्र.<n>" at a line's start is a citation of a reference, not the references'
  heading; the words after it to keep out include "क्र." / "क्रमांक" with a number, and "येथील", "अन्वये".
- **How many:** in mahagri, 121 cuts in 108 GRs where the heading word is followed by running text ("मध्ये", "मधील",
  "नुसार", "प्रमाणे", "येथील", "अन्वये", "सोबत", "च्या"…): परिशिष्ट 96, वाचा 25. (Of all 1,854 cuts at a marker after
  a full line without a stop, most are right: "प्रति," after the signature, "महाराष्ट्र शासन" after the subject.)
- **Bold?** (measured Nov 27, mahagri's text GRs from 2010) the cuts are almost never bold (369 not, 8 bold), but real
  headings often are not either: वाचा 27%, संदर्भ 39%, शासन आदेश 23%, the signature's "महाराष्ट्राचे राज्यपाल" 93% not
  bold, and scans and legacy fonts carry no bold at all; requiring bold would stop them starting their blocks.
- **Fix (preferred), docflow layout:** a heading marker starts a block only when (1) its line is bold, or (2) the line
  before could end a block anyway (ends a sentence or stops short, as `bold_breaks: line_end`), or (3) the line reads
  as a heading: the word, a label ("-अ", "'१'", "(एक)"), then a colon, a dash, a comma or nothing more. Of 34,491
  heading-marker breaks in those GRs, 75 pass none of the three: all but one a sentence that wrapped before the word
  ("वाचा येथील …" 42, "परिशिष्ट … मधील/मध्ये …" 24, "(वाचा क्र. ५) अन्वये …"); the one a signature line after a
  "सदस्य सचिव" line. List markers (numbers) unchanged.
- **Fix (first proposal), template:** the heading markers, and the annexure's start pattern in the roles, not when the
  heading word and its label ("-ए", "'अ'", "(एक)") are followed by such a word: a reference to an annexure, not its
  heading. A layout config change, so with §D4b/§D4c in one rerun.

### 17. A table's one row at a page's foot lost, and its next page's first row made the header (built Nov 27: doc ed1d17f, template 2c61f33, decision 49; not yet released)

- **Seen in:** MH_GR_202207291043580201: the table "दुधाळ जनावरे खरेदी समिती" (the committee: serial, member, role)
  starts at page 1's foot with one row, "१ सहायक आयुक्त पशुसंवर्धन … | तालुका खरेदी समिती …" (r4.b17, left as a
  paragraph), and goes on at page 2's top with rows २–७ (r4.b20, a table). Page 2's first row, "२ | कार्यक्षेत्रातील
  पशुवैद्यकीय दवाखान्याचे संस्थाप्रमुख … | सदस्य", is marked the header.
- **Why:**
  1. pdftable_finder keeps a ruled grid only with `min_rows` (2) rows, page by page: page 1's grid (one row, 3 cells,
     the page's last 300 px) is dropped before it could go on to page 2.
  2. Even kept, the two parts would not join: `merge_pages` wants the same columns at the same places
     (`_same_columns`, within 1% of the width), and page 2's grid is the same widths (95, 1500, 375 px) moved 207 px
     left (page 2 set with another left margin).
  3. `pdftable_cells`' `header_rows: auto` takes the first row of a table's first part as its header (the rows its
     first row's cells span); with page 1's row lost, page 2's part is the first, so its row "२" became the header.
- **How many:** of mahagri's 9,089 tables, 490 have a header row whose first cell is a serial number above 1 ("२",
  "५": the rows before it are on the page before, or lost), and 192 one starting at "१" (some a row numbering the
  columns, rightly a header). Not counted: one-row grids at a page's foot dropped.
- **Fix (proposed), docflow layout and table builder:**
  1. `min_rows` is for the table, not each page's part: a grid smaller than it at the foot of a page (the last thing
     on it) is kept when the next page starts with a table it joins; otherwise it stays text, as now.
  2. `merge_pages` compares the columns' widths, the grid moved as a whole allowed (same number of columns, each
     width within 1%), as well as their places.
  3. The header guess: a row is not a header when its cells read as data: its first cell a serial number ("२", "2.",
     "(ii)") or most of its cells numbers or amounts; a header's cells are labels. A row numbering the columns ("१ २ ३
     ४") under a header stays the header's, as now.
  4. A check (ruled_table_check): a serial column that starts above 1 or skips (१, २, ४) says rows are missing: the
     table's part on the page before not found, an issue to look at (`core:table_rows_missing`).
  With 1 and 2, this GR's table is one block over pages 1 and 2, its body rows १–७, no header (none is printed).

## Trial (November 27)

All of 10–17 run on mahagri's 3,584 GRs from 2020 (twice; four slips the first run showed fixed between: "वाचा:- १)",
a heading run into its paragraph, the signature's "व नावाने", a copy list's own heading on the next page):

| measure | before | after |
|---|---|---|
| headings inside a table | 48 | 1 |
| order lines left in the flow at a page's top | 552 | 0 |
| header rows starting with a serial | 276 | 0 |
| tables over pages | 291 | 501 |
| sections found without their heading | 179 | 161 |
| GRs with a preamble / signature / copy list | 2,628 / 3,500 / 3,559 | 2,649 / 3,512 / 3,571 |
| `core:table_rows_missing` (new) | – | 121 in 104 GRs |

No GR lost a section; the 345 tables gone were all prose (mastheads, references, paragraphs, signatures). Open: a page's
last line ending at a date ("दि.०२.") counts as a sentence's end, so its paragraph does not join the next page.
