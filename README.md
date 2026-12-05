<!-- profile:start -->
<p align="center">
<a href="https://github.com/search?q=is%3Apr%20author%3AalphaNumericEntity%20-user%3AalphaNumericEntity&type=pullrequests"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/hero.svg"><img src="assets/light/hero.svg" width="100%" alt="alphaNumericEntity. 16 pull requests merged into 8 projects, 15 open."></picture></a>
<a href="https://github.com/alphaNumericEntity?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/projects.svg"><img src="assets/light/projects.svg" width="100%" alt="My projects: PDFAirlock, pdf-redaction-check and no-phone-home"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/contributions-title.svg"><img src="assets/light/contributions-title.svg" width="100%" alt="Pull requests to other people's projects"></picture>
<a href="https://github.com/konvajs/konva/pull/2093"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/konvajs-konva-2093.svg"><img src="assets/light/prs/konvajs-konva-2093.svg" width="100%" alt="konvajs/konva: fix: stroke of RegularPolygon with cornerRadius no longer draws spikes (Merged)"></picture></a>
<a href="https://github.com/mdn/browser-compat-data/pull/31357"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/mdn-browser-compat-data-31357.svg"><img src="assets/light/prs/mdn-browser-compat-data-31357.svg" width="100%" alt="mdn/browser-compat-data: Chrome 108 and Safari 17.4 inbound-rtp freeze and pause stats (Merged)"></picture></a>
<a href="https://github.com/jsxgraph/jsxgraph/pull/864"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/jsxgraph-jsxgraph-864.svg"><img src="assets/light/prs/jsxgraph-jsxgraph-864.svg" width="100%" alt="jsxgraph/jsxgraph: Treat coincident points as one node in the Lagrange polynomial (Merged)"></picture></a>
<a href="https://github.com/plantuml/plantuml/pull/3083"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/plantuml-plantuml-3083.svg"><img src="assets/light/prs/plantuml-plantuml-3083.svg" width="100%" alt="plantuml/plantuml: 🐛 Preprocessor: report a division by zero as an error (Merged)"></picture></a>
<a href="https://github.com/Leaflet/Leaflet/pull/10632"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/Leaflet-Leaflet-10632.svg"><img src="assets/light/prs/Leaflet-Leaflet-10632.svg" width="100%" alt="Leaflet/Leaflet: Fix keyboard shortcuts after re-enabling the handler on a focused map (Merged)"></picture></a>
<a href="https://github.com/mdn/browser-compat-data/pull/31308"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/mdn-browser-compat-data-31308.svg"><img src="assets/light/prs/mdn-browser-compat-data-31308.svg" width="100%" alt="mdn/browser-compat-data: Remove irrelevant `PushManager` methods (Merged)"></picture></a>
</p>
<p align="center"><b>1</b> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-2.md">2</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-3.md">3</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-4.md">4</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-5.md">5</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-6.md">6</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-2.md">Next →</a></p>
<!-- profile:end -->

### The projects

**[PDFAirlock](https://pdfairlock.com)**: PDF tools that run entirely in your browser. Merge, split, compress, redact, sign, protect and convert, with no upload step anywhere.

- **You don't have to trust it.** The site ships a `connect-src 'self'` Content-Security-Policy, so the browser itself refuses to send your file to any other host. It also works with the network off.
- **Redaction that actually removes text.** Marked pages are rebuilt, then the output is re-opened and checked, and you get a report of what the check could and couldn't prove. A companion tool finds text still sitting under someone else's black boxes.
- Next.js static export, pdf.js, qpdf compiled to WebAssembly, and a service worker. [Source](https://github.com/alphaNumericEntity/pdfairlock), AGPL-3.0.

**[pdf-redaction-check](https://github.com/alphaNumericEntity/pdf-redaction-check)**: PDFAirlock's redaction checker as a Node library and CLI. It reports text under black boxes, unapplied Redact annotations, and removed text still sitting in a PDF's earlier saved versions. Its exit codes let it fail a CI job before a leaky PDF ships. MIT.

**[no-phone-home](https://github.com/alphaNumericEntity/no-phone-home)**: fails CI when a web page can contact a host you didn't allow. It reads the Content-Security-Policy the page actually serves and reports every way it still reaches out: fetch and WebSockets, scripts, pixels, frames, form posts and violation reports. MIT.

### What I work with

TypeScript, React and Next.js, Node.js, Go, Kotlin and Java (Spring Boot), Python. Lately, a lot of PDF internals and browser security.

<sub>The panels above are rebuilt daily from GitHub by a workflow in this repo.</sub>
