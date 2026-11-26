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
