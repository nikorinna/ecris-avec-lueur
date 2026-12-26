# Case study

**How can a learning difficulty become a practice that an adult can sustain, review and improve?**

Écris avec Lueur is my answer for one situation: learning to write in French, as an adult, and preparing for the written part of the TCF Canada.

| | |
|---|---|
| **My role** | Concept, product and learning design, creative direction, manual testing, project management and final decisions |
| **How it was built** | AI-assisted development, with shared work described in [who did what](DEVELOPMENT_PROCESS.md#who-did-what) |
| **Result** | A free app in a single file, with a separate bank of 120 practice exercises |
| **Status** | First public edition, December 2026 |

## Where my questions come from

I taught History to children, teenagers and adults, and later moved into school guidance. That work left me with a habit: before looking for an answer, I try to understand what is getting in the way.

Studying in English, and later learning French, gave me the other side of the desk. Today I work in marketing and communications, where the question is similar: what helps people understand something, and use it?

So when I found something difficult in French, I asked what I would have asked about a student. What do I need first? How do I practise this regularly? What do I do with a correction? What keeps going wrong, and why?

## A specific difficulty

I sat the TCF Canada three times. The written test has three tasks and lasts 60 minutes. [1] In my first two attempts, I spent too long on tasks 1 and 2 and reached the third with about 15 minutes. Knowing the rules was not enough. I needed to practise finding ideas, writing and revising with more ease.

While I prepared, I practised with my teachers, did the homework they gave me, and researched study portals and other resources. Little by little, I learned how the test is organised and what kind of instructions to expect. Sitting the exam showed me what I still needed to strengthen.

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

## Two ways to practise

The routine led to two ways of practising. On ordinary days, I wanted to work on one task, stop and come back later. On other days, I wanted a full simulation: three tasks, 60 minutes and no help.

The app keeps both, because building a skill and managing time under pressure are different kinds of practice.

My training in pedagogy and didactics, and my experience as a student, influenced the design decisions. The features themselves took shape in [shared work](DEVELOPMENT_PROCESS.md#who-did-what), from what I needed and from what we learned by testing.

## From need to decision

| What I needed | What we decided | In the app | What it can't do |
|---|---|---|---|
| To practise on ordinary days | One task is enough | Single tasks and drafts to come back to | Drafts stay on one device |
| To write against the clock | Rehearse the conditions, not only the content | A full session with a 60-minute countdown, or one task with a stopwatch, with word limits and hidden aids | It is not an official simulator |
| To use a correction, not only read it | Fewer points, in a fixed order | The request asks ChatGPT for three priorities | The answer comes from ChatGPT, and the app can't check that you apply them |
| Feedback that fits the moment | Two depths | Quick or detailed correction | It depends on ChatGPT, which can be wrong |
| To see what keeps going wrong | Look at many texts together | *Guide* and *Analyser* prepare the request | The analysis happens outside the app |
| To see change without trusting one score | Compare by task, over time | Progress charts | The scores are estimates |

*Guide* and *Analyser* are the part closest to what I used to do by hand. The app gathers all the saved texts and corrections and prepares a request, which the learner reads before deciding to share it. *Analyser* asks for a short overview. *Guide* asks for a full study guide, with a map of recurring mistakes, exercises and a plan. The request also asks ChatGPT to say when the data is not enough. The app prepares the question. It does not guarantee the answer.

## More is not always better

I always wanted to add one more thing. The harder and more useful work was deciding what to keep.

| What mattered | What we decided |
|---|---|
| Feedback a learner can trust | No automatic marks for texts inside the app. The learner asks for a fuller correction and can compare it with a teacher's |
| Steps that are easy to follow | One card with three numbered steps |
| Control over personal texts | No direct connection to an AI service. You see what you share, and you choose |

These choices came from several needs: organising my practice, managing my time, seeing what repeated, and what I knew from being a student myself. I also kept in mind that an AI can be wrong, so the app leaves room to compare and decide.

## The exercises

The 120 exercises of the public edition are a separate bank, developed with AI assistance. They follow the structure of the three tasks, and my experience of preparing for them helped to shape them. They are independent practice exercises, not official questions. More in [topics](TOPICS.md).

## What testing taught me

I tried earlier versions the way I would study: writing on my computer, asking for a correction, moving my work to my tablet and coming back to it later. What I noticed led to clearer titles and import screens.

Automated tests checked that the app did what it should. Using it showed me whether it made sense. I take that lesson to every project: a tool needs both.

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

The published version passed the automated checks described in [Testing](TESTING.md). I tested earlier versions by hand in Chrome, on a computer and an Android tablet. What has not been tested, and the [known limits](TESTING.md#known-limits), are on the same page.

I used earlier, private versions for my own study. During those months my writing went from B1 to B2. I was also taking classes and practising constantly, so I can't separate what the app contributed. It has not been tested with other learners, so there is no evidence yet about results with them.

More detail is in [Learning design](PEDAGOGY.md), [Development process](DEVELOPMENT_PROCESS.md) and [Technology](TECHNOLOGY.md).

## References

1. France Éducation international, [TCF Canada](https://www.france-education-international.fr/test/tcf-canada?langue=fr). Consulted in December 2026. Check the current rules before your exam.
2. OECD (2025), [*Trends in Adult Learning: New Data from the 2023 Survey of Adult Skills*](https://www.oecd.org/en/publications/trends-in-adult-learning_ec0624a6-en.html), chapter 3. Averages for the participating OECD countries and economies.
3. European Commission (2024), [*Europeans and their Languages*, Special Eurobarometer 540](https://europa.eu/eurobarometer/surveys/detail/2979). Fieldwork in September and October 2023, 26,523 people. The share for lack of time is the same as in 2012.
4. Collen, I., Henderson, L., Liu, M., O'Boyle, A. and Roberts, J. (2023), [*Languages Provision in UK Further Education*](https://www.thebritishacademy.ac.uk/publications/languages-provision-in-uk-further-education/), British Academy, literature review, pages 27 to 33.
