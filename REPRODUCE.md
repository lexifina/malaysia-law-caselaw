# How this repository was made

Built by Lexifina's mycaselaw scripts: fetch.py pages through the e-Judgment portal's own search service (the list its SearchPage shows, 20 per page), downloads each listed grounds-of-judgment PDF from the Judiciary's e-Filing document viewer at a paced rate and keeps its text layer (pdftotext; the PDF is not kept); build.py writes one file and one commit per judgment in decision-date order and leaves out protected matters. To check a judgment, open the document in its `url`.
