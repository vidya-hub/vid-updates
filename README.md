# vid

A small, fast reading system for the Kindle Paperwhite 3, written from scratch in Rust. The Kindle starts straight into vid, in place of Amazon's home screen and store.

**Newest version: [1.0.5](https://github.com/vidya-hub/vid-updates/releases/latest)**

## What is new in 1.0.5

- The dots below the books on Home show the right page, at every size

## What it can do

<p>
<img src="vid-pictures/vid-home.png" width="32%" alt="Home with a book and more covers">
<img src="vid-pictures/vid-page.png" width="32%" alt="A page of War and Peace">
<img src="vid-pictures/vid-dark.png" width="32%" alt="The same page in the dark">
</p>

The films show the real vid, running on a computer. The blue dot is a finger touching the screen.

### Home, the way you want it

Hold a finger on Home and move things around. Make them bigger or smaller, add new ones, take others away. If you don't like it, tap **Cancel**, or go back to the usual Home.

You can put there: the book you are reading, your books and articles as covers or a list, one favourite book, the next article, your highlights, the date, and buttons to add new books.

<p>
<img src="vid-pictures/vid-film-home.gif" width="32%" alt="Film: widgets are moved, made smaller and added">
<img src="vid-pictures/vid-home-1.png" width="32%" alt="A Home with covers, articles, buttons and the date">
<img src="vid-pictures/vid-home-2.png" width="32%" alt="Another Home, with the current book and articles">
</p>

### One Library

Books, Articles and Notes are side by side. See them as covers or as a list, sort them, or show only what you haven't finished. A book without a cover gets its own pattern.

<p>
<img src="vid-pictures/vid-film-library.gif" width="32%" alt="Film: covers, a list, sorting and articles">
<img src="vid-pictures/vid-sort.png" width="32%" alt="Sorting by last opened, date added or A to Z">
<img src="vid-pictures/vid-articles.png" width="32%" alt="Saved articles">
</p>

### Search that finds things

Start typing and the results appear. The switch beside the search box chooses where to look: the **names** of books and articles, or the **words inside** all of them. Tap a result to go straight to that page.

<p>
<img src="vid-pictures/vid-film-search.gif" width="32%" alt="Film: a name is found, then a word inside a book">
<img src="vid-pictures/vid-find-names.png" width="32%" alt="Moby Dick found by its first letters">
<img src="vid-pictures/vid-find-words.png" width="32%" alt="Moscow found inside War and Peace">
</p>

### Reading

Tap to turn the page. Pinch for bigger or smaller text. Tap the middle for the light, the text and the chapters. Swipe down from the top for Wi-Fi and the dark theme. PDFs and scanned books can be zoomed.

<p>
<img src="vid-pictures/vid-film-reading.gif" width="32%" alt="Film: turning pages, larger text and the dark theme">
<img src="vid-pictures/vid-menu.png" width="32%" alt="The menu of a page">
<img src="vid-pictures/vid-panel.png" width="32%" alt="The panel from the top">
</p>

### Highlights

Hold a finger on a word and drag. The two little leaves move the start and the end. Every highlight is kept in **Notes**, and a tap there takes you back to the page.

<p>
<img src="vid-pictures/vid-film-notes.gif" width="32%" alt="Film: a sentence is highlighted and found again in Notes">
<img src="vid-pictures/vid-highlight.png" width="32%" alt="A highlight with its two leaves">
<img src="vid-pictures/vid-notes.png" width="32%" alt="The highlight in Notes">
</p>

### Indian languages

Books, articles, titles and lists work in **English, Hindi, Marathi, Sanskrit, Nepali, Bengali, Assamese, Tamil, Telugu, Kannada, Malayalam, Gujarati, Odia, Punjabi, Urdu, Sindhi, Kashmiri, Manipuri** and **Santali**.

For most of them you can type a name in English letters: `kanya` finds కన్యాశుల్కము. Searching the words inside all books at once is for English only.

<p>
<img src="vid-pictures/vid-film-languages.gif" width="32%" alt="Film: a Telugu book is found with English letters and read">
<img src="vid-pictures/vid-india-page.png" width="32%" alt="One page with seven languages">
<img src="vid-pictures/vid-india-library.png" width="32%" alt="Covers in many languages">
</p>

### Send books from your phone

Open **Receive** on the Kindle and send from the free [LocalSend](https://localsend.org) app on a phone or computer in the same Wi-Fi. No cable and no account. Nothing is saved until you tap **Accept**.

vid can also get free books from Project Gutenberg, Telugu Wikisource and the Internet Archive, and save web pages and Wikipedia articles to read later.

<p>
<img src="vid-pictures/vid-film-receive.gif" width="32%" alt="Film: a phone sends a book and an article">
<img src="vid-pictures/vid-offer.png" width="32%" alt="The Kindle asks before it takes anything">
<img src="vid-pictures/vid-add-books.png" width="32%" alt="Everywhere books can come from">
</p>

### Updates over Wi-Fi

New versions come over Wi-Fi, and only when you want them: vid never looks for one or installs it by itself. Tap **Check now**, then **Update now**. The new version starts in less than a second. Every update is signed, and one that keeps crashing is replaced by the version before it.

<p>
<img src="vid-pictures/vid-film-update.gif" width="32%" alt="Film: a new version is found and installed">
<img src="vid-pictures/vid-update.png" width="32%" alt="What a new version brings">
<img src="vid-pictures/vid-news.png" width="32%" alt="After the update, vid says once what is new">
</p>

### And the rest

- **Sleep screen:** the cover of your book, your own pictures, the page you are on, or your own words.
- **Storage:** what takes up space, and buttons to clear it.
- **Tailscale and a terminal** in Apps, for those who want them.
- **Files it opens:** EPUB, PDF, MOBI, FB2, CBZ, TXT, Markdown and HTML.

<p>
<img src="vid-pictures/vid-sleep.png" width="32%" alt="Choosing the sleep screen">
<img src="vid-pictures/vid-storage.png" width="32%" alt="What takes up space">
</p>


## Which Kindle

Only a **jailbroken Kindle Paperwhite 3 with firmware 5.16.2.1.1**.

vid runs with all rights on the Kindle, and changing how a Kindle starts can go wrong. Use it at your own risk.

## Getting it

**A Kindle that already has vid** gets a new version over Wi-Fi when you ask for it: **Settings, Updates, Check now**. vid checks its signature before installing it. If a new version keeps crashing, the one before it comes back.

**A first installation** has no ready-made package yet. The files here only update a Kindle that has vid.

## The files of a version

| File | What it is |
|---|---|
| `vid-update.txt` | What is new, and the signature |
| `vid-kindle.gz` | The program |
| `vid-source.tar.gz` | The source it was built from |
| `LICENSE.txt` | The licence |

## Earlier versions

**[1.0.4](https://github.com/vidya-hub/vid-updates/releases/tag/v1.0.4)**

- The Lab is now Apps, with its own icon
- Updates only come when you ask: vid no longer looks for them or installs them itself

**[1.0.3](https://github.com/vidya-hub/vid-updates/releases/tag/v1.0.3)**

- Updates only come when you ask: vid no longer looks for them or installs them itself

**[1.0.2](https://github.com/vidya-hub/vid-updates/releases/tag/v1.0.2)**

- Settings no longer has Experimental: vid simply starts by itself

**[1.0.1](https://github.com/vidya-hub/vid-updates/releases/tag/v1.0.1)**

- This is a small test update, sent over Wi-Fi
- After an update, vid shows once what is new
- Settings, Updates lists what is new at any time

## Licence

AGPL 3 or later. The book engine is based on [MuPDF](https://mupdf.com). vid is not made or supported by Amazon.
