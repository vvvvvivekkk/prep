# SmartNotes — lecture summarisation and flashcards

**Repo:** [vvvvvivekkk/smart_notes](https://github.com/vvvvvivekkk/smart_notes) · **Last commit:** Feb 2026 · **Tier:** Solid NLP app

## Intro
A Flask web app that turns pasted text or TXT/PDF/DOCX uploads into summaries, key sentences, keywords, flashcards and a word cloud, processed in memory with no file storage.

## Stack and modules
Flask, spaCy, NLTK, HuggingFace Transformers (BART). `utils/text_cleaner.py` → `extractive.py` (custom TextRank) and `abstractive.py` (BART) with short/medium/detailed lengths → `importance.py` labels sentences Very Important / Key Concept / Supporting → `keyword_extractor.py` → `flashcards.py` → `wordcloud_generator.py` → `exporters.py`. `docs/MODELS_AND_LIBRARIES.md` explains choices.

## Strengths / limitations
Combines classic NLP (TextRank) with transformers and explains both. BART has a ~1,024-token input limit, so long lectures need chunking; no summary-quality evaluation (ROUGE).

## Real brief
"Built a Flask app that generates extractive (TextRank) and abstractive (BART) summaries, sentence-importance labels, keywords and flashcards from lecture notes, fully in memory."
