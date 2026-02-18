# Page type: page-question-type-multianswer
## 1. Basic Structure (Syntax Core)

Every gap within a question text is defined by curly braces `{}`. The content follows this schema:

Include distraction (incorrect answer) options wherever possible.

`{WEIGHT:TYPE:ANSWER_OPTIONS}`

* **WEIGHT:** An integer (e.g., `1`, `2`, `5`) that determines how many points this gap is worth relative to the rest of the question. If the number is omitted (e.g., `{:...`), the default value is `1`.
* **TYPE:** A predefined code (must be in UPPERCASE) that determines the input method (dropdown, text field, radio buttons).
* **ANSWER_OPTIONS:** The list of answers, separated by a tilde `~`. The correct answer is marked with an equal sign `=` or `%100%`.

* **MARKS:** For an option to be considered correct it must include a percentag indicator. For example syntax where One two and three are correct but four and five are not correct  would be  
{:MULTIRESPONSE_V:%33.33%One~%33.33%Two~%33.33%Three~%-50%Four~%-50%Five}

---

## 2. Available Question Types

| Code | Type | Description |
| --- | --- | --- |
| **SHORTANSWER** (SA / MW) | Short Answer | Single-line text field. Case-insensitive. |
| **SHORTANSWER_C** (SAC / MWC) | Short Answer (Case) | Single-line text field. Case **must** match exactly. |
| **MULTICHOICE** (MC) | Multiple Choice | Dropdown menu within the text flow. |
| **MULTICHOICE_V** (MCV) | Multiple Choice (V) | Radio buttons in a vertical list. |
| **MULTICHOICE_H** (MCH) | Multiple Choice (H) | Radio buttons in a horizontal row. |
| **MULTIRESPONSE** (MR) | Multi-Response | Checkboxes (multiple answers possible), vertical. |
| **MULTIRESPONSE_H** (MRH) | Multi-Response (H) | Checkboxes, horizontal. |
| **NUMERICAL** (NM) | Numerical | Text field for numbers; allows defining tolerance ranges. |

### Randomizing Order (Shuffling)

By appending an **S** to the Multiple Choice types (e.g., `MCS`, `MCVS`, `MCHS`, `MRS`), the order of the answer options will be randomized for each student.

---

## 3. Evaluation and Answer Syntax

Within the answer options, points and feedback can be controlled as follows:

* **Correct:** `=` or `%100%` before the answer.
* **Partially Correct:** `%50%` (or any other value between 1 and 99).
* **Incorrect / Penalty:** `%0%` or negative values like `%-100%` (useful for "all-or-nothing" scenarios).
* **Feedback:** A `#` after the answer introduces the comment shown to the student after evaluation.
* **Wildcard:** An asterisk `*` in short answer types catches all other entries (should be the last option).

**Short Answer Example:**
`{1:SA:=London#Correct!~%50%Paris#Wrong city, but in Europe~*#Incorrect.}`

---

## 4. Numerical Questions (Special Case)

For `NUMERICAL` questions, the error tolerance is appended to the number using a colon `:`.

**Syntax:** `VALUE:TOLERANCE`
`{2:NUMERICAL:=23.8:0.1}`

* Accepts values from **23.7** to **23.9**.
* **Note:** In Moodle Cloze, only the `Value:Tolerance` notation works (not `Value..Value`).

---

## 5. Advanced Formatting (HTML, LaTeX, Images)

### Table Layout

Cloze codes can be placed inside HTML tables to create structured assessments:

```html

  Question A{1:MC:=Answer 1~Answer 2}
  Question B{1:SA:=Solution}


```

### LaTeX in Cloze

Mathematical formulas work in radio button and checkbox types (MCV, MCH, MR). LaTeX is **not** possible in dropdown menus (MC).

* **Important:** Curly braces within LaTeX code must be escaped:
* `{` becomes `{`
* `}` becomes `}`


* Example: `{1:MCV:= \( x^{2} \) ~ \( y^{2} \)}`

### Images in Options

Images can be embedded via `` tags in MCV, MCH, MR, or MRH. The URL must be absolute.

* Example: `{1:MCV:=~}`

---

## 6. Escaping Special Characters

If an answer itself contains one of the Cloze control characters, it must be preceded by a backslash `\`:

* `~` -> `\~`
* `#` -> `\#`
* `{` or `}` -> `\{` or `\}`
* `=` -> `\=`
* Quotation marks `"` should be written as `&quot;` in HTML mode.

---

## 7. Master Example for Copy & Paste

This text contains all essential features and serves as a template:

```text
Here is a gap-fill text for students:

1. Capitals (Dropdown): Berlin is the capital of {1:MC:=Germany#Correct~France~Italy}.

2. Mathematics (Numerical): What is 10 divided by 3? {2:NUMERICAL:=3.33:0.01#Well calculated!}.

3. Programming (Short Answer, Case Sensitive): Which keyword introduces a class in Java? {1:SAC:=class#Correct~=public class#Also acceptable}.

4. Geography (Horizontal Radio Buttons): Which continent is the largest?
{1:MCH:=Asia#True~Africa~Europe~Australia}

5. Feedback for incorrect entries: What is the color of lemons?
{1:SA:=yellow#Correct!~*#Lemons are usually yellow.}