# Development process

How a personal study tool became a release candidate. Each stage has a question to answer before moving on.

| Stage | Question | What was done |
|---|---|---|
| 1. Protect | Can anything be lost? | The original was kept untouched. Each version was built from a verified copy and stored separately. |
| 2. Audit | What is really inside? | Privacy, data safety, exam rules, content origin and code were checked before any redesign. |
| 3. Repair | Is it safe to use? | Personal data was removed. Failed saves no longer erase work. |
| 4. Use it as a student | Where does it confuse? | Every section was used and read, not only opened. Overlaps were measured. |
| 5. Simplify | What can go? | Dependencies were mapped first, then misleading or repeated tools were removed. |
| 6. Improve the main path | Can someone finish without help? | Writing, asking for feedback, saving and reviewing became one flow. |
| 7. Give it an identity | Does the design help? | Name, character, banner and tone were chosen and approved. |
| 8. External review | What did we miss? | A second AI reviewed the file and tests. Each finding was reproduced before it was fixed. |
| 9. Freeze | Is it stable? | No new functions. Only defects found in real use are corrected. |
| 10. Launch | Is it ready for others? | Licence, privacy, documentation, screenshots and a release checklist. |

## What shaped it

This was more than coding with AI. It was a process of learning, designing, trying things out and improving them, and each part added something:

- the author's training in education and her work in marketing and communications;
- experience in teaching methods and in designing learning materials;
- knowledge, strategies and suggestions picked up in French classes;
- the author's own experience as a student, in more than one language;
- experimentation and development with Claude and ChatGPT;
- repeated educational, technical and visual reviews.

## How we worked together

This was co-creation, not a chain of instructions. Most ideas took shape in conversation, were tried, and came back changed. The table shows who led each kind of work, who took part and who carried it out. Leading a task did not make it exclusive.

**Authorship and responsibility:** Nicole Venegas. She started the project, answers for it and takes the final decisions.

| Work | Led by | Also took part | Carried out by |
|---|---|---|---|
| Research, ideas and concept | Nicole | Claude, ChatGPT | Shared |
| Learning design and criteria | Nicole | Claude, ChatGPT | Shared |
| Product and user experience | Nicole | Claude, ChatGPT | Shared; built in code by Claude |
| Lueur and visual identity | Nicole and ChatGPT | Claude | Illustrations by ChatGPT; adapted for the app by Claude |
| Story and communication | Nicole | Claude, ChatGPT | Shared |
| Architecture and programming | Claude | Nicole, ChatGPT | Claude |
| Artwork review and brand decisions | Nicole | ChatGPT, Claude | Shared |
| 120 practice topics | Claude | Nicole, ChatGPT | Drafted by Claude, corrected after ChatGPT's review |
| Documentation | Claude | Nicole, ChatGPT | Shared |

**Who checked the results**

| Check | By |
|---|---|
| Real use in study, functional and usability testing | Nicole |
| Automated tests | Claude |
| Independent review of the app and its content | ChatGPT |
| Approval of each stage | Nicole |

### From a learning need to a technical decision

| What happened while studying | What we decided together | What was built |
|---|---|---|
| The first two tasks took too long, and the third suffered | Practise in two ways: flexible, and against the clock | Single tasks with drafts; timed sessions with the aids hidden |
| Corrections were scattered across chats | A text and its correction belong together | Reports in *Mes Rapports* |
| The same mistakes kept coming back | Look at many texts at once, not only the last one | *Guide* and *Analyser* |
| A long correction gave no place to start | Choose three priorities | A fixed order for every correction |
| One score went up and the next went down | Look at longer periods, and by task | Progress charts for each task |

ChatGPT also had an earlier role: for months it gave feedback on the author's French, and helped her review her mistakes and progress. That experience shaped what the app asks for today.

Some examples of how it worked in practice:

- **Lueur.** Nicole brought references, chose the character and reviewed each drawing. ChatGPT explored and produced the illustrations. The link with the moth and the study lamp was hers, and it came after the character existed.
- **The correction steps.** Nicole found the original process confusing while using it. The three-step version came out of that conversation, and Claude built it.
- **The import screen.** Nicole tested it on her tablet and described exactly what was unclear. She also set the conditions for the new wording, and Claude checked them against what the app really does.

## Working rules

1. Nothing is published without the author's explicit approval.
2. A version is never overwritten. A fix creates a new one.
3. Every build checks that it starts from the expected file, and stops if a replacement does not match.
4. Tests run on the final file, and the results record which file was tested.
5. What was not tested is written down as not tested.
6. Real user data never leaves private storage.

## What went wrong, and what it taught

- **The first usability review was superficial.** Sections were opened but not used. It was repeated from the point of view of a student.
- **A main button had not been tested.** Later checks clicked through every section.
- **Tests once ran before a last small change.** Since then, any change means running them again.
- **A long file was cut at the end, and nobody had noticed.** The repair brought back missing buttons.
- **Correct French was not enough.** The new topics read well, but an audit showed that many Task 2 topics asked only for opinions, while the exam asks for an experience. They were rewritten.
- **A screenshot revealed a bug.** While preparing the gallery, an informal topic appeared as formal. That led to RC13.1. Preparing documentation is also a form of testing.
- **A real tablet found what the tests had not.** A title kept saying "détaillée" after the quick correction was chosen, and the import screen did not say whose data was whose. Both were fixed in RC13.2.
- **A promise had not been tested from start to finish.** Drafts of single tasks came back correctly, so we assumed that interrupted sessions did too. They did not: *Reprendre* opened the start screen, and starting again replaced the text. It was found while checking the documents against the app, and fixed in RC13.2.2. Now a promise is tested the way a person would use it, with the real buttons.
- **A reassuring sentence was too broad.** The import screen said that merging removes no report. That was true, but one *version* of a report can be replaced if the learner chooses the file. RC13.2.1 says so.
