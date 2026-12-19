# Illustrated Lesson Publishing Standard

## Markdown chapter
- Store the complete chapter manuscript as the learner-facing source.
- Include the introduction, learning objectives, terminology, explanations, examples, practical exercises, assessments and instructional QA checklist.
- Keep navigation in the course index. Do not append an unfinished “Next chapter” teaser to the manuscript.

## Diagrams
- Store diagrams in `assets/images/` and use relative image paths.
- Prefer SVG for diagrams because the vector source remains crisp and editable.
- Give every image meaningful alternative text.
- Use only diagrams that support an explanation or workflow.

## Answer keys
- Keep detailed worked answers separate when a chapter has a substantive practical or knowledge assessment.
- Link from the learner manuscript to the matching answer key.
- Check all question numbering, answer mappings and explanations before publication.

## PDF editions
- Generate the PDF from the canonical Markdown source and its local illustrations.
- Keep the PDF content aligned with the manuscript.
- Inspect page breaks, diagrams, tables, typography and embedded fonts.
- Do not claim a PDF is remotely published unless the PDF binary is present on the target branch and has been read back.

## Publication truthfulness
Local files, generated PDFs and ZIP packages are not GitHub publications. Update the remote index and progress status only after a successful push and read-back check.
