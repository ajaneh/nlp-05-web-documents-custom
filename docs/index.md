# Web Mining and Applied NLP Project Report

Web Mining and Applied NLP | Project 05 | Custom Report

## Overview

This project introduces web document acquisition
and structured information extraction from HTML
using an academic research paper published on
arXiv.

The selected source is What, Who, and When:
Structured Harm Assessment for Mental Health
Safety via Short Reasoning.

Source: https://arxiv.org/abs/2611.33263

The project extends the EVTL architecture
introduced in Module 4
from structured JSON API responses
to semi-structured HTML documents.

## Tools and Methods

The project uses:

- Python for pipeline orchestration and processing.
- Requests for retrieving HTML documents.
- BeautifulSoup for parsing and inspecting HTML.
- HTML selectors for locating document content.
- Validation checks for confirming required elements.
- Pandas for structured data transformation.
- CSV for persistent output.
- Logging for execution records.
- Ruff, ty, and pytest for code verification.
- Zensical and GitHub Pages for published documentation.

The customized pipeline retrieves an academic paper's
abstract page from arXiv.

The pipeline implements four stages:

- **Extract** - retrieve HTML and preserve the source document.
- **Validate** - verify that required document elements exist.
- **Transform** - extract metadata and calculate derived fields.
- **Load** - save the structured results to a CSV file.

The Transform stage extracts fields including
the paper title, authors, abstract,
subject categories, and submission information.

It also calculates abstract word count,
author count, and subject classification
count.

These derived fields provide additional numerical
information about the extracted research
document.

## Verification

The customized pipeline was exectued successfully
using the following command:

uv run python -m nlp.pipeline_web_html

A successful execution displays:

    Pipeline executed successfully!

The pipeline records execution details in a project log.

The following artifacts are created:

- `data/raw/case_raw.html` - original HTML document.
- `data/processed/case_processed.csv` - extracted and transformed data.

These results demonstrate that the pipeline can
acquire, validate, extract, and persist
information from an HTML document.

Automated tests provide additional verification
of the pipeline's expected behavior.

## Interpretation

HTML documents are primarily designed
for presentation in web browsers.

Extracting structured information requires
understanding the document's elements,
attributes, and organization.

Changes in page structure can affect
validation and extraction results.

Explicit validation and transformation stages
help identify these problems
and make web mining workflows more reproducible.

The resulting structured text and metadata
provide inputs for subsequent NLP analysis.

This project demonstrates how metadata from
an academic researach document can be
converted into structured data for further
analysis.

The addition of dervied fields, including
abstract word count, author count, and subject
classification count, illustrates how
extracted information can be enhanced during
the transformation stage.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)

## Project Links

- [GitHub Repository](https://github.com/rmerrill20/nlp-05-web-documents-custom)
- [Example Pipeline](https://github.com/rmerrill20/nlp-05-web-documents-custom/blob/main/src/nlp/pipeline_web_html.py)
- [Example Configuration](https://github.com/rmerrill20/nlp-05-web-documents-custom/blob/main/src/nlp/config.py)
- [Pipeline Stages](https://github.com/rmerrill20/nlp-05-web-documents-custom/tree/main/src/nlp)

## Project Resources

- [Project Instructions](project-instructions.md)
- [Professional Python Guide](https://denisecase.github.io/pro-analytics-02/)
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/)
