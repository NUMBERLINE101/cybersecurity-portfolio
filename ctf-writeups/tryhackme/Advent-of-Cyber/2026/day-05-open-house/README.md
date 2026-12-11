# Advent of Cyber 2026 – Day 5: Open House

## Overview

This write-up documents the Open House investigation from TryHackMe's Advent of Cyber 2026. The exercise demonstrates how information exposed through a public-facing website and its documents can be used to build useful open-source intelligence (OSINT).

## Investigation

### 1. Review the public-facing website

The investigation began by visiting the Wareville Gazette website at `http://10.114.164.149`. The homepage exposed published articles and provided the starting point for further website reconnaissance.

![Wareville Gazette homepage](screenshots/01-wareville-gazette-homepage.jpeg)

### 2. Inspect `robots.txt`

The site's `robots.txt` file was retrieved with:

```bash
curl http://10.114.164.149/robots.txt
```

The response included:

```text
User-agent: *
Allow: /
Disallow: /archive/
```

The `/archive/` path was therefore identified as a useful location to inspect. A `Disallow` entry in `robots.txt` is not an access-control mechanism, it can reveal paths that a site operator does not want crawlers to index.

![robots.txt output](screenshots/02-robots-txt-enumeration.jpeg)

### 3. Examine the contributor archive

The contributor archive contained byline handles and descriptions of Gazette contributors. It explicitly listed the handle `jfrostwood` alongside the name **Jamie Frostwood**.

This provided a reference point for interpreting the author field discovered in the annual report's PDF metadata.

![Contributor archive](screenshots/03-contributor-archive.jpeg)

### 4. Locate the annual report

The Gazette's Annual Report 2025 was available as a PDF. Its visible content described circulation and readership information and identified the document as the Gazette's annual report.

![Annual Report 2025](screenshots/04-annual-report-2025.jpeg)

### 5. Inspect PDF metadata with ExifTool

The document metadata was examined using:

```bash
exiftool WarevilleGazetteAnnualReport2025.pdf
```

The output included the following relevant fields:

- **Author:** `jfrostwood`
- **Creator:** Microsoft Word
- **Subject:** Circulation and readership review
- **Title:** The Wareville Gazette - Annual Report 2025

![ExifTool metadata output](screenshots/05-exiftool-pdf-metadata.jpeg)

## Key finding

The PDF metadata identified its author as `jfrostwood`. The contributor archive independently associated the same handle with **Jamie Frostwood**.

The correlation is:

`PDF metadata (jfrostwood)` → `Contributor archive (jfrostwood)` → `Jamie Frostwood`

The identity association comes from matching the handle across the two publicly accessible sources, ExifTool itself did not reveal the contributor's full name.

## Security lessons

- Public websites can expose more information than intended through pages, directories and documents.
- `robots.txt` can disclose paths worth reviewing, but it does not protect those paths.
- Document metadata may retain author names, usernames, software details and other information that was not intended for public disclosure.
- Small pieces of public information can be correlated to build a more detailed picture of an individual or organisation.
- Before publishing documents, organisations should review and sanitise metadata where appropriate, and ensure that internal resources are not publicly exposed.

## Scope and evidence

This write-up is based on the screenshots captured during the challenge. It documents website reconnaissance, `robots.txt` inspection, contributor-archive review and PDF metadata analysis. It does not claim that additional techniques or sources were used beyond the evidence shown.

---

*TryHackMe Advent of Cyber 2026 – Day 5.*
