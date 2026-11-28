# Smart Docs: decorators, Decorator, Factory, Adapter (Lab 12, Python part)

A small tool that reads the text out of documents: plain text files and scanned images, which go
through OCR (**Tesseract**). OCR is slow, so we want to measure it and cache the result, without
touching the classes that do the reading.

| Part | What you build | Pattern |
|---|---|---|
| 1 | `@timed`, `@retry(...)` in `smart_docs/decorators.py` | Python function decorators |
| 2 | `TesseractAdapter.extract_text` in `smart_docs/ocr.py` | **Adapter** |
| 3 | `DocumentDecorator`, `TimedDocument`, `SqliteCache`, `CachedDocument` in `smart_docs/document.py` | **Decorator** |
| 4 | `DocumentFactory` in `smart_docs/factory.py` | **Factory** (with a registry) |

Every function you need to write raises `NotImplementedError`, and the tests in `tests/` say exactly
what is expected. **The lab is done when `pytest` is green locally and in GitHub Actions.**

## Getting started

1. Click **Use this template → Create a new repository** (public, your own account).
2. Run the tests. Tesseract is already installed in the Docker image:

```bash
docker compose run --rm test                     # all tests, Tesseract included
docker compose run --rm app samples/hello.png    # OCR a file; run it twice to see the cache
```

Without Docker: `python -m venv .venv`, activate it, `pip install -r requirements-dev.txt`,
install Tesseract (`brew install tesseract tesseract-lang` on macOS,
`sudo apt install tesseract-ocr tesseract-ocr-ukr` on Ubuntu, the UB Mannheim installer on Windows)
and run `pytest`. Without Tesseract the OCR test is skipped, the others still run.

## Part 1. Function decorators

1. Read how `@` works: `@timed def f(): ...` is the same as `f = timed(f)`.
2. `@timed` returns the result of the function and stores the duration of the last call in
   `wrapper.last_duration`. Use `functools.wraps`: why do the tests check `__name__` and `__doc__`?
3. `@retry(times=3, exceptions=(ConnectionError,), delay=0)` calls the function again while it raises
   one of `exceptions`, then re-raises the last one. Other exceptions are not retried. Why is
   `retry` a function that *returns* a decorator?
4. Ask a language model to write `@retry` for you and compare it with yours. What did it get wrong
   or overcomplicate?
5. **Authentication vs authorisation:** what is the difference, and why are both usually written
   as decorators in web frameworks (`@login_required`, `@permission_required`)?

## Part 2. Adapter: Tesseract behind our interface

The rest of the code only knows `OcrEngine.extract_text(path) -> str`. `pytesseract` has a different
interface: it wants a Pillow `Image` and a language string,
`pytesseract.image_to_string(image, lang="eng+ukr")`. Write `TesseractAdapter.extract_text` that
opens the file with Pillow, calls Tesseract and returns the stripped text.

Questions: what would have to change if we replaced Tesseract with Google Cloud Vision or Amazon
Textract? Why do the unit tests use a `FakeOcr` instead of Tesseract?

## Part 3. Decorator: timing and an SQLite cache

```python
doc = CachedDocument(TimedDocument(ImageDocument("scan.png", TesseractAdapter())), SqliteCache("cache.sqlite3"))
doc.parse()   # slow: OCR runs, the text is stored
doc.parse()   # fast: the text comes from SQLite, doc.hit is True
```

* `DocumentDecorator` wraps a `Document` and forwards `key` and `parse()` to it.
* `TimedDocument.parse()` measures the call and keeps it in `last_duration`.
* `SqliteCache(path)` keeps `key → text` in a table (`":memory:"` by default); `get`, `put`, `close`.
* `CachedDocument.parse()` looks in the cache by `key` first and parses only on a miss; `hit` says
  which one happened. The `key` of a file contains its modification time, so an edited file is
  read again.

Questions: compare Part 1 and Part 3. Both are called "decorator": what is the same, and what is
different? Why does the order matter in `CachedDocument(TimedDocument(...))` vs
`TimedDocument(CachedDocument(...))`?

## Part 4. Factory

`DocumentFactory(ocr).create(path)` returns a `TextDocument` for `.txt`/`.md` and an `ImageDocument`
for `.png`, `.jpg`, `.jpeg`, `.tif`, `.tiff` (case does not matter), and raises `ValueError` for
anything else. New formats are added with `register(".csv", CsvDocument)`, **not** by editing an
`if/elif` chain. Which SOLID principle does the registry follow?

## What to submit

The link to your repository goes into Moodle together with the Java project (`ooad-flower-store`).
The last commit before the deadline is graded:

* all the tests pass in **GitHub Actions** (green check), including the Tesseract test;
* you did not change the given tests (you may add your own);
* `ANSWERS.md` with short answers to the questions above.
