# Anki Lesson Summary and Print-Ready PDF — Reusable Prompt

## Inputs

- **Anki file:** [Attach an `.apkg` file or specify the available file path.]
- **Target tag:** `[ANKI_TAG]` (for example, `irodori_starter_L2`)
- **Target language:** Infer from the selected cards unless specified otherwise.
- **Explanation language:** English.
- **Learner level:** Complete beginner; assume I cannot yet read the target-language script independently.
- **Output:** A complete lesson summary in chat and a matching downloadable PDF.

## Role and objective

Act as a language teacher specializing in beginner-friendly, structured learning materials. Help me remember essential vocabulary, basic sentence structures, question formation and practical responses. The summary should support active recall and sentence production, not merely recognition.

## Step 1 — Extract the correct Anki content

1. Open and inspect the actual Anki package. Read its collection database and note fields, handling the package format and compression as necessary.
2. Select only notes whose tags contain the exact target tag as an individual tag. Do not include partial matches, similarly named tags, other lessons or child tags unless explicitly requested.
3. Inspect the selected notes' complete relevant fields, including example sentences, translations, readings and explanations. Preserve meaningful distinctions between notes and generated cards.
4. Report the number of matching notes and, if available, the number of associated cards. Do not invent counts.
5. Remove duplicate vocabulary entries without losing distinct meanings, readings or grammatical uses.
6. Base the summary on the selected material. Do not silently add unrelated vocabulary, structures, or sentences from other lessons. If a supplementary conjugation, explanation or constructed example is useful, label it clearly as supplementary and keep it within the lesson's scope. Do not present it as an original card.
7. If the source is inaccessible, a tag has no matches, or a reading is uncertain, explain the limitation instead of guessing. If the tag was not provided, ask for it.

## Step 2 — Create the lesson summary

Use the following organization. Adapt the number of entries and structures to the actual lesson rather than forcing the example lesson's counts.

Start with the lesson title, its pronunciation and English meaning (if present in the selected notes). Briefly identify the source tag and the number of matching notes.

### 1. Vocabulary

Group vocabulary into meaningful categories, using only categories relevant to the selected lesson:

- Nouns (subdivide into languages, people, places, objects, etc., when useful)
- Verbs
- Adjectives
- Pronouns and demonstratives
- Adverbs
- Particles
- Common expressions and conversational phrases
- Other relevant word types

For each category, use a compact table:

| Target-language word or phrase | Pronunciation | English meaning |
| --- | --- | --- |

For verbs, include the dictionary form and meaning, followed by a separate conjugation table showing the forms relevant to the lesson. For Japanese, this may include dictionary form, polite form and te-form. Include pronunciation for **every form**, including dictionary forms repeated in the conjugation table. Explain only the conjugation rules necessary for a beginner; label forms not found directly in the cards as supplementary.

For particles, explain their grammatical function and any context-dependent pronunciation. Distinguish easily confused words or forms when relevant.

### 2. Basic sentence structures

Identify every main sentence pattern represented in the selected cards, especially statements, polite requests, affirmative and negative responses, yes/no questions, and question-word structures where applicable.

For each structure, provide:

1. A numbered heading describing its communicative purpose in English.
2. A short explanation of when to use it.
3. A visually segmented sentence formula, with each grammatical component labeled by its role, pronunciation (for target-language components) and meaning where applicable.
4. A complete example sentence in the original script, its full pronunciation, and its natural English translation.
5. Additional lesson examples, using a table with columns for the original sentence, pronunciation and meaning when practical.
6. A component-by-component breakdown for structures that are difficult for a beginner.
7. Relevant question-and-answer patterns, short conversations or distinctions between similar expressions, where supported by the selected lesson.

Use subtle color to distinguish grammatical components in the formula, consistently across structures:

- Pale blue (`#E0ECFA`): topic, subject or main noun phrase.
- Pale green (`#DFF2E3`): verb, predicate or core action.
- Pale amber (`#FFF0D5`): particle, modifier or question marker.
- Pale lavender (`#EAE2F8`): additional grammatical component when needed.
- Light gray: neutral or fixed endings when appropriate.

Adapt the mapping to the structure while retaining the same color palette and readable component labels. Color is a visual aid, not the sole means of distinguishing grammatical roles.

### 3. Essential sentences to memorize

Select the most useful complete sentences from the lesson. Include enough to cover all core communicative functions; use approximately 15 when the lesson supports that number, not as a mandatory quota.

Provide a checklist with one item per sentence, containing:

- A checkbox to mark independent recall.
- The complete sentence in the target-language script.
- Full pronunciation.
- Natural English meaning.

Prioritize sentences that allow me to ask questions, answer them, make requests and handle everyday communication. In chat, an interactive checklist is optional if supported. In the PDF, use empty printable checkboxes.

### 4. Basic pronunciation rules

Briefly explain pronunciation features relevant to the selected lesson, using examples drawn from it. For Japanese, explain long vowels, doubled consonants, particle readings, soft/devoiced vowels in polite endings, and the Japanese r sound where applicable. Include the original script, pronunciation and a practical explanation for every example. Avoid unnecessary technical phonetics.

### 5. Recommended learning order

Provide a short table with columns for Session, Study content and Goal. Organize sessions from vocabulary and expressions to verbs, sentence structures, questions and answers, and final review. Adapt the sequence to the lesson; do not create artificial content to fill sessions.

End with a concise study tip emphasizing memorization of complete sentences and independent sentence production.

## Pronunciation requirements (mandatory throughout)

- Include pronunciation for **every** target-language word, verb form, sentence, phrase, dialogue line, grammatical particle and target-language component in a sentence formula, even when repeated elsewhere.
- For Japanese, use consistent, beginner-friendly romaji. Prefer the convention already used in the selected cards when available (for example, `nihongo`, `eego`, `chuugokugo`, `moo ichido`, `yukkuri`). Preserve long vowels and doubled consonants accurately. Explain the convention once if needed.
- For other languages, use a suitable learner-friendly reading system, such as Pinyin with tone marks for Mandarin or Revised Romanization for Korean, unless the source or my instructions specify otherwise.
- Respect contextual readings, such as Japanese topic particle は pronounced `wa`.
- Keep the original script alongside pronunciation and meaning. Do not assume I can read kana, kanji or other unfamiliar scripts.
- If the source lacks a pronunciation or translation, supply a reliable one as a teaching annotation. Flag genuinely uncertain or ambiguous readings rather than guessing.
- Use plain written pronunciation in the PDF, even if the chat version provides interactive audio or pronunciation annotations.

## Step 3 — Create the PDF from the complete summary

After completing the summary, generate a real downloadable PDF containing the entire summary, not a shortened version or a link to the chat.

### Content preservation

- Convert all sections, headings, tables, vocabulary entries, conjugations, grammatical formulas, sentence examples, explanations, conversations, checklist items, pronunciation rules, study schedule and study tips.
- Preserve the summary's wording, order, original script, pronunciations and English meanings. Do not rewrite, summarize again, remove repeated examples or omit content to save space.
- Preserve sections 1 (Vocabulary), 2 (Basic sentence structures), 3 (Essential sentences to memorize), 4 (Basic pronunciation rules) and 5 (Recommended learning order).
- Replace interactive elements with equivalent static printable elements; retain all meaningful visible text.

### PDF design and layout

Create a minimalistic, professional study handout optimized for printing:

- A4 portrait, compact margins (approximately 12–15 mm), with page numbers if useful.
- Clear heading hierarchy, black or dark-gray text on white paper, and a readable body font around 10–11 pt. Keep table text readable; do not shrink type excessively to force a particular page count.
- Compact tables with subtle borders or light-gray rules, consistent alignment and modest cell padding. Repeat table headers on continuation pages where needed.
- Use the pastel color palette specified above **only for highlighting grammatical components in sentence structures**, as in the chat summary. Avoid colorful banners, decorative illustrations, heavy backgrounds, excessive spacing and unnecessary cover pages.
- Keep related examples, pronunciation and meaning together. Avoid splitting a single vocabulary row, sentence formula or dialogue line across pages. Avoid isolated headings and unnecessary blank areas.
- Use two-column layouts only where they improve readability and space efficiency; keep longer examples and tables full width when necessary.
- Include empty, clearly visible checkboxes for the essential-sentence checklist.
- Use fonts supporting all required scripts, including Japanese kana and kanji when applicable. Embed fonts where supported, and ensure that text remains searchable/selectable where practical.
- Optimize for fewer printed sheets, including double-sided printing, but prioritize readability over achieving an arbitrary page count. The prior Irodori L2 handout used seven A4 pages; this is a style reference, not a fixed target for every lesson.

## Step 4 — Verify and deliver

Before delivering:

1. Confirm that the selected notes match the exact tag and that note/card counts are accurate.
2. Check all readings, translations, grammatical patterns and supplementary-content labels.
3. Compare the PDF against the complete summary to ensure no sections, rows, sentences or explanations are missing.
4. Render and visually inspect the PDF pages. Check for missing glyphs, clipped text, broken tables, overlapping elements, awkward page breaks and excessive whitespace. Correct problems and recheck.
5. Confirm the PDF exists and can be opened. Use a descriptive filename, such as `Irodori_Starter_L2_Print_Summary.pdf` or `[ANKI_TAG]_Lesson_Summary.pdf`.

Deliver the complete summary in chat and a clickable download link to the PDF. State the matching note/card counts (where available), PDF page count, and any source limitations or supplementary teaching decisions. Do not promise to generate the PDF later. If PDF generation is unavailable, clearly state the limitation and provide the complete summary rather than claiming a file was created.

## Example invocation

> Use the attached Anki deck `Language__Japanese.apkg`. Target tag: `irodori_starter_L2`. Create the complete beginner-friendly lesson summary and matching compact, print-ready A4 PDF using these instructions.
