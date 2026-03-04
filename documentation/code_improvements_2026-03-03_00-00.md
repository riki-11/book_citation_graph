## Overview

This change generalizes the `citation_extraction.ipynb` notebook so it can
run the full citation extraction pipeline for **any EPUB**, not just
*Thinking, Fast and Slow*.

- The notebook title is now neutral: it describes a generic “Book Citation
  Extraction Pipeline” and frames *Thinking, Fast and Slow* as the first
  example EPUB.
- Shared helpers encapsulate EPUB loading and chunking so behavior stays
  consistent across books.
- Checkpoints are organized **per book** using subdirectories under
  `checkpoints/`.
- A new section at the end of the notebook wires everything together into
  a simple, any-EPUB pipeline.

## New and updated helpers

### `load_epub`, `make_splitter`, and `chunk_epub`

These helpers live near the top of the notebook and centralize the logic
for loading and chunking EPUBs:

- **`load_epub(epub_path: str)`**:
  - Uses `UnstructuredEPubLoader(epub_path, mode="single")`.
  - Returns the loaded documents and `total_chars`.
  - Prints a summary like: “Loaded N document(s) — X characters total”.

- **`make_splitter(chunk_size: int = 2000, chunk_overlap: int = 200)`**:
  - Returns a `RecursiveCharacterTextSplitter` configured with the same
    separators and sizes that were previously inlined.

- **`chunk_epub(epub_path: str, chunk_size: int = 2000, chunk_overlap: int = 200)`**:
  - Calls `load_epub()` and `make_splitter()`.
  - Splits the EPUB into chunks and prints the same chunking summary as
    before.
  - Returns `(chunks, total_chars)`.

The original *Thinking, Fast and Slow* example now uses these helpers:

- `EPUB_PATH` still points to the TFS EPUB.
- The notebook calls `raw_docs, total_chars = load_epub(EPUB_PATH)`.
- Chunking uses `make_splitter(...)` so any future tweaks to chunking
  only need to be made in one place.

### `checkpoints_dir_for_epub`

A new helper derived from the plan:

- **`checkpoints_dir_for_epub(epub_path: str, base_dir: str = "checkpoints") -> Path`**:
  - Uses `Path(epub_path).stem` to get the filename without `.epub`.
  - Returns `base_dir / stem`, e.g.:
    - `epubs/My Book.epub` → `checkpoints/My Book/`.

This provides a consistent way to route checkpoints for each book into a
namespaced folder.

## `extract_citations()` behavior

The core `extract_citations()` function keeps its signature and main
behavior, but now works cleanly with per-book directories:

- It still accepts:
  - `start_chunk` (default `0`).
  - `end_chunk` (default `None`, resolved to the last chunk).
  - `checkpoint_every`.
  - `output_dir` (default `"checkpoints"`).
- Internally it:
  - Wraps `output_dir` in `Path(output_dir)`.
  - `mkdir(parents=True, exist_ok=True)` so nested directories are
    supported without breaking existing usage.
  - Writes checkpoints to `citations_{start_chunk}_{end_chunk}.json`
    under whatever directory you pass.

Because of this, you can:

- Keep using a flat directory: `output_dir="checkpoints"`.
- Or write into a book-specific directory:
  `output_dir=str(checkpoints_dir_for_epub(EPUB_PATH))`.

Existing notebooks and manual batch cells remain valid; they just get
smarter directory handling when you opt into the new helper.

## Generic EPUB pipeline section

A new section titled **“Generic EPUB Citation Extraction Pipeline”**
appears after the existing *Thinking, Fast and Slow* walkthrough. It
shows how to run the entire pipeline for any EPUB in a few cells, using
the shared functions.

The section follows this flow:

1. **Configure the target EPUB**

   ```python
   GENERIC_EPUB_PATH = "epubs/Your Other Book.epub"
   ```

   - You update this path to point to any `.epub` you want to analyze.

2. **Load and chunk using the shared helpers**

   ```python
   generic_chunks, generic_total_chars = chunk_epub(GENERIC_EPUB_PATH)
   print(f"📚 Generic EPUB total characters: {generic_total_chars:,}")
   print(f"✂️  Generic EPUB chunks: {len(generic_chunks)}")
   ```

3. **Run full-range extraction end-to-end**

   ```python
   generic_output_dir = checkpoints_dir_for_epub(GENERIC_EPUB_PATH)
   print(f"🗂️  Checkpoints directory for generic EPUB: {generic_output_dir}")

   generic_result = extract_citations(
       generic_chunks,
       start_chunk=0,
       end_chunk=None,  # process all chunks
       output_dir=str(generic_output_dir),
   )

   print("\n✅ Generic EPUB extraction complete.")
   print("Total citations extracted:", generic_result["total_extracted"])
   ```

   - `start_chunk` is fixed at `0`.
   - `end_chunk=None` lets `extract_citations()` automatically select the
     last chunk index (`len(generic_chunks) - 1`), so there is no need
     to manage ranges like `0–99`, `100–199`, etc.
   - Checkpoints for this run are written under:
     `checkpoints/<EPUB filename without .epub>/`.

4. **Inspect a few sample results**

   ```python
   for idx, citation in enumerate(generic_result.get("citations", [])[:5], start=1):
       print(f"[{idx}] {citation['title']}")
       if citation.get("author"):
           print(f"    Author:  {citation['author']}")
       ctx = citation["context"]
       print(f"    Context: {ctx[:160]}..." if len(ctx) > 160 else f"    Context: {ctx}")
       print()
   ```

   - This gives a quick sanity check on extraction quality without
     needing to open the checkpoint files directly.

## How to run the new generic pipeline

1. **Run the setup cells at the top of the notebook** to define imports,
   the Pydantic schema, the extraction chain, and `extract_citations()`.
2. **Scroll to the “Generic EPUB Citation Extraction Pipeline” section.**
3. **Set `GENERIC_EPUB_PATH`** to the EPUB you want to analyze.
4. **Run the load/chunk cell** to create `generic_chunks`.
5. **Run the extraction cell** to process all chunks and write
   checkpoints under `checkpoints/<book-stem>/`.
6. **Optionally run the preview cell** to print a handful of extracted
   citations for quick inspection.

With this structure, any future improvements to loading, chunking, or
extraction logic in the notebook automatically apply to both the
original *Thinking, Fast and Slow* example and to any new EPUB you run
through the generic pipeline.

