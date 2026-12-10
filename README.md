# Browser Tools

A collection of browser-based HTML+JavaScript tools for various tasks. These tools are prototypes, not products. They have been developed quickly and iteratively using LLMs to test the afforances and limitations of agentic coding. Each tool has been tailored to my own practical needs. At the same time they are also intended to provide genuine utility and value for others.

Some tools require external dependencies which are loaded from trusted CDNs. All tools run entirely in your browser with no server-side processing. Tools that load a CDN library list it below their description as a dependency.

## Features

- 🚀 No server-side processing required
- 🔒 All data stays in your browser
- 📱 Works on any modern browser
- 🔍 Search functionality to find tools quickly

## Usage

Navigate to [https://virtualarchitectures.github.io/Browser-Tools/](https://virtualarchitectures.github.io/Browser-Tools/) in your browser to access the tools.

## Available Tools

### Data Processing

- **[CSV Cleaner](csv-cleaner.html)** — trim whitespace, collapse spaces, strip JSON artefacts, and find and replace across CSV data with regex support
- **[CSV to JSON Converter](csv-to-json.html)** — convert CSV files to JSON format with support for dot notation parsing, multiple output formats (JSON Array, JSON Lines), and table preview
- **[JSON to CSV Converter](json-to-csv.html)** — convert JSON, JSONL, and NDJSON files to CSV format with support for nested objects, array handling, and table preview
- **[CSV Merger](csv-merge.html)** — join two CSV files on a key column (inner, left, right, full outer) or stack them by column name, preview the result, and download as CSV
- **[JSON Viewer](json-viewer.html)** — explore JSON and JSON Lines as a collapsible tree with search, click-to-copy JSONPath, prettify, minify, and error positions
- **[Table Editor](table-editor.html)** — create tables or load existing CSV files for editing, export to CSV, JSON, or JSON Lines format

### Data Visualisation

- **[Data Summary](data-summary.html)** — load a CSV and profile dataset quality with a completeness bar chart, per-column summary table, and detailed statistics including non-blank counts, unique values, min/max/mean for numeric columns, date ranges, and top values. Dependencies: `Chart.js`
- **[Data Visualiser](data-visualiser.html)** — load a CSV and create bar, line, area, scatter, histogram, pie, and doughnut charts with automatic column type inference and per-axis type overrides. Dependencies: `Chart.js`
- **[Linear Regression](linear-regression.html)** — fit a simple linear regression to two numeric columns from a CSV; shows the regression equation, R², Pearson r, p-value, confidence and prediction interval bands, residual diagnostics (residuals vs. fitted, histogram with normal overlay), a detailed coefficients and ANOVA table, auto-generated interpretation, and a critical reflection section covering assumptions and caveats. Dependencies: `Chart.js`

### Digital Forensics

- **[Email Header Analysis](email-header-analysis.html)** — analyse and highlight email headers with syntax highlighting for IPs, emails, and URLs
- **[Timeline Builder](timeline-builder.html)** — merge timestamps from CSV files, logs, JSON Lines, JPEG photos, and file modification times into one chronology, with per-source time zone and clock correction, text and date filtering, an activity histogram that zooms from days down to seconds, and CSV, JSON, or Markdown export. Dependencies: `exif-js`

### Document Processing

- **[OCR Reader](ocr-reader.html)** — extract text from images and PDF files using optical character recognition with side-by-side preview. Dependencies: `Tesseract.js` `pdf.js`
- **[Markdown Editor](markdown-editor.html)** — write Markdown with a live side-by-side preview (headings, lists, tables, code, links), load `.md` files, and export as Markdown or standalone HTML
- **[Semantic Document Search](semantic-search.html)** — index PDF, DOCX, text, Markdown, HTML, CSV, and JSON files or whole folders and search them by meaning and keyword, with page numbers, row-by-row CSV and TSV search, similar-passage lookup, result export, and an optional saved index. Documents stay in your browser; the embedding model is downloaded from Hugging Face on first use. Dependencies: `Transformers.js` `pdf.js` `JSZip`
- **[Markdown to PDF](markdown-to-pdf.html)** — convert Markdown to a downloadable PDF with live preview, A4/Letter paper size and margin options. Dependencies: `markdown-it` `html2pdf.js`

### Glitch

- **[Image Glitcher](image-glitcher.html)** — apply glitch art effects to images including RGB channel shift, pixel sorting, scanline displacement, wave warp, bit crush, color bleed, and block corruption
- **[Video Glitcher](video-glitcher.html)** — apply real-time glitch and datamosh effects to video with datamoshing, ghost echo, RGB channel shift, scanline shift, VHS simulation, and more — record output as WebM

### Image

- **[Colour Palette Extractor](colour-palette-extractor.html)** — extract the dominant colours from any image using k-means clustering; displays swatches with hex, RGB, and HSL values, and exports the palette as CSS variables or JSON
- **[Image Background Removal](image-bg-removal.html)** — remove image backgrounds using a magic wand flood-fill tool with adjustable tolerance and edge feathering, then download as transparent PNG
- **[Image Batch Editor](image-batch-editor.html)** — apply brightness, contrast, and grayscale/sepia/invert filters to a whole batch of images at once, choose an output format (keep original, JPEG, PNG, or WebP), then download them bundled into a single zip. Dependencies: `JSZip`
- **[Image Crop Tool](image-crop.html)** — crop images with interactive selection, aspect ratio presets, and precise dimension controls
- **[Image Diff Tool](image-diff.html)** — compare two images pixel-by-pixel with highlight, heatmap, greyscale, and signed difference modes; shows a stats summary and an interactive before/after slider
- **[Image Resize Tool](image-resize.html)** — resize images by percentage or pixels with precise scale factor control for copying scale factor to other images
- **[Image Rotate Tool](image-rotate.html)** — rotate images by any angle with fine control, flip horizontally or vertically
- **[Pixel Coordinates](pixel-coords.html)** — click on images to capture and record pixel coordinates

### Maps and Spatial Data

- **[Coordinate / CRS Converter](coordinate-crs-converter.html)** — convert single coordinates or whole CSV files between common geographic and projected coordinate reference systems, with decimal and DMS support, configurable UTM zones, and arbitrary Proj / WKT definitions. Dependencies: `Proj4js`
- **[CSV Map Viewer](csv-map-viewer.html)** — load a CSV file containing geographic coordinates and display point data on an interactive map; auto-detects common latitude/longitude column names and WKT geometry columns, with a manual column picker fallback and a linked properties table. Dependencies: `Leaflet`
- **[Feature Service Viewer](feature-service-viewer.html)** — load and visualize ArcGIS Feature Services and MapServer layers on an interactive map. Dependencies: `Leaflet`
- **[GeoJSON Editor](geojson-editor.html)** — draw points, polygons, and lines on an interactive map, add custom properties, and export as GeoJSON. Dependencies: `Leaflet`
- **[GeoJSON Viewer](geojson-viewer.html)** — visualize and explore GeoJSON files on an interactive map. Dependencies: `Leaflet`

### Media

- **[Audio Editor](audio-editor.html)** — edit audio files in the browser with multichannel waveform display, cut/copy/paste, trim, silence, normalize, reverse, fade in/out, amplify, speed/pitch change, loop playback, clip splitting and drag-and-drop reordering with shuffle and assemble clips, and WAV or MP3 export. Dependencies: `ffmpeg.wasm` `JSZip`
- **[Frame Extractor](frame-extractor.html)** — extract frames from a video at a regular interval with adjustable time range, output format, and quality controls. Dependencies: `JSZip`
- **[Multi-Webcam Viewer](webcam-viewer.html)** — view multiple webcam feeds simultaneously with support for YouTube embeds, direct video streams (MP4, M3U8, HLS), and iframe-compatible sources. Dependencies: `hls.js`
- **[Scene Detection Tool](scene-detection.html)** — automatically detect scene changes in videos using frame analysis with adjustable sensitivity, minimum scene duration, and sample rate controls
- **[Speaker Diarisation](speaker-diarisation.html)** — find who spoke when in an audio or video recording and transcribe what each speaker said. Speech is detected, split into short chunks, clustered by voice into speakers, then each turn is transcribed with Whisper. Play the recording with a speaker-coloured waveform, click a turn or the waveform to jump to it, set the number of speakers if known, and export a text or Markdown transcript, SRT or WebVTT subtitles, RTTM, CSV, or JSON. Long recordings are processed in windows. The recording stays in your browser; the speech models are downloaded from Hugging Face on first use. Dependencies: `Transformers.js`
- **[Transcription Tool](transcribe.html)** — transcribe audio and video files with keyboard shortcuts, timestamps, and speed control
- **[Video Editor](video-editor.html)** — cut, split, and rearrange video on a timeline with thumbnail and waveform tracks, then resize, rotate, flip, change speed and volume, and convert to MP4, animated GIF, or MP3 entirely in the browser. Dependencies: `ffmpeg.wasm`

### Natural Language Processing (NLP)

- **[AI Writing Detector](ai-writing-detector.html)** — analyze text for patterns commonly associated with LLM-generated content including AI vocabulary, significance claims, promotional language, weasel words, structural patterns, punctuation analysis, and LLM artifacts
- **[Concept Analysis](concept-analysis.html)** — extract sentences containing specific concepts or phrases from text and automatically categorize results as definitions, distinctions, or explanations using NLP and RegEx. Dependencies: `Compromise`
- **[Named Entity Recognition](named-entity-recognition.html)** — extract and identify named entities from text including people, places and organisations using natural language processing. Dependencies: `Compromise`
- **[Sentiment Analysis](sentiment-analysis.html)** — analyze sentiment in CSV text columns using AFINN lexicon with configurable metrics (score, comparative, classification, word counts, tokens) and summary statistics. Dependencies: `Sentiment`
- **[Word Frequency Counter](word-frequency.html)** — analyze word frequency, discover common phrases with n-grams (bigrams, trigrams, 4-grams, 5-grams), and get detailed text statistics with customisable stop word filtering

### Network Data

- **[Network Diagram Builder](network-diagram.html)** — create network diagrams interactively by drawing nodes and edges with custom properties, export to Neo4j Cypher, NetworkX Python, GEXF, and GraphML formats

### OSINT

- **[Article Access Tool](article-access.html)** — locate accessible versions of news articles via the Internet Archive (Wayback Machine) or optional proxy extraction with Mozilla Readability. Dependencies: `Mozilla Readability`
- **[EXIF Data Viewer](exif-viewer.html)** — extract and view EXIF metadata from photos including camera settings, GPS location, and timestamps. Dependencies: `Leaflet` `exif-js`
- **[Identifier Extractor](identifier-extractor.html)** — extract and analyse URLs, email addresses, IPv4/IPv6 addresses, phone numbers, and MAC addresses from text with filtering, sorting, and export options

### PDF Tools

- **[Images to PDF](images-to-pdf.html)** — combine a sequence of images into a single downloadable PDF, with options to select which images to include and how pages are sized. Dependencies: `pdf-lib`
- **[PDF Cropper](pdf-cropper.html)** — remove headers, footers, page numbers, and margins from PDF documents by dragging bars to frame the content area you want to keep. Dependencies: `pdf-lib` `pdf.js`
- **[PDF Editor](pdf-editor.html)** — remove pages from PDF documents by selecting page ranges or clicking page previews with visual page thumbnails. Dependencies: `pdf-lib` `pdf.js`
- **[PDF Indexer](pdf-indexer.html)** — upload a PDF and a wordlist to generate a keyword index showing each term's occurrence count and the page numbers it appears on, with CSV export. Dependencies: `pdf.js`
- **[PDF Metadata Viewer](pdf-metadata.html)** — extract and view PDF metadata including title, author, dates, permissions, and security settings. Dependencies: `pdf.js`
- **[PDF to Images](pdf-to-images.html)** — extract high-quality images of pages from PDF documents with adjustable DPI and format options (PNG, JPEG, WebP). Dependencies: `pdf.js` `JSZip`

### Presentations

- **[Presentation Annotator](annotated-presentation.html)** — add alt text and markdown annotations to presentation slide images with template-based export and live preview. Dependencies: `Marked`

### Research

- **[PDF Finder](pdf-finder.html)** — upload a CSV of article references to generate suggested filenames and find full-text PDFs via Unpaywall open access lookups, DOI links and Google Scholar searches, with CSV export

### Software Development

- **[Claude Code Response Cleanup](claude-code-response-cleanup.html)** — fix wrapped-line whitespace, and join lines from Claude Code terminal output into clean readable text
- **[Claude Code Timeline Viewer](claude-code-timeline.html)** — explore a Claude Code session `.jsonl` transcript as an interactive timeline with search, filtering by type/content/role, formatted markdown rendering of messages and tool calls, and an extractable list of user prompts. Dependencies: `DOMPurify` `markdown-it`
- **[GitHub Commits Viewer](github-commits.html)** — view and export commit history from GitHub repositories with support for CSV, JSON, and Markdown exports
- **[Localhost Port Scanner](localhost-port-scanner.html)** — scan ports on your local machine to detect running services, Docker containers, and development servers with preset scans for common ports and custom range options

### Text Tools

- **[Text Chunking](text-chunking.html)** — split text documents into manageable chunks using multiple strategies (character count, word count, sentence-based, paragraph-based, recursive split, sliding window) with configurable overlap and export to CSV
- **[Text Diff](text-diff.html)** — compare two text blocks and highlight added and removed content
- **[Text Tools](text-tools.html)** — text manipulation toolkit with case transformation, sorting, whitespace cleaning, encoding/decoding (Base64, URL), find & replace, and text tokenization
- **[Token Estimator](token-estimator.html)** — count tokens, characters, words, and lines in prompts and documents. Dependencies: `gpt-tokenizer`

### Unit Conversion

- **[Timestamp Converter](timestamp-converter.html)** — convert Unix timestamps (seconds or milliseconds) to human-readable dates and vice versa; shows UTC, local time, ISO 8601, RFC 2822, and relative time formats
- **[Unit Converter](unit-converter.html)** — convert between units of length (mm to light-years), weight/mass (µg to long tons), and temperature (°C, °F, K, °R) with a full reference table of all conversions

### Web Development

- **[Favicon Generator](favicon-generator.html)** — generate favicons in multiple sizes and formats including SVG, ICO, Apple Touch Icons, and Android icons. Dependencies: `JSZip`
- **[HTML Editor](html-editor.html)** — write and format text, or paste in rich text copy and have it automatically cleaned into simple, semantic HTML; also supports pasting, hand-editing, and pretty-printing raw HTML source
- **[QR Code Generator](qr-code-generator.html)** — create QR codes for URLs, text, Wi-Fi, contacts (vCard), email, phone, SMS, locations, and calendar events; customise module and corner shapes, colours, gradients, and add a centre logo; export as PNG, SVG, or JPEG, copy to clipboard, or batch-generate a zip of codes from a list. Dependencies: `qrcode-generator`, `JSZip`
- **[Robots.txt Checker](robots-txt-checker.html)** — fetch and parse robots.txt files from websites and check whether specific URLs or paths are allowed or disallowed for different web crawlers

### Web Privacy & Security

- **[Redaction Studio](redaction-studio.html)** — checks each file you load for leftover data (text hidden under black boxes, metadata, comments, unapplied redaction marks), then finds emails, phone numbers, payment cards, bank and ID numbers, IP addresses, postcodes, suggested names, and your own terms, review them, and remove them from text; black out areas of images; and redact PDFs, which are saved as flattened page images so no hidden text survives. Detection is not exhaustive, so check results before sharing. Dependencies: `pdf.js` `pdf-lib` `Compromise`
- **[Browser Fingerprint Viewer](browser-fingerprint.html)** — view browser fingerprint data that websites can collect including canvas fingerprinting, WebGL info, audio context, detected fonts, and device characteristics
- **[Cookie & Storage Analysis](cookie-storage-analysis.html)** — examine all data websites can store on your device including cookies, localStorage, sessionStorage, IndexedDB, cache storage, and service workers with detailed analysis
- **[Packet Analyzer](packet-analyzer.html)** — analyse pcap and pcapng network capture files with protocol breakdown charts, packet timeline, top talkers, and conversation tracking. Dependencies: `Chart.js`

## Acknowledgements

Development of this collection was inspired by Simon Willison's experiments in prompt-driven development. Simon's collection can be found at [https://tools.simonwillison.net/](https://tools.simonwillison.net/), and his code can be found on GitHub in [simonw/tools](https://github.com/simonw/tools). Simon also generously discusses both the [Claude custom instructions](https://simonwillison.net/2024/Dec/19/one-shot-python-tools/#custom-instructions) and [general patterns](https://simonwillison.net/2025/Dec/10/html-tools/) he uses for developing these tools on his blog.

The majority of tools in my collection [virtualarchitectures/Browser-Tools](https://github.com/virtualarchitectures/Browser-Tools) have been developed using Anthropic's Claude Code. In each case I've worked with the LLM to tailor the tool to meet my own practical needs. This practice is broadly aligned with concepts of [malleable software](https://www.inkandswitch.com/essay/malleable-software/) and [resonant computing](https://resonantcomputing.org/).

My own personal preference for the further development of LLMs is oriented toward the implementation of capable, task specific, open weight models which can be run privately and locally using frameworks like [Ollama](https://ollama.com/).
