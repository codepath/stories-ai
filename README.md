# CodePath Stories: AI

Public page for CodePath Stories, AI courses (Claude-focused). Static site: one `index.html`, no build step.

## Update the stories
1. Open `index.html` and find the line starting `var STORIES_DATA =`.
2. Edit a story, or add one in the same format.
3. Commit the change. GitHub Pages redeploys in about a minute.

## Videos
Videos are embedded by link. No video files live in this repo.
- Loom: `{"kind":"embed","embedUrl":"https://www.loom.com/embed/<id>","url":"https://www.loom.com/share/<id>"}`
- Google Drive: `{"kind":"embed","embedUrl":"https://drive.google.com/file/d/<id>/preview","url":"https://drive.google.com/file/d/<id>/view"}` (share as "Anyone with the link")
- YouTube: `{"kind":"embed","embedUrl":"https://www.youtube.com/embed/<id>","url":"https://youtu.be/<id>"}`
- No video: set `"video": null`

## Hosting
GitHub Pages, served from the `main` branch, root folder.
