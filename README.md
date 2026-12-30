<!-- profile:start -->
<p align="center">
<a href="https://github.com/search?q=is%3Apr%20author%3AalphaNumericEntity%20-user%3AalphaNumericEntity&type=pullrequests"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/hero.svg"><img src="assets/light/hero.svg" width="100%" alt="alphaNumericEntity. 32 pull requests merged into 18 projects, 19 open."></picture></a>
<a href="https://github.com/alphaNumericEntity?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/projects.svg"><img src="assets/light/projects.svg" width="100%" alt="My projects: PDFAirlock, pdf-redaction-check and no-phone-home"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/contributions-title.svg"><img src="assets/light/contributions-title.svg" width="100%" alt="Pull requests to other people's projects"></picture>
<a href="https://github.com/cantoo-scribe/pdf-lib/pull/182"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/cantoo-scribe-pdf-lib-182.svg"><img src="assets/light/prs/cantoo-scribe-pdf-lib-182.svg" width="100%" alt="cantoo-scribe/pdf-lib: Measure standard font text without kerning, as drawText draws it (Merged)"></picture></a>
<a href="https://github.com/better-auth/better-auth/pull/12637"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/better-auth-better-auth-12637.svg"><img src="assets/light/prs/better-auth-better-auth-12637.svg" width="100%" alt="better-auth/better-auth: fix(two-factor): use the issuer option in get-totp-uri (Merged)"></picture></a>
<a href="https://github.com/ktlint/ktlint/pull/3579"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/ktlint-ktlint-3579.svg"><img src="assets/light/prs/ktlint-ktlint-3579.svg" width="100%" alt="ktlint/ktlint: Fix wrapping named argument value in `ktlint_official` and `android_studio` (Merged)"></picture></a>
<a href="https://github.com/kobaltedev/kobalte/pull/921"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/kobaltedev-kobalte-921.svg"><img src="assets/light/prs/kobaltedev-kobalte-921.svg" width="100%" alt="kobaltedev/kobalte: fix(file-field): take a deleted file out of the hidden input (#573) (Merged)"></picture></a>
<a href="https://github.com/plantuml/plantuml/pull/3141"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/plantuml-plantuml-3141.svg"><img src="assets/light/prs/plantuml-plantuml-3141.svg" width="100%" alt="plantuml/plantuml: 🐛 MindMap: place a multiline item by its indentation (Merged)"></picture></a>
<a href="https://github.com/likec4/likec4/pull/3701"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/prs/likec4-likec4-3701.svg"><img src="assets/light/prs/likec4-likec4-3701.svg" width="100%" alt="likec4/likec4: feat(skills): add Java support to code-to-likec4 (Merged)"></picture></a>
</p>
<p align="center"><b>1</b> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-2.md">2</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-3.md">3</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-4.md">4</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-5.md">5</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-6.md">6</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-7.md">7</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-8.md">8</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-9.md">9</a> &nbsp;·&nbsp; <a href="https://github.com/alphaNumericEntity/alphaNumericEntity/blob/main/pages/prs-2.md">Next →</a></p>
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
