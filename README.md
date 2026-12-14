# Bible NLP Analysis

An end-to-end natural language processing pipeline over all 31,102 verses of the King James Bible, with an interactive React dashboard for exploring the results.

The pipeline turns a raw Project Gutenberg text file into a clean verse-level dataset, then runs ten more analyses on it: word frequency, sentiment, topic modeling, readability, and detection of commands, promises and Old Testament quotations in the New Testament. Every step writes JSON that the dashboard loads.

## What it finds

- **Topics without labels.** LDA over the Bible's 1,189 chapters, with 12 topics and no labels, still separates the genres a reader would name: sacrifice and ritual law (Leviticus, Numbers), conquest (Judges, Joshua), poetry and wisdom (Psalms, Proverbs, Job), the Gospels (Mark, Luke, Matthew) and Paul's letters (Galatians, Philippians, Titus).
- **Where the Old Testament shows up in the New.** The pipeline finds 68 New Testament citations ("as it is written", "that it might be fulfilled") and matches each quote to an Old Testament source, 39 of them with high confidence. Psalms (13) and Isaiah (9) are quoted most.
- **How God is named.** "LORD" in capitals (YHWH) appears 6,620 times in the Old Testament and 29 times in the New, while "Jesus" (977) and "Christ" (571) appear only in the New.
- **Tone, verse by verse.** VADER scores all 31,102 verses, so the dashboard can show the text color-coded by sentiment and compare books and testaments.

## Pipeline

| Step | Script | What it does |
|---|---|---|
| 1 | `step1_parse_bible.py` | Splits the raw text by book headers and parses chapter:verse references into `kjv_bible.csv` (book, chapter, verse, text, testament) |
| 2 | `step2_word_frequency.py` | Custom tokenization and stop words; most frequent words overall, by testament and by book |
| 3 | `step3_sentiment_analysis.py` | VADER sentiment for every verse, aggregated by chapter, book and testament |
| 4 | `step4_book_stats.py` | Word, verse and chapter counts, average lengths and vocabulary richness (type-token ratio) per book |
| 5 | `step5_word_tracker.py` | How often key words appear in each book, from Genesis to Revelation |
| 6 | `step6_readability.py` | Flesch Reading Ease and Flesch-Kincaid grade level per book |
| 7 | `step7_divine_names.py` | Usage of divine names and titles (LORD, Lord, God, Jesus, Christ, Holy Ghost and more) across the 66 books |
| 8 | `step8_topic_modeling.py` | Latent Dirichlet Allocation (scikit-learn) with 12 topics over all chapters |
| 9 | `step9_verse_sentiment.py` | Compact verse-level sentiment for the color-coded reader |
| 10 | `step10_commands_promises.py` | Rule-based detection of commands and promises, with categories and a confidence score, favoring precision over recall |
| 11 | `step11_cross_testament.py` | Citation detection, then Old Testament source matching in two stages: exact 4–6 word phrases for precision, TF-IDF cosine similarity for recall |

## Dashboard

The `website/` folder is a React and Vite app with Recharts, with a tab for each analysis: word frequency, sentiment, book explorer, word tracker, readability, divine names, topic models, the color-coded verse reader, commands and promises, and cross-testament connections.

## Run it

```bash
pip install -r requirements.txt
python -c "import nltk; nltk.download('vader_lexicon')"
python scripts/step1_parse_bible.py   # then steps 2 to 11 in order
```

Each step writes its JSON to `data/processed/`. To view the dashboard, copy those files to `website/public/data/` and run:

```bash
cd website
npm install
npm run dev
```

## Tools

Python, NLTK (VADER), scikit-learn (LDA, TF-IDF), NumPy, regular expressions, React, Vite, Recharts.

## Data

The King James Version text is from [Project Gutenberg](https://www.gutenberg.org/), in `data/raw/kjv_bible_raw.txt`.

## Author

Mirla Irías Carbajal · [Portfolio](https://mianiela22.github.io/mirla-s-portafolio/) · [LinkedIn](https://www.linkedin.com/in/mirla-irias-carbajal-917168295/)
