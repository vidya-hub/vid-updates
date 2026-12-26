# vid

A small, fast reading system for a jailbroken Kindle Paperwhite 3, written from scratch in Rust.

This page holds the finished versions. A Kindle with vid finds them by itself: **Settings, Updates**. Every version is signed, and vid takes nothing without the right signature.

Each version has four files:

| File | What it is |
|---|---|
| `vid-update.txt` | What is new, and the signature |
| `vid-kindle.gz` | The program |
| `vid-source.tar.gz` | The source it was built from |
| `LICENSE.txt` | The licence, AGPL 3 |

The book engine is based on [MuPDF](https://mupdf.com). vid is not made or supported by Amazon.
