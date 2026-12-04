# mini_search_engine
A browser-based mini search engine that indexes text notes, ranks matches with TF-IDF, and shows highlighted previews.
# Mini Search Engine

## Overview

**Event:** FAST Batch Entrance Hackathon, Medhavi Skills University - Problem Statement 1  
**Built by:** [Sanmeet], Group A: Pixel Pioneers  
**Tech:** Single-file HTML, CSS, and vanilla JavaScript. No frameworks or installation required.]

Mini Search Engine searches a folder of text notes. Users can choose a folder containing `.txt` or `.md` files, or load sample notes, then search for a word or phrase. Results are ranked by relevance and include a score and highlighted preview.

## Live Demo

https://sanmeetmugeri543-wq.github.io/mini_search_engine/search_final.html

## Features

- Choose a folder of `.txt` and `.md` files.
- Load sample notes.
- Search for words or phrases.
- Rank matching files by TF-IDF relevance.
- Double the score for an exact phrase match.
- Show a short highlighted preview around the first match.
- Skip empty, corrupted, unreadable, and whitespace-only files safely.
- Show clear messages for invalid or empty searches.

## How It Works

1. **Tokenize:** Convert text to lowercase and split it into words while ignoring punctuation.
2. **Count:** Count how often each word appears in every file.
3. **Inverted index:** Store each word with its files and counts: `word -> {file: count}`. Searches use this index instead of scanning all files again.
4. **Rank with TF-IDF:** For every query word:

   ```text
   score += (1 + ln(tf)) * ln(1 + N/df)
   ```

   An exact phrase match doubles the file score. Ties are sorted alphabetically.

5. **Preview:** Take about 60 characters before and after the first match, collapse extra whitespace, add `...` at cut ends, and highlight matches.
6. **Safe reading:** Skip empty, whitespace-only, binary/corrupted files with null bytes, and unreadable files. Non-UTF-8 files use a fallback decoder.

## How to Run

1. Open the [live demo]([your GitHub Pages link]), or download `index.html` and double-click it.
2. Click **Choose folder** or **Use sample notes**.
3. Type a word or phrase and press Enter.

## Error Handling

The project shows a clear message and does not crash for:

- Empty query
- Punctuation-only query
- No matching files
- No folder loaded
- Folder with no usable files
- Empty or whitespace-only file
- Corrupted or binary file
- Unreadable file

## Test Cases

- `python`
- `inverted index` (phrase search)
- `zzzz` (no match)
- Empty query
- `!!!` (punctuation-only query)
- Empty file
- Corrupted file
- Folder with no `.txt` files

## Limitations

- No stemming, so `run` and `running` are treated differently.
- No typo tolerance.
- The index is rebuilt on every page load.
- Uses TF-IDF only; it does not use semantic search.

## Future Improvements

- Add stemming.
- Add a “Why this rank?” view.
- Save the index between sessions.
- Support more file types.
- the use-case of RAG and FAST API
