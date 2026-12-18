# Community connections

Reviewed connections, papers and videos shared by readers of Scripture Study Links. The extension shows them only if a reader turns on "Show community connections".

- **Submit**: use the "Share" button in the extension, or open the [submission form](https://docs.google.com/forms/d/e/1FAIpQLSdWqUe7UkwKgVDBbHwvLGpbyDXyd-m_KJu-r2XmuhvxNuikQA/viewform). Submissions follow the [Contributor Terms](TERMS.md).
- **Review**: the maintainer approves each one before it is added to `connections.json`.
- **License**: the text in `connections.json` is available under CC BY 4.0, credited to each contributor. Linked papers and videos belong to their owners and are only linked, never copied.

## connections.json

```json
{
 "schema": 1,
 "updated": "2026-12-13",
 "form": { "url": "https://docs.google.com/forms/d/e/FORM_ID/viewform", "fields": { "type": "entry.1", "ref1": "entry.2", "ref2": "entry.3", "note": "entry.4" } },
 "items": [
  { "type": "connection", "refs": ["Alma 32:21", "Hebrews 11:1"], "note": "...", "by": "Name or Anonymous", "affiliation": "", "approved": "2026-12-13" },
  { "type": "paper", "refs": ["Alma 32:21"], "title": "...", "url": "https://...", "note": "...", "by": "...", "approved": "..." },
  { "type": "video", "refs": ["Alma 32:28"], "video": "11-char YouTube id", "start": "4:12", "title": "...", "note": "...", "by": "...", "approved": "..." }
 ]
}
```
References use the full book names ("Doctrine and Covenants 4:2"), one chapter per reference, with an optional verse range ("Alma 32:28-43").
