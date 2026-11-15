# Turkish Earthquake Tweets — Intent and Entity Annotations

Annotations for tweets posted after the 6 February 2023 Kahramanmaraş earthquakes. Tweet texts are **not** redistributed. Each record points to a tweet in the public source dataset: \[KAGGLE LINK \+ VERSION\]

## Files

- `llm_labels.jsonl` — Gemini 2.5 Flash labels (temperature 0\) for 29,133 actionable tweets  
- `human_labels.jsonl` — human labels for 636 of the 637 test tweets (one tweet could not be located in the source dataset). Each tweet was labelled independently by two annotators (four annotators in total); disagreements were resolved by a third annotator and the final label is the majority vote.

## Record format

- `source_id` — `<source file>:<row>`; row \= 0-based index when the file is read with `pandas.read_csv` (header excluded)  
- `date` — tweet timestamp from the source file  
- `text_hash` — SHA-1 of the tweet text after Unicode repair (ftfy), NFC normalisation and whitespace collapsing; use it to verify that you located the right tweet  
- `main_intent`, `secondary_intent` — one of: Damage Report, Help Offer, Help Request, Official Announcement, Situational Update, Other; `secondary_intent` is null when absent  
- `entities` — list of {type, spans, found\_in\_raw, text}; types: Address, Equipment, Location, Organization, Person, Phone, Resource. `spans` are character offsets \[start, end) into the source `rawContent`. Entities were annotated on the normalised text, so a few cannot be located in the raw text (`found_in_raw: false`, empty `spans`). For privacy, `Person`, `Phone` and `Address` entities carry no `text`, only their type and spans.  
- human labels only: `actionable` (true/false), `annotators` (2), `adjudicated` (true if a third annotator decided), `primary_agreement` (true if both annotators chose the same main intent)

## Inter-annotator agreement (human set, before adjudication)

| Task | Cohen's κ |
| :---- | :---- |
| Main intent | 0.749 |
| Secondary intent | 0.592 |
| Actionable | 0.421 |
| Entities (token-level BIO) | 0.890 (span F1 \= 0.868) |

&nbsp;