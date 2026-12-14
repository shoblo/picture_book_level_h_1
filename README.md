# Picture books 9th part 1

An interactive English picture-book website for young readers: 20 RAZ Level H books, from
*A Desert Counting Book* to *Legs, Wings, Fins, and Flippers*. Tap a book, read along with
large text, and tap the picture or the speaker to hear each page. Every picture is a new,
original animated drawing.

The shelf shows **two books a day** (the rotation started on 13 December 2026). Every book
appears once before any comes back, and no book shows on two days in a row.
Add `?all` to the address to see every book.

## Folders

- `index.html`, `books/` — the website (each book: `cover.svg`, `pictures.js`, MP3s).
- `drawing-scripts/` — the Python scripts that draw the pictures (`make9_*.py`), prepare the
  audio (`site-tools/audio9.py`), build `index.html` (`site-tools/build_index9.py`), check the
  clips (`check9.py`) and test the site (`test9.py`, `sim9.py`).

## Publishing

The site is served by GitHub Pages from the repository root: Settings → Pages → Branch `main`,
folder `/ (root)`. The `.nojekyll` file makes Pages serve the files as they are.
