# docsworth.github.io

The Docsworth landing page, served by GitHub Pages at https://docsworth.github.io.

The home page is one static `index.html` (system fonts, no scripts, no cookies, no analytics), pictures of the web app, and videos of real
Claude Code sessions with the Docsworth plugin on example data, idle time cut. The pictures are made by
`packages/web/scripts/readme-shots.ts` in the project's repository: after a change to how the app looks, run it there and copy them to
`media/`. `demo/` is the example wiki that runs in the browser, and every file in it is made by `packages/web/scripts/browser-demo.ts`
there: never edit one by hand, make the folder again. The project itself is at [docsworth/docsworth](https://github.com/docsworth/docsworth).

A new page needs a line in `sitemap.xml` and a canonical link. After a change is live, tell the search engines that take part in
IndexNow (not Google), with the key in the one `.txt` file named after itself:
`curl "https://api.indexnow.org/indexnow?url=<the page's address>&key=<the key>"`
