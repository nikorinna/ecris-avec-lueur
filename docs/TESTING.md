# Testing

What was tested in Écris avec Lueur, on which version, and what has not been tested yet.

**Published version:** V48 RC13.2.2-P, 25 December 2026
**SHA-256:** `392a6a17488c92a5d7dbfc2980dfdd84fc87335040159bba51e6d34035ed960b`

## In short

| Kind of test | Who | Version | Result |
|---|---|---|---|
| Automated checks | Claude | Published version | 427 passed, none failed, 3 could not be verified |
| Independent review of the code, without a browser | ChatGPT | Published version | 26 of 26 of its own checks passed |
| By hand, on a computer | Nicole Venegas | An earlier version (`3aaa1d25…`) | The main path worked |
| By hand, on an Android tablet | Nicole Venegas | An earlier version (`ac04e6ce…`) | Moving, opening and keeping work worked |

Nicole also used earlier, private versions for her own study from June 2026. That is personal experience, not a formal test.

## Tests by hand

Done in Chrome, on versions earlier than the published one.

- **On a computer:** write and finish a Tâche 3 text, ask ChatGPT for a quick and a detailed correction, and create a backup.
- **On an Android tablet:** import that backup, open the reports with their corrections and charts, close the app and find everything again, and recover an unfinished draft.

These tests led to clearer titles and import screens. Those changes were then checked automatically.

## Automated checks

Run on the published file, in Google Chrome on Linux. They cover:

- saving, drafts and interrupted sessions
- backups, including those from earlier versions, and importing
- the correction steps, quick and detailed
- topics, labels, register and word ranges
- pasted text that could be unsafe
- progress charts
- layout at 1280, 390 and 360 pixels wide

The 3 checks that could not be verified belong to an older group about data safety.

The test scripts are not distributed. You can confirm that your copy is the tested file by comparing its checksum with the one above.

## Independent review

ChatGPT reviewed the published version by reading the code and testing parts of it separately, without a browser: time used, recovery of texts and protection of a draft. The author passed on these results. They are separate from the automated checks and should not be added to them.

## Not tested

- The published version, by hand
- Any version with other learners
- Firefox, Safari and Edge
- Phones, iPad and other tablets
- Printing
- Screen readers
- The quality of the answers that ChatGPT gives

## Known limits

- When a timed session is interrupted and reopened, the clock continues where it stopped. The time in between is not counted.
- *Guide* and *Analyser* include all saved reports, not a selection, and only the current correction of each text.
- Drafts are not included in a backup.
- When two copies of a report have the same text and current correction but different *earlier* corrections, merging keeps the copy in the browser and shows no conflict.

Automated checks show that the app behaves as designed. They do not show that corrections are accurate or that learners improve.
