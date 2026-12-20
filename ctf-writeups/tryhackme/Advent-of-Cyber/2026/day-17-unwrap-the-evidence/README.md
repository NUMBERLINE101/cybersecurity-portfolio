# Day 17: Unwrap the Evidence

## Overview

In this exercise, I examined a file named `grid_dump` to determine its true format, inspect its metadata, and look for data embedded within it. I used file identification and hexadecimal inspection, followed by metadata and embedded-content analysis.

## Identifying and Inspecting the File

I began by checking the file and inspecting its hexadecimal contents with `xxd` and `hexedit`. The file identification output showed that `grid_dump` contained JPEG image data (JFIF), despite its generic filename.

![File identification and hexadecimal inspection](screenshots/01-file-identification-and-hex-inspection.png)

After examining the file, I opened the recovered image. It depicted an industrial facility and included the text “OPERATION-BLACKOUT”.

![Recovered Operation Blackout image](screenshots/02-recovered-operation-blackout-image.png)

## Extracting Metadata

I used ExifTool to inspect the image's metadata:

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

The output showed a DateTimeOriginal value of `2026:12:15 03:47:22` and GPS coordinates of approximately `51.507480 N, 0.127800 W`.

![EXIF timestamp and GPS coordinates](screenshots/03-exif-timestamp-and-gps-metadata.png)

I entered the coordinates into a mapping service to visualise the location.

![GPS coordinates plotted on a map](screenshots/04-gps-location-mapped.png)

## Searching for Embedded Content

I also used `strings` to inspect readable text within the file:

```bash
strings grid_dump
```

![Strings command used during inspection](screenshots/05-strings-inspection.png)

Next, I ran `binwalk` to examine the file for embedded content. The output identified a JPEG image and an embedded ZIP archive. I used `unzip` to extract the archive and inspected the resulting `orders.txt` file.

The extracted text included a note referring to a vault key. The key itself is deliberately redacted in the public screenshot.

![Recovered image and extracted note with the key redacted](screenshots/06-recovered-image-and-hidden-note-redacted.png)

![Binwalk results and embedded archive extraction](screenshots/07-binwalk-and-embedded-archive-extraction.png)

## Tools Used

- `file` – identify the file format.
- `xxd` – inspect hexadecimal data.
- `hexedit` – examine the file's binary structure.
- `strings` – search for readable text.
- `exiftool` – extract image metadata.
- `binwalk` – identify embedded data.
- `unzip` – extract the embedded ZIP archive.

## Findings

- The file named `grid_dump` contained JPEG image data.
- The recovered image was labelled “OPERATION-BLACKOUT”.
- EXIF metadata contained a timestamp and GPS coordinates.
- The GPS coordinates were approximately `51.507480 N, 0.127800 W`.
- `binwalk` identified an embedded ZIP archive.
- The archive contained an `orders.txt` file with a note referring to a vault key, the key is not reproduced here.

## Security Lessons

- File extensions and filenames should not be trusted as proof of file type; inspect file signatures and content.
- Metadata can reveal useful investigative details, including timestamps and geographic coordinates.
- Files may contain appended or embedded content that is not obvious when opening the visible image.
- Tools such as `strings` and `binwalk` can help identify hidden content for further examination.
- Sensitive recovered values should be protected when documenting forensic findings publicly.

## Conclusion

This investigation combined file-format identification, hexadecimal inspection, metadata extraction and embedded-archive analysis to uncover information concealed within `grid_dump`. It demonstrated the importance of examining both a file's visible content and its underlying structure.
