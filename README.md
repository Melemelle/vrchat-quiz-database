# VRChat Quiz
[Open Question studio](https://melemelle.github.io/vrchat-quiz-database/) · [Published bank](https://melemelle.github.io/vrchat-quiz-database/questions.json) · [Attribution and licence](LICENSE.md)

Use the editor to import, filter and change questions. Validate, export and [upload questions.json](https://github.com/Melemelle/vrchat-quiz-database/upload/main) under that exact name. Commit to main. Check the edition after Pages deploys. New instances download it automatically. The previous release remains available in Git history.

Schema 1 stores one array of questions ordered by the categories array, then easy, medium, hard. The 39 counts must match these consecutive blocks. The editor rebuilds the index and version automatically. Preserve stable IDs. Each record has id, category, difficulty, question, correct, incorrect (three strings) and source. Use plain text, up to 150 characters per question and 48 per answer. Keep at least 30 in each group. Credit every source and use only compatible content.

The editor is public. Edits are local until an authorised writer commits the file through GitHub. Never put credentials into this repository.