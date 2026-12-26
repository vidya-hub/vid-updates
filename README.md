# vid

A small, fast reading system for a jailbroken Kindle Paperwhite 3, written from scratch in Rust.

**Newest version: [1.0.2](https://github.com/vidya-hub/vid-updates/releases/latest)**

## What is new in 1.0.2

- Settings no longer has Experimental: vid simply starts by itself

A Kindle with vid finds this by itself: **Settings, Updates**. Every version is signed, and vid takes nothing without the right signature.

## Before that

**[1.0.1](https://github.com/vidya-hub/vid-updates/releases/tag/v1.0.1)**

- This is a small test update, sent over Wi-Fi
- After an update, vid shows once what is new
- Settings, Updates lists what is new at any time

## The files of a version

| File | What it is |
|---|---|
| `vid-update.txt` | What is new, and the signature |
| `vid-kindle.gz` | The program |
| `vid-source.tar.gz` | The source it was built from |
| `LICENSE.txt` | The licence, AGPL 3 |

The book engine is based on [MuPDF](https://mupdf.com). vid is not made or supported by Amazon.
