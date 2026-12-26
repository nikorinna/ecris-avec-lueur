# Technology

What is in the final app, what was used to make it, and what was explored and left out. Everything here can be traced to a file, a script or a record of the project.

## 1. In the final app

One HTML file of about 1 MB, with HTML, CSS and plain JavaScript. No framework, no server and no account. **There is no AI inside the app.** It prepares a request, and the learner decides whether to paste it into ChatGPT.

| Technology | What it does here |
|---|---|
| HTML, CSS, JavaScript | The whole interface and all the logic |
| Browser storage (`localStorage`) | Keeps texts, reports, drafts and topics on the device |
| File reading and download (`FileReader`, `Blob`) | Creates and imports backups as JSON files. Also exports texts |
| Clipboard | Copies the correction request, with a fallback when the browser blocks it |
| SVG | Draws the progress charts, without a chart library |
| Print styles | Prepare a report for paper. Printing itself has not been tested |
| Embedded images (WebP, PNG) | Lueur's artwork travels inside the file |
| Accessibility features | Labels for screen readers, spoken status messages, and less movement for people who ask their device for it. Not tested with a screen reader |
| Inter, from Google Fonts | The typeface. It is the only thing the page loads from the internet |

## 2. Used during development

None of this is needed to use the app, and none of it is distributed here.

| Tool | What it was used for |
|---|---|
| Python | Builds each version from the previous one, and stops if a file is not the expected one |
| Node.js with Acorn | Found code that nothing used any more |
| Playwright with Chrome | Opens the app and uses it like a person: writes, clicks, imports, closes and reopens |
| SHA-256 checksums | Give each version an identity, so a test result always belongs to one file |
| Git and GitHub | Private development history, and this public edition |
| Claude (Anthropic) | Programming, automated tests, first drafts of the topics and documentation |
| ChatGPT (OpenAI) | Illustrations, research and independent reviews |

How the work was shared is in [who did what](DEVELOPMENT_PROCESS.md#who-did-what).

## 3. Explored and left out

| What | Why it was left out |
|---|---|
| Direct connection to the OpenAI API | It needed a personal key, depended on models that are retired over time, and repeated what copy and paste already did |
| Automatic "B1 detector" | It gave 4 out of 4 to a sentence of random connectors about a banana, and 0 out of 4 to a correct sentence |
| Automatic score for rewritten sentences | A meaningless list of words scored as high as the model answers |
| Task 3 text builder | It joined the learner's words into incorrect French |
| Lexical diversity rating | It called a text full of basic verb errors "Excellent" |
| Automatic limits on saved reports | They deleted old work without asking |

## Decisions behind the design

**Why one file?** The learner needs to open it and write. One file has nothing to install and can be kept and copied like a document. The price is real: there is no sync between devices, and moving the file or clearing the browser can hide or delete the work. That is why backups matter.

**Why is the AI correction outside and optional?** So the learner sees exactly what is sent and chooses when. Writing, guides, exercises and reports work without it.

**How are the learner's texts protected?** The app sends them nowhere. Pasted text is cleaned before it is shown. Drafts are saved while you write. An import is written completely or undone, and deleting reports requires typing a word.

**Why remove working features?** A tool that praises nonsense teaches the wrong thing. Each analyser was tried with good, weak and meaningless texts. Those that could not tell them apart were removed.

## The correction request is part of the product

It was designed as carefully as the interface:

- It states the task, the word range and the register, and asks for a fixed order: result, instruction, main errors, priorities, corrected version.
- It has two forms, quick and detailed, because frequent practice and deep review need different answers.
- Examples with fixed scores were removed, because they could pull the correction towards those numbers.
- The app checks the structure of the answer before saving it.

*Guide* and *Analyser* gather every saved report, from oldest to newest, and add the instructions. The request asks ChatGPT to separate timed texts from assisted ones, to say when there is not enough data, not to invent progress and to treat every score as an estimate. Above 45,000 characters, the app downloads the texts as a file and copies the instructions separately.

**Two different charts.** The ones in *Mes Rapports* are drawn by the app from saved estimates. The one in the guide is made by ChatGPT, with its own judgement and its own errors.

## Limits of this page

The first copy on record is from June 2026. The versions between then and July were not kept one by one, so that part of the technical history cannot be rebuilt in detail. For what was tested and what was not, see [Testing](TESTING.md).
