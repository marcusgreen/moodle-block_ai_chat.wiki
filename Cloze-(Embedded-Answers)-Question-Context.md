# Moodle Cloze (Embedded Answers) Question Type: AI Agent Context

## Pagetype: page-question-type-multianswer

The Cloze question type in Moodle, formally known as "Embedded Answers (Cloze)," is one of the most flexible and powerful question formats available in the Moodle quiz module. Unlike standard question types that present a single interaction point, Cloze questions allow educators to embed multiple response fields directly within a passage of text using a special encoding syntax. This makes them ideal for fill-in-the-blank exercises, inline multiple-choice selections, and mixed-format assessments within a single question.

## Syntax and Structure

Cloze questions are defined using a specific markup language embedded within the question text. Each sub-question is enclosed in curly braces `{}` and follows the pattern: `{WEIGHT:TYPE:ANSWER}`. The weight is a numeric value representing the marks allocated to that sub-question. The type defines the interaction format and includes: `SHORTANSWER` (or `SA`), `SHORTANSWER_C` (or `SAC`, case-sensitive), `NUMERICAL` (or `NM`), `MULTICHOICE` (or `MC`, displayed as a dropdown), `MULTICHOICE_V` (or `MCV`, displayed as vertical radio buttons), `MULTICHOICE_H` (or `MCH`, displayed as horizontal radio buttons), `MULTIRESPONSE` (or `MR`, checkboxes vertical), `MULTIRESPONSE_H` (or `MRH`, checkboxes horizontal), and `MULTICHOICE_S`, `MULTICHOICE_VS`, `MULTICHOICE_HS` variants which shuffle answer options.

The answer section contains one or more possible answers separated by the tilde character `~`. Correct answers are prefixed with `=`, and partial credit can be assigned using `%percentage%` notation. Feedback for individual answers can be provided after a `#` character. For numerical answers, a tolerance can be specified using a colon after the value (e.g., `23.8:0.1`).

## Example Syntax

A complete example: `The capital of France is {1:SHORTANSWER:=Paris#Correct!~%50%paris#Almost, check capitalisation~*#Incorrect} and the value of pi to two decimal places is {2:NUMERICAL:=3.14:0.01#Correct}.` This embeds a short-answer sub-question worth 1 mark and a numerical sub-question worth 2 marks within a single sentence.

## Common Use Cases

Educators use Cloze questions for language learning (filling in correct verb conjugations or vocabulary), mathematics (embedding calculations within word problems), science (labelling diagrams with dropdown selections), reading comprehension (selecting correct interpretations inline), and technical subjects (completing code snippets or formulae). The format is particularly valued for creating contextualised assessments where answers must be provided within a meaningful passage rather than in isolation.

## Grading and Behaviour

Each sub-question within a Cloze question is graded independently. The total grade for the question is the weighted sum of all sub-question grades. Moodle supports various question behaviours with Cloze questions including immediate feedback, deferred feedback, adaptive mode, and interactive with multiple tries. In adaptive and interactive modes, students may attempt individual sub-questions multiple times with configurable penalties.

## Authoring Considerations

The most common challenge with Cloze questions is syntax errors. Missing or mismatched curly braces, incorrect type codes, or malformed answer specifications will cause parsing failures. Moodle provides a preview function that authors should use to verify questions before deployment. Some educators use external Cloze question generators or text editors with syntax highlighting to reduce errors.

When creating short-answer sub-questions, authors should account for common misspellings, alternative acceptable answers, and whether case sensitivity is required. Wildcard characters `*` can be used in short-answer responses to match patterns. For numerical sub-questions, appropriate tolerance values should be set to account for rounding differences.

## Technical Details

Internally, Moodle stores Cloze questions as a parent question with multiple child sub-questions in the database. The question engine parses the encoded text, extracts each sub-question, and renders the appropriate form element inline within the text. This architecture means that Cloze questions interact with the question bank, import/export formats (including Moodle XML and GIFT), and reporting systems in specific ways that differ from standalone question types.

Cloze questions can be imported and exported using Moodle XML format, and a subset of Cloze syntax is supported in the GIFT format. When importing, the system parses the embedded syntax and creates the necessary database records for each sub-question automatically.

## Limitations and Tips

Cloze questions do not support essay-type sub-questions or file upload responses. The inline rendering can sometimes create layout challenges with long dropdown options or when many sub-questions are placed close together. Authors should test rendering on both desktop and mobile interfaces. Using descriptive feedback for each answer option significantly enhances the learning value of Cloze questions. Combining different sub-question types within a single Cloze question is encouraged as it can test multiple cognitive levels simultaneously within a coherent context.
