# SaveAllPin — Pinterest Video, Image & GIF Downloader

A fast, SEO-ready web application for **saveallpin.com** (`SaveAllPin`) to download public Pinterest videos (`1080p`/`720p` MP4), original-resolution images, animated GIFs, and multi-slide Idea Pins without watermarks.

## Features

- **Multi-Format Extraction**: Supports Pinterest video pins (`MP4`), Idea/Story pins (multi-slide selector + Relay/CDN MP4 recovery for HLS-only pins), carousel pins, animated `GIF` pins, and original `JPG`/`PNG` images.
- **Short Link & Share Text Support**: Automatically extracts and resolves `pin.it` short links, regional Pinterest domains, and mobile share text containing URLs.
- **Direct Attachment Downloads & Range Preview**: Streams media safely through `/api/media` with HTTP `Range` support for in-browser `<video>` playback and `Content-Disposition: attachment` for instant file saving.
- **SSRF-Protected Media Proxy**: Strictly restricts outbound media proxying to verified HTTPS Pinterest/Vimeo CDN hosts (`*.pinimg.com`, `*.pinterest.com`, `*.vimeocdn.com`).
- **SEO & Social Optimization**: Includes canonical URLs, Open Graph & Twitter Cards with `/static/img/og-image.png`, JSON-LD (`Organization`, `WebApplication`, `FAQPage`, `BreadcrumbList`), `/sitemap.xml`, `/robots.txt`, and `/manifest.webmanifest`.

## Quick Start

Install dependencies (if not already installed):

```bash
pip install -r requirements.txt
```

Start the server (set `SITE_URL` and optional `GA_MEASUREMENT_ID` for Google Analytics 4):

```bash
set GA_MEASUREMENT_ID=G-XXXXXXXXXX
uvicorn app.main:app --host 127.0.0.1 --port 8085
```

Then open `http://127.0.0.1:8085` in your browser.

## Running Tests

```bash
python -m unittest discover -s tests -v
```
