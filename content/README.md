# Study content for Scripture Study Links

Version 0.9 and later of the extension read this folder about twice a day. Each book has one
file (`micah.json`, `3-nephi.json`, `doctrine-and-covenants.json`), and `index.json` lists every
book with the date its file last changed. The extension downloads a book again only when that
date changes, so **always update the book's date in `index.json` when you change its file.**

## A book file

```json
{
 "schema": 1,
 "book": "Micah",
 "updated": "2026-12-02",
 "overview": {
  "tagline": "One sentence on what the book is.",
  "facts": [["Prophet", "..."], ["Spoken to", "..."], ["When", "..."], ["Length", "7 chapters"]],
  "setting": "A short paragraph of history and setting.",
  "themes": ["Theme with a reference (6:8)."],
  "structure": [[1, 3, "Part name", "One sentence on the part."]],
  "expect": ["What a first-time reader will notice."],
  "sources": [{"title": "...", "who": "...", "url": "https://..."}]
 },
 "chapters": {
  "6": {"who": "Who is speaking.", "to": "To whom.", "where": "Two to four sentences on what happens.",
        "expect": ["One to three things to watch for."], "key": [3, 4, 8],
        "links": [[6, 8, "Mosiah 18:9", "One sentence on how the passages connect."], [0, 0, "Isaiah 2:2-4", "0, 0 means the whole chapter."]]}
 },
 "insights": {"Micah": [{"text": "2 to 3 sentences in our own words.", "title": "...", "author": "...", "source": "...", "url": "https://..."}],
              "Micah 6": []},
 "podcasts": {"episodes": [{"podcast": "Follow Him", "title": "...", "guest": "...", "url": "https://followhim.co/show-note/..."}],
              "items": {"Micah 6": [[6, 8, "One or two sentences in our own words.", "Speaker", 0, "12:34"]]}}
}
```

- Book names must match the Church's English names exactly ("1 Nephi", "Doctrine and Covenants", "Joseph Smith—History").
- Chapter "links" (version 0.21 and later) tie a chapter to other scriptures: `[first verse, last verse, "Book Chapter:Verse(-Verse)", reason]`,
  with `0, 0` for the whole chapter. The reference uses the full book name exactly as in the standard works; every reference must exist.
  Book names may include an apostrophe or the em dash used in "Joseph Smith—Matthew" and "Joseph Smith—History" (version 0.21 and later);
  their files are `solomon-s-song.json`, `joseph-smith-matthew.json` and `joseph-smith-history.json`.
- "Official Declarations" (version 0.22 and later) has a file like any book, `official-declarations.json`, with chapters "1" and "2".
  The extension carries no text for them, so their "key" lists stay empty and their links use `0, 0`.
- `evidences.json` (version 0.22 and later) lists Book of Mormon evidences: `{"schema": 1, "updated": "YYYY-MM-DD", "items": [...]}`.
  Each item is `{"id", "title", "category", "refs", "text", "strength", "author", "source", "url"}`. "category" is one of:
  Language and Hebraisms, Names, Old World geography and culture, New World archaeology and culture, Law, ritual and kingship,
  Literary structure, Text and translation, Witnesses and history. "refs" holds 1 to 8 references ("Alma 46:12-13").
  "text" says what was found and why people see it as support, in our own words and at the source's own level of confidence;
  "strength" is required on every item: say how sure the source is and any serious dispute it mentions,
  or say plainly that the source gives no level of confidence. Read each source page before adding an item, use only the sites listed above,
  never call anything proof, check every reference against the text, and add only findings not already in the file. Give each new item the next free id (one past the highest "evNNN" in the file) and
  set the top-level "evidences" date in `index.json` whenever the file changes, or the extension won't download it again.
- Podcast items are `[first verse, last verse, summary, speaker, episode number in this file's list, timestamp or ""]`.
- Links are kept only on these sites: churchofjesuschrist.org, followhim.co, rsc.byu.edu, scripturecentral.org,
  scriptures.byu.edu, byustudies.byu.edu, mi.byu.edu, fairlatterdaysaints.org, ldsscriptureteachings.org,
  ldsliving.com, interpreterfoundation.org, archive.bookofmormoncentral.org, bsw.org, youtube.com.
- Write everything in your own words, with no em dashes. Summaries of a source must come from reading it.
- Key verses and verse numbers must be checked against the text.
