# IBD-Control Questionnaire

Static questionnaire site generated from `questionnaire-spec-template.xlsx`.

## Files

- `index.html`: single-page questionnaire with embedded scoring and PDF generation.
- `styles.css`: responsive clinical styling for the questionnaire, including neutral black colour coding.
- `questionnaire-spec-template.xlsx`: source workbook used for the generated content.

## Workbook Assumptions

- The `Responses` sheet is the source of truth for all scores and colours.
- `black` is treated as a valid neutral colour for non-scored response options.
- Blank `required` values are treated as required unless explicitly set to `no`.
- Questions with zero points for every response do not affect the summary score.
- Scored question IDs: q1, q2, q4, q5, q6, q7, q8, q9.
- Non-scored question IDs: q3, q10, q11, q12, q13.
- The PDF filename is `IBD-Control-8-Summary.pdf`.

## Local Preview

Open `index.html` directly in a browser, or serve the folder with any static file server. The site has no build step and is suitable for GitHub Pages.
