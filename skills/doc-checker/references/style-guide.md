# Docs writing style guide
 
This guide is applied by the doc-checker agent and by anyone writing or fixing docs. It covers wording only. Structure is covered by the Diátaxis type specs.
 
## How the agent applies this guide
 
- Check prose only. Ignore code blocks, inline code, URLs, and UI labels quoted exactly as they appear in the product.
- Judge each rule by its test. If a sentence clearly fails the test, report it. If you are unsure, do not report it.
- Report each finding as: rule ID, line, the exact text, and the corrected text.
- **Error** rules go into the doc's ticket. **Warning** rules are listed in the ticket as notes and never raise a ticket on their own.
- Report at most one finding per rule per sentence.
- When drafting a fix, the fixed text must break no error rules.
- Never change the meaning of a sentence to fix its style.
## Error rules
 
| ID | Rule | Test | Don't | Do |
|---|---|---|---|---|
| S1 | British spelling | Is any word spelt the US way? | color, organize, canceled | colour, organise, cancelled |
| S2 | Address the reader as "you" | Does the text use "we", "us" or "our" to mean the company? | We recommend you restart. | Restart the service. |
| S3 | Steps are imperative | Does a numbered step start with something other than a verb or a condition? | 4. The Save button should be selected. | 4. Select **Save**. |
| S4 | One action per step | Does a numbered step ask for more than one separate action? | 2. Open Settings and change the plan, then select Save. | 2. Open **Settings**. 3. Change the plan. 4. Select **Save**. |
| S5 | UI labels in bold, exactly as shown | Is a button, menu or field name not bold, or worded differently from the product? | Click the save button. | Select **Save**. |
| S6 | Product terms as listed | Does a product or feature name differ from the Terms list below? | | |
| S7 | Sentence-case headings | Is any word after the first capitalised without being a proper noun or product term? | Add a Credit Card | Add a credit card |
| S8 | No exclamation marks | Is there an exclamation mark in prose? | You're all set! | You're all set. |
| S9 | Code formatting for code | Is a command, file name, path, parameter or value not in code formatting? | Run vale sync. | Run `vale sync`. |
| S10 | No time-bound wording | Does the text use "new", "currently", "soon", "now" or "recently" about the product? | The new dashboard now shows cards. | The dashboard shows cards. |
| S11 | Descriptive link text | Is the link text "here", "this", "click here" or a bare URL? | Click [here](…) for setup. | See [Set up billing](…). |
| S12 | Avoided terms | Does the text use a word from the Avoid list below? | | |
 
## Warning rules
 
| ID | Rule | Test |
|---|---|---|
| W1 | Short sentences | Is the sentence over 25 words? |
| W2 | Present tense | Does the text use "will" for what the product does? ("The page will show" → "The page shows") |
| W3 | No minimising words | Does the text use "simply", "just", "easy", "easily" or "obviously"? |
| W4 | No Latin abbreviations | Does the text use "e.g.", "i.e." or "etc."? Use "for example", "that is" or "and so on". |
| W5 | Active voice | Is the sentence passive where the actor is known? ("The file is uploaded by the app" → "The app uploads the file") |
| W6 | Define jargon | Is a technical term used without explanation or a link, on its first use? |
| W7 | Short paragraphs | Is a paragraph longer than five sentences? |
 
## Terms
 
Use these exactly as written. Add product and feature names here.
 
| Use | Not |
|---|---|
| Diátaxis | Diataxis, diataxis |
| email | e-mail, Email (mid-sentence) |
| sign in | log in, login (as a verb) |
| select | click, tap, hit (for UI controls) |
| website | web site |
 
## Avoid
 
| Avoid | Use instead |
|---|---|
| please | (leave it out) |
| in order to | to |
| utilise | use |
| leverage | use |
| via | through, using |
| and/or | or, or both |
 