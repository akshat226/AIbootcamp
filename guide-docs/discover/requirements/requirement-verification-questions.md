# Requirements Verification Questions - Module 2

## Question 1: Rule text boundaries
When extracting rule text, should we include any content before the first rule heading (e.g., the "Expense rules" section heading)?

A) Include all text from "Expense rules" heading before FIN-001  
B) Start each rule's text immediately after its own heading  
C) Include the section heading in FIN-001's text only  
D) Other (please describe)

**Recommended:** B - Each rule's text should start right after its heading and end at the next rule heading (or end of document). This keeps rules independent and avoids duplicating section headings.

[Answer]:B


---

## Question 2: Score range handling
When converting Chroma's cosine distance to a score (1 - distance), should we clamp negative values to 0?

A) Yes, clamp to [0, 1] range (handle edge cases)  
B) No, trust that Chroma always returns [0, 1] distances  
C) Raise an error if score goes outside [0, 1]  
D) Other (please describe)

**Recommended:** A - Better to handle edge cases defensively. Cosine distance should be [0, 2] theoretically, so score = 1 - distance could be negative, which we should clamp to 0.

[Answer]:A

---

## Question 3: Rule ID extraction order
When finding rule IDs in Gemini's reply, if the same ID appears multiple times (e.g., "FIN-001 says X. Also see FIN-003 and FIN-001."), should we:

A) Keep only the first occurrence of each ID in the order they first appear  
B) Keep all occurrences including duplicates  
C) Sort them alphabetically  
D) Other (please describe)

**Recommended:** A - The requirement says "in the order the reply first names them", which means first occurrence only, preserving order of appearance.

[Answer]:A

---

## Question 4: Empty or whitespace rule text
If a rule heading exists but has no text before the next heading (edge case), should we:

A) Include it with empty text field  
B) Skip it entirely  
C) Raise an error  
D) Other (please describe)

**Recommended:** A - The handbook shouldn't have empty rules, but if it does, include them with empty text so the count matches the number of headings. The tests expect exactly 12 rules.

[Answer]:A

---

## Question 5: Passage fields in search results
The test checks for `{"rule_id", "title", "text", "source", "score"}`. Should we include any other metadata fields?

A) Only these five fields  
B) Include all metadata Chroma returns  
C) Add a `full_content` field too  
D) Other (please describe)

**Recommended:** A - Return exactly what's needed: the five fields the test checks for and that handler.py uses. This keeps the interface clean.

[Answer]:A

---

## Question 6: Case sensitivity for rule ID matching
When matching rule IDs in the reply text (e.g., "fin-001" vs "FIN-001"), should matching be:

A) Case-sensitive (only "FIN-001" matches)  
B) Case-insensitive (both "FIN-001" and "fin-001" match)  
C) Other (please describe)

**Recommended:** A - Rule IDs in the handbook are uppercase (FIN-001), and Gemini should cite them correctly. The RULE_ID pattern in handbook_search.py requires uppercase letters, so we should match exactly.

[Answer]:A

---

## Assumptions
1. The saved handbook in `handbook/finance-policy.md` has exactly 12 rules as the test expects.
2. Each rule heading follows the pattern `### **RULE-ID Title**` or `### RULE-ID Title` after cleaning.
3. Chroma's query() method returns results with 'distances' in the same order as 'documents' and 'metadatas'.
4. The RULE_ID_PATTERN regex correctly matches all rule headings in the cleaned handbook.
5. Gemini will typically cite rules using the exact format (e.g., "FIN-001") we see in the handbook.
