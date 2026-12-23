# Turkish Earthquake Tweets — Intent and Entity Annotations

Annotations for tweets posted after the 6 February 2023 Kahramanmaraş earthquakes. Tweet texts are **not** redistributed. Each record points to a tweet in the public source dataset: [6 February Maraş Earthquake Turkish Tweets (Kaggle)](https://www.kaggle.com/datasets/aliburakcan/6-february-maras-earthquake-turkish-tweets)

## Files

- `llm_labels.jsonl` — Gemini 2.5 Flash labels (temperature 0) for 29,133 actionable tweets
- `human_labels.jsonl` — human labels for 567 test tweets. The original test set had 637 tweets; tweets overlapping with the training data (exact duplicates and shared addresses, phone numbers or person names) were removed, leaving 518. 50 additional tweets from the source dataset that do not appear in the training data were then annotated and added, giving 568, and one of these could not be located in the source dataset. Each tweet was labelled independently by two annotators (four annotators in total); disagreements were resolved by a third annotator and the final label is the majority vote.

## Record format

- `source_id` — `<source file>:<row>`; row = 0-based index when the file is read with `pandas.read_csv` (header excluded)
- `date` — tweet timestamp from the source file
- `text_hash` — SHA-1 of the tweet text after Unicode repair (ftfy), NFC normalisation and whitespace collapsing; use it to verify that you located the right tweet
- `main_intent`, `secondary_intent` — one of: Damage Report, Help Offer, Help Request, Official Announcement, Situational Update, Other; `secondary_intent` is null when absent
- `entities` — list of {type, spans, found_in_raw, text}; types: Address, Equipment, Location, Organization, Person, Phone, Resource. `spans` are character offsets [start, end) into the source `rawContent`. Entities were annotated on the normalised text, so a few cannot be located in the raw text (`found_in_raw: false`, empty `spans`). For privacy, `Person`, `Phone` and `Address` entities carry no `text`, only their type and spans.
- human labels only: `actionable` (true/false), `annotators` (2), `adjudicated` (true if a third annotator decided), `primary_agreement` (true if both annotators chose the same main intent)

## Inter-annotator agreement (before adjudication)

Agreement was computed on the original annotated set of 637 tweets, before overlapping tweets were removed and the 50 additional tweets were added. Agreement on the 453 tweets labelled actionable:

| Task | Cohen's κ |
| :---- | :---- |
| Main intent | 0.776 |
| Secondary intent | 0.602 |
| Entities (token-level BIO) | 0.929 (span F1 = 0.909) |

Agreement on the actionable label itself was computed on all 637 tweets: Cohen's κ = 0.421.
`human_labels.jsonl` contains all released tweets; use `actionable: true` to select the 447 actionable ones.
