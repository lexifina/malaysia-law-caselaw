# Malaysia: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Malaysia's case law, which global-law reads at `malaysia/national/caselaw/`.

Grounds of judgment of the Malaysian courts (Federal Court, Court of Appeal, High Courts, Sessions Courts and Magistrates' Courts) as the Judiciary of Malaysia publishes them on its e-Judgment portal, <https://ejudgment.kehakiman.gov.my>. One file and one commit per published judgment, in the order the cases were decided, each commit dated noon (Kuala Lumpur) on the day of the decision and credited to the court. Layout: `<court>/<year>/<case-number>.md`, each with YAML front matter (court, date, number, url, source, decided, grounds_dated, judge, coram, parties, keywords, date_basis).

The text is read from the PDF's own text layer (no OCR) and its wording is not changed; only the filing system's page stamps (serial number and verification note) are left out. Where the portal lists no decision date, the file is dated by the date of the grounds of judgment; `date_basis` says which.

Left out: protected matters (children, family and matrimonial matters, sexual offences, Syariah matters, mental health, asylum), judged from the case number, parties, keywords and the opening of the judgment and listed without text in the builder's records only; judgments whose text prints a full identity card number (held until a decision on personal ID numbers); PDFs without a text layer (scans).

Currently: 10,518 judgments from 2011-12-05 to 2026-12-04 (31.0% of the 33,958 judgments the portal lists); 13,123 held back as protected; 9,602 scans without a text layer.

| Court | Judgments here |
|---|---:|
| Federal Court of Malaysia | 274 |
| Court of Appeal of Malaysia | 1,601 |
| High Court | 6,867 |
| Sessions Court | 843 |
| Magistrates' Court | 933 |
