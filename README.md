# Malaysia: case law

Part of lexifina/global-law. Judgments of the Malaysian courts (Federal Court, Court of Appeal, High Courts and
subordinate courts) as the Judiciary publishes them on its e-Judgment portal (https://ejudgment.kehakiman.gov.my):
one file per judgment, `<court>/<year>/<case-number>.md`, one commit per judgment dated noon Asia/Kuala_Lumpur on
the day of the decision, authored by the court. Each file opens with the case number, court, dates, judge,
parties and catchwords the portal lists, then the text of the grounds of judgment from the PDF's own text layer
(no OCR; a PDF without one is listed in `data/held.csv`).

Judgments now held: 84.

Protected cases are not included (`data/excluded.csv`): family, divorce, marriage, custody, maintenance, adoption
and guardianship matters; cases about children; sexual offences; and domestic violence, judged from the case
number, catchwords, parties and the first pages of the text.

This repository is private. The judgments are reproduced from the Judiciary of Malaysia's public portal with that
attribution; the Judiciary does not endorse this repository.
