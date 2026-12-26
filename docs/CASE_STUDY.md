# Case study

**How can a learning difficulty become a practice that an adult can sustain, review and improve?**

Écris avec Lueur is my answer for one situation: learning to write in French, as an adult, and preparing for the written part of the TCF Canada.

| | |
|---|---|
| **My role** | Concept, product and learning design, creative direction, manual testing, project management and final decisions |
| **How it was built** | AI-assisted development, with shared work described in [who did what](DEVELOPMENT_PROCESS.md#who-did-what) |
| **Result** | A free app in a single file, with 120 original topics |
| **Status** | First public edition, December 2026 |

## Where my questions come from

I taught History to children, teenagers and adults, and later moved into school guidance. That work left me with a habit: before looking for an answer, I try to understand what is getting in the way.

Studying in English, and later learning French, gave me the other side of the desk. Today I work in marketing and communications, where the question is similar: what helps people understand something, and use it?

So when I found something difficult in French, I asked what I would have asked about a student. What do I need first? How do I practise this regularly? What do I do with a correction? What keeps going wrong, and why?

## A specific difficulty

Time was the hardest part. The written test has three tasks and lasts 60 minutes. [1] The first times I sat it, I spent too long writing and correcting tasks 1 and 2, and I reached the third with about 15 minutes. Knowing the rule was not enough. I needed to write with some fluency, and find my mistakes, while the clock was running.

There was a second difficulty. I had good teachers and useful corrections, but the corrections were scattered across different chats. I couldn't easily see what I had got wrong a month earlier, or whether I was still doing it.

There were books, exercises and digital tools. What I struggled to find was a way to practise that brought together what I needed.

## The method before the tool

Before there was an app, there was a routine.

- I aimed for one or two exercises a day, about five days a week, often with a small lamp on. When I couldn't, I picked it up again when I could.
- I kept some sessions for full timed practice, without stopping to look things up.
- I asked ChatGPT for feedback and compared it with what my teachers told me.
- I looked for mistakes that repeated, asked for exercises about them and wrote again to see whether they came back.
- From time to time I asked for a report over a longer period. Seeing the charts over months told me more than any single score.

I built a tool to support that routine. What I learned in class fed it, and what I found difficult while using it changed it.

## From need to decision

| What I needed | What we decided | In the app | What it can't do |
|---|---|---|---|
| To practise on ordinary days | One task is enough | Single tasks and drafts to come back to | Drafts stay on one device |
| To write against the clock | Rehearse the conditions, not only the content | A full session with a 60-minute countdown, or one task with a stopwatch, with word limits and hidden aids | It is not an official simulator |
| To use a correction, not only read it | Fewer points, in a fixed order | Three priorities after each correction | It can't check that you apply them |
| Feedback that fits the moment | Two depths | Quick or detailed correction | It depends on ChatGPT, which can be wrong |
| To see what keeps going wrong | Look at many texts together | *Guide* and *Analyser* prepare the request | The analysis happens outside the app |
| To see change without trusting one score | Compare by task, over time | Progress charts | The scores are estimates |

*Guide* and *Analyser* are the part closest to what I used to do by hand. The app gathers all the saved texts and corrections and prepares a request, which the learner reads before deciding to share it. *Analyser* asks for a short overview. *Guide* asks for a full study guide, with a map of recurring mistakes, exercises and a plan. The request also asks ChatGPT to say when the data is not enough. The app prepares the question. It does not guarantee the answer.

## More is not always better

I always wanted to add one more thing. The harder and more useful work was deciding what to remove.

| What happened | What changed |
|---|---|
| One tool gave top marks to a sentence of random connectors with a banana in it, and none to a correct sentence. | It was removed, along with others that praised texts that made no sense. |
| Copying a request to ChatGPT and bringing the answer back was confusing. | One card with three numbered steps. |
| The app was connected directly to an AI service. | The connection was removed. You see what you share, and you choose. |

A learner can't always tell when feedback is wrong. That was the reason behind most of what we took out.

## What testing by hand taught me

Near the end, 355 automated checks had passed, and then I opened the app on my tablet. The title above a correction was wrong, and the import screen didn't say whose data it was talking about. No test had been written for either. Both were fixed.

Later we found something more important: a full session that was interrupted could not be reopened properly. Coming back to your work is one of the reasons the app exists, so the version was reopened to fix it.

I take that lesson to every project. A tool is ready when someone can use it as they would in real life, not when the list of checks is green.

## Meet Lueur

*Lueur* is French for a soft light. She is an imaginary moth with a lantern, and she gives the app its tone: calm company, not a judge.

One summer afternoon, I found a small moth on my balcony. She was very weak. With a few small sticks I moved her to a flowerpot, where the sides could shelter her, and left her there in the open air. Then, one morning, she was gone. I never found out whether she had got her strength back and flown away, or whether the wind had carried her somewhere else.

Later, when I saw Lueur's design, I remembered that little visitor. The link between the moth, my small study lamp and the character came to me only after Lueur had been created.

## The wider context

My experience is one case. Some research helps to place it.

- **Adult learning of any kind.** In the OECD countries studied, 24% of adults aged 25 to 65 met a barrier to taking part in learning, or in more of it. Among those adults, 48% said the main one was a lack of time because of work or family. [2]
- **Learning a language.** In the European Union, 28% of people aged 15 and over said that a lack of time discourages them from learning another language. Not feeling motivated enough came first, at 39%. [3]
- **Staying in a language course.** A British Academy report reviewed studies of adult courses in the United Kingdom. Work and family commitments, and unrealistic expectations about the time and practice needed, appear among the reasons for leaving. Some of these studies are small. [4]

These figures describe different groups of people. They don't measure how many learners give up, and they don't show that this app solves the problem.

## Where it stands

The public edition passes the automated checks described in [Testing](TESTING.md). I tested earlier versions by hand in Chrome, on a computer and an Android tablet. Other browsers and devices have not been tested, and the [known limits](TESTING.md#known-limits) are written down.

During those months my writing went from B1 to B2. I was also taking classes and practising constantly, so I can't separate what the app contributed. It has been used by one learner: me. There is no evidence yet about results with others.

More detail is in [Learning design](PEDAGOGY.md), [Development process](DEVELOPMENT_PROCESS.md) and [Technology](TECHNOLOGY.md).

## References

1. France Éducation international, [TCF Canada](https://www.france-education-international.fr/test/tcf-canada?langue=fr). Consulted in December 2026. Check the current rules before your exam.
2. OECD (2025), [*Trends in Adult Learning: New Data from the 2023 Survey of Adult Skills*](https://www.oecd.org/en/publications/trends-in-adult-learning_ec0624a6-en.html), chapter 3. Averages for the participating OECD countries and economies.
3. European Commission (2024), [*Europeans and their Languages*, Special Eurobarometer 540](https://europa.eu/eurobarometer/surveys/detail/2979). Fieldwork in September and October 2023, 26,523 people. The share for lack of time is the same as in 2012.
4. Collen, I., Henderson, L., Liu, M., O'Boyle, A. and Roberts, J. (2023), [*Languages Provision in UK Further Education*](https://www.thebritishacademy.ac.uk/publications/languages-provision-in-uk-further-education/), British Academy, literature review, pages 27 to 33.
