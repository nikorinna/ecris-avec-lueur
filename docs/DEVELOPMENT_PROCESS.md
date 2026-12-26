# Development process

How a personal study tool became a public one, who did what, and what was learned on the way.

## The stages

| Stage | Question | What was done |
|---|---|---|
| 1. Understand | What is really inside, and can anything be lost? | The original was kept untouched. Privacy, data safety, exam rules and the origin of the content were checked before any redesign. |
| 2. Repair | Is it safe to use? | Personal data was removed. A failed save no longer erases work. |
| 3. Simplify | Where does it confuse, and what can go? | Every section was used the way a student would. Misleading or repeated tools were removed. |
| 4. Improve the main path | Can someone finish without help? | Writing, asking for feedback, saving and reviewing became one flow. |
| 5. Give it an identity | Does the design help? | Name, character, banner and tone. |
| 6. Review and freeze | What did we miss? | Independent review and tests by hand. After that, only defects were corrected. |
| 7. Publish | Is it ready for others? | Licence, privacy, documentation and a separate public edition. |

## Who did what

Nicole Venegas started the project, answers for it and takes the final decisions. She worked on it from the first idea to the last test, with Claude and ChatGPT as collaborators. Most ideas took shape in conversation, were tried, and came back changed.

| Work | Led by | Also took part | Carried out by |
|---|---|---|---|
| Research, ideas and concept | Nicole | Claude, ChatGPT | Shared |
| Learning design and criteria | Nicole | Claude, ChatGPT | Shared |
| Product and user experience | Nicole | Claude, ChatGPT | Shared; built in code by Claude |
| Lueur and visual identity | Nicole and ChatGPT | Claude | Illustrations by ChatGPT; adapted for the app by Claude |
| Artwork review and brand decisions | Nicole | ChatGPT, Claude | Shared |
| Story and communication | Nicole | Claude, ChatGPT | Shared |
| Architecture and programming | Claude | Nicole, ChatGPT | Claude |
| 120 practice topics | Claude | Nicole, ChatGPT | Drafted by Claude, corrected after ChatGPT's review |
| Documentation | Claude | Nicole, ChatGPT | Shared |
| Real use, functional and usability testing | Nicole | | Nicole |
| Automated tests | Claude | | Claude |
| Independent review | ChatGPT | | ChatGPT |
| Approval of each stage | Nicole | | Nicole |

## From a learning need to a product decision

| What happened while studying | What was decided | What was built |
|---|---|---|
| The first two tasks took too long, and the third suffered | Practise in two ways: flexible, and against the clock | Single tasks with drafts; timed sessions with the aids hidden |
| Corrections were scattered across chats | A text and its correction belong together | Reports in *Mes Rapports* |
| The same mistakes kept coming back | Look at many texts at once, not only the last one | *Guide* and *Analyser* |
| A long correction gave no place to start | Choose three priorities | A fixed order for every correction |
| One score went up and the next went down | Look at longer periods, and by task | Progress charts for each task |

Three examples of how a decision was made:

- **The correction steps.** Nicole found the original process confusing while using it. The three-step version came out of that conversation.
- **The import screen.** She tested it on her tablet, described exactly what was unclear and set the conditions for the new wording.
- **Lueur.** She brought references, chose the character and reviewed each drawing. The link with the moth and the study lamp was hers.

## Working rules

1. Nothing is published without the author's explicit approval.
2. A version is never overwritten. A fix creates a new one, with its own checksum.
3. Tests run on the final file, and the results record which file was tested.
4. What was not tested is written down as not tested.
5. Real user data never leaves private storage.

## What we learned

- **Opening a section is not the same as using it.** The useful findings came from completing real tasks, with the real buttons.
- **A person finds what tests do not look for.** A misleading title and an unclear import screen passed every automated check.
- **Promises need testing too.** The app offered to resume an interrupted session, but nobody had tried it from start to finish. It did not work, and it was fixed before publication.
- **Correct French is not enough.** Many Task 2 topics read well but asked only for opinions, while the exam asks for an experience. They were rewritten.
- **Ask where the content comes from first.** The original topics had no known source, so 120 new ones were written. Next time, that question opens the project.
- **Preparing the documents is also a review.** Checking each claim against the app revealed real defects.
