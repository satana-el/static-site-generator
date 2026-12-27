# Static Site Generator

A Python-based static site generator that converts Markdown content into HTML pages using a reusable HTML template.

The generator processes content directories recursively, generates corresponding HTML pages and copies static assets into the output directory.

## Features

- Converts Markdown content into HTML.
- Generates HTML pages using a reusable template.
- Extracts page titles from Markdown documents.
- Recursively processes directories containing Markdown files.
- Preserves directory structure in the generated website.
- Copies static assets such as CSS, images and other files.
- Supports a configurable base path for generated links and assets.

## Tech Stack

- Python
- HTML
- CSS
- Shell scripting

## Project Structure

- `src/` – Markdown conversion and page generation logic.
- `content/` – Markdown content used to generate pages.
- `static/` – Static assets copied to the generated website.
- `docs/` – Generated website output.
- `template.html` – HTML template used for generated pages.
- `build.sh` – Build script.
- `main.sh` – Build and local preview script.
- `test.sh` – Test script.

## Usage

Clone the repository:

```bash
git clone https://github.com/satana-el/static-site-generator.git
cd static-site-generator
```

Run the build and preview script:

```bash
./main.sh
```

The generated website is placed in the `docs/` directory and served locally at:

```text
http://localhost:8888
```

To generate the website without starting the preview server:

```bash
python3 src/main.py
```

The generator also accepts an optional base path:

```bash
python3 src/main.py /repository-name/
```

## Learning Outcomes

This project explores Markdown parsing, HTML generation, recursive directory traversal, file-system operations, template processing and static asset management.
