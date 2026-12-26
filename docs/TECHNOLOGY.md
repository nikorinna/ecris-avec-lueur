# Technology

What is inside the app, what was used to build it, what was tried and left out, and why. Everything listed here can be traced to a file, a script or a record of the project. Where there is no record, this page says so.

## In short

- **The app** is one HTML file: HTML, CSS and plain JavaScript. No framework, no server, no account.
- **The build and the tests** use Python, Node.js and a real Chrome browser driven by Playwright.
- **The way of working** was a collaborative, AI-assisted workflow combining learning experience design, product development, creative direction, implementation, functional testing and independent technical review.

## Inside the final app

| Technology | What it does here |
|---|---|
| HTML, CSS, JavaScript | The whole interface and all the logic, in one file of about 1 MB |
| Browser storage (`localStorage`) | Keeps texts, reports, drafts and topics on the device |
| File reading and download (`FileReader`, `Blob`) | Creates and imports backups as JSON files. Also exports texts |
| Clipboard | Copies the correction request, with a fallback when the browser blocks it |
| SVG | Draws the progress charts, without a chart library |
| Print styles | Prepare a report for paper. Printing itself has not been tested |
| Embedded images (WebP, PNG) | Lueur's artwork travels inside the file |
| Accessibility features | Labels for screen readers, spoken status messages, and less movement for people who ask their device for it. Not tested with a screen reader |
| Inter, from Google Fonts | The typeface. It is the only thing the page loads from the internet |

There is no AI inside the app. It prepares a request, and the learner decides whether to paste it into ChatGPT.

## Used to build and check it

| Tool | What it was used for |
|---|---|
| Python | A script builds each release candidate from the previous one. It stops if the starting file or a replacement is not the expected one |
| Node.js with Acorn | Found and removed code that nothing used any more |
| Playwright with Chrome | Opens the app and uses it like a person: writes, clicks, imports, closes and reopens |
| SHA-256 checksums | Give each version an identity, so a test result always belongs to one file |
| Git and GitHub | Private development history and the author's portfolio site |

### Creative production

| Tool | What it was used for |
|---|---|
| ChatGPT image generation | Lueur's poses, the banner and the icon, developed with the author over several rounds |
| HTML and CSS, exported to PDF | The launch carousel |
| Browser captures with fictional data | The screenshots in this repository |

## Working with AI assistants

The concept, product design, identity and story were developed together. This table lists only what each assistant contributed on record. The author's part, and how the work was shared, is in the [development process](DEVELOPMENT_PROCESS.md).

| Assistant | Contribution on record |
|---|---|
| Claude (Anthropic) | Programming, architecture, build scripts, automated tests, documentation, first drafts of the 120 topics, carousel layout, ideas for product and story |
| ChatGPT (OpenAI) | Illustrations, ideas for concept, identity and communication, research, independent reviews of the app and its teaching content. During study, it also wrote the corrections that the app stores |
| Codex (OpenAI) | No contribution documented in this project |

### Designing the correction request

The request sent to ChatGPT is part of the product. It changed as much as the interface did:

- It states the task, the word range and the register, and asks for a fixed order: result, instruction, main errors, priorities, corrected version.
- It has two forms, quick and detailed, because frequent practice and deep review need different answers.
- Examples with fixed scores were removed, because they could pull the correction towards those numbers.
- The app checks the structure of the answer before saving it, and removes the request if the whole conversation was pasted.

### From single corrections to patterns

*Guide* and *Analyser* came from something the author used to do by hand: asking ChatGPT to look back over months of texts, find what kept going wrong and prepare exercises about it.

The app does the part that is easy to get wrong when copying by hand. It gathers every saved report, from oldest to newest, with its topic, text, word count, duration and current correction, and adds the instructions. ChatGPT does the analysis.

The request is written to limit easy conclusions. It asks ChatGPT to:

- separate texts written alone and against the clock from those that were assisted or corrected, and from model answers;
- say when there is not enough data, and not invent progress;
- treat every score as an estimate, and explain any difference with an earlier one;
- draw the progress chart only from comparable texts.

When the request is longer than 45,000 characters, the app stops the copy. It downloads the texts as a file and copies the instructions separately, to be attached together.

**Two different charts.** The ones in *Mes Rapports* are drawn by the app, in SVG, from saved estimates. The one in the guide is made by ChatGPT, with its own judgement and its own errors.

## Tried and left out

| What | Why it was left out |
|---|---|
| Direct connection to the OpenAI API | It needed a personal key and an internet connection, depended on models that are retired over time, and repeated what the copy-and-paste steps already did |
| Automatic "B1 detector" | It gave 4 out of 4 to a sentence of random connectors about a banana, and 0 out of 4 to a correct sentence |
| Automatic score for rewritten sentences | A meaningless list of words scored as high as the model answers. The ten example pairs were kept |
| Task 3 text builder | It joined the learner's words into incorrect French and ended every text the same way |
| Lexical diversity rating | It called a text full of basic verb errors "Excellent" |
| ALT code drills | They only work on some Windows keyboards |
| Automatic limits on saved reports | They deleted old work without asking |

Before the app, a separate flashcard tool (March 2026) was built with React and a direct connection to Claude. It belongs to the same period of study, but none of its code is in this app.

## Decisions behind the design

**Why one file?** The learner needs to open it and write. One file has nothing to install, no account and no service to keep running, and it can be kept and copied like a document. The price is real: there is no sync between devices, and moving the file or clearing the browser can hide or delete the work. That is why backups matter so much here.

**Why is the AI correction outside and optional?** So the learner sees exactly what is sent and chooses when. Writing, guides, exercises and reports work without it.

**How are the learner's texts protected?** The app sends them nowhere. Requests are prepared on the device, and the learner decides whether to paste them. Pasted text is cleaned before it is shown. Deleting reports requires typing a word.

**How did saving and recovery evolve?**

1. Early versions kept reports in the browser and trimmed old ones.
2. Backups to a file came next, then the choice to merge or replace when importing.
3. The limits were removed, and a failed save no longer erased the text.
4. Drafts began to save while the learner writes, and a correction stays attached to its own report.
5. An import is written completely or undone. A copy of the current data is required before restoring a full backup.
6. After a test on a real tablet, the import screens were rewritten to say whose data is whose.

**Why remove working features?** A tool that praises nonsense teaches the wrong thing. Each analyser was tried with good, weak and meaningless texts. Those that could not tell them apart were removed.

**How were reviews used?** Claude built and tested. ChatGPT reviewed the file separately. A finding was reproduced before anything changed, and after each change to the app the regression tests ran again on the new file. Some defects were found only by a person using the app, or by preparing its screenshots.

**How was each version checked?** Every version has its own checksum. Tests run on that exact file, and the results say who ran them. See [Testing](TESTING.md).

**What did testing by hand add?** Things no automated check had been written to find: a notice that seemed to say an old correction would be lost, a title that contradicted the text below it, and an import screen that never said whose data was whose.

**What did preparing the launch teach?** Taking the screenshots revealed a wrong register label. Writing down where everything came from showed that the original topics had no known source, so 120 new ones were written. Next time, that question comes first.

**Where does the teaching side come from?** The author's background in education shaped the order of the steps, the limit of three priorities per correction and the choice to hide the aids when the learner is ready. Her French classes, seen from the student's side, showed that receiving a correction is not the same as learning from it.

## How long it took

| When (2026) | What is on record |
|---|---|
| 16 June | First copy saved on GitHub |
| June to August | Used for real study |
| 6 July | V47.2, the version used for study and later audited |
| 22 to 25 December | Audit, simplification, new identity, original topics and release candidates |

The app itself has no dated record before June.

## Limits of this page

The versions between June and V47.2 were not kept one by one, so their technical history cannot be rebuilt in detail. For what was tested and what was not, see [Testing](TESTING.md).
