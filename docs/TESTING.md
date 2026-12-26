# Testing

Results for **V48 RC13.2.2-P** (public edition), 25 December 2026.

SHA-256: `392a6a17488c92a5d7dbfc2980dfdd84fc87335040159bba51e6d34035ed960b`

**In short:** 427 automated checks passed on the final file, none failed and 3 could not be verified. The author tested earlier versions by hand, on a computer and an Android tablet. Several browsers and devices [have not been tested](#not-tested), and there are [known limits](#known-limits).

**The test scripts are not distributed.** They are kept in the private development repository, so this page reports their results but you cannot run them from here. You can check that your copy is the tested file by comparing its checksum with the one above.

## Which version was tested by whom

| Version | Checksum | What changed | Automated tests (Claude) | Independent review (ChatGPT) | By hand (author) |
|---|---|---|---|---|---|
| First test build | `3aaa1d25…` | | | | Computer |
| RC13.1-P | `ac04e6ce…` | Names each correction, quick or detailed | 355 passed | Yes | Android tablet |
| RC13.2-P | `6042ba48…` | Title follows the chosen correction. Clearer import screens | 390 passed | Yes | No |
| RC13.2.1-P | `e596c086…` | Two sentences about merging reports, and the version label | 390 passed | Checksum, packages and a reading of the code | No |
| **RC13.2.2-P** | `392a6a17…` | Interrupted sessions reopen. Time used is calculated in one place | **427 passed** | Yes, code only | No |

An older build, `abc8a2f8…`, was also reviewed by ChatGPT, together with its topics.

## Automated tests (Claude)

Run on the final file, in Google Chrome on Linux.

| Suite | Passed | Failed | Not verified |
|---|---:|---:|---:|
| Interrupted sessions and time used | 37 | 0 | 0 |
| Import screens match what the app does | 26 | 0 | 0 |
| Title follows the chosen correction | 9 | 0 | 0 |
| Public edition: topics, labels and layout | 31 | 0 | 0 |
| RC13.1: register (*tu* / *vous*) | 12 | 0 | 0 |
| RC13: Tâche 3 lengths and kind of correction | 13 | 0 | 0 |
| RC12: external review findings | 44 | 0 | 0 |
| RC11: correction request and added topics | 18 | 0 | 0 |
| RC10: quick and detailed correction, exercises | 87 | 0 | 0 |
| RC9: regression of the main flows | 126 | 0 | 0 |
| Earlier suite: data safety | 24 | 0 | 3 |
| **Total** | **427** | **0** | **3** |

The checks cover saving, drafts, backups from earlier versions, importing, the correction flow, unsafe pasted text, progress charts and layout at 1280, 390 and 360 pixels wide. Some checks were adapted when a later version changed a behaviour on purpose.

### Checked while preparing the documentation

On RC13.2.1-P, with invented texts. The code behind these functions is the same in the final version, except for the time used and the interrupted sessions.

| Check | Result |
|---|---|
| Two reports saved and one selected, then *Guide* and *Analyser* | Both requests contain the two reports. An earlier correction is not included |
| *Open ChatGPT* button | Disabled until the request has been copied |
| Long history (over 45,000 characters) | Copying is disabled. The texts are downloaded as a file, and the copied instructions do not contain them |
| Connections made by the app | None, except the typeface |
| Resume an interrupted session | Did not work: the start screen appeared instead of the text. Fixed in RC13.2.2-P |
| Duration of a timed session | Correct for the full session, which is the only one the timed mode offers. The calculation was wrong for a single task, a case that the screens do not allow. Corrected as well |

What ChatGPT answers to these requests has not been evaluated.

## Independent review (ChatGPT)

An independent review, with its own tools and without a browser. ChatGPT reported these results and the author passed them on. Claude did not repeat them, and ChatGPT did not run Claude's automated checks: it had no automated browser available. The two sets are separate and should not be added together.

| Version | What it checked |
|---|---|
| `abc8a2f8…` | Checksum. 31 of 31 of its own checks. The 16 Task 2 topics changed after its previous review |
| RC13.1-P | Checksum. The change to the notice and the menu. 31 of its own checks again, all passed |
| RC13.2-P | Same checksum in the app and both packages. JavaScript syntax. The changes since the previous version. An isolated test of the code showed that the title changes correctly between the quick and the detailed correction |
| RC13.2.1-P | Same checksum in all packages, and the ZIP files open without errors. Later, a reading of the code of *Guide* and *Analyser* |
| RC13.2.2-P | Checksum, JavaScript syntax and links between documents. The topics and accent exercises are identical to RC13.2.1-P. 26 of 26 of its own checks on isolated code, with simulated surroundings: time used, recovery of texts, topics and clock, and protection of a pending draft |

## Manual tests (Nicole Venegas)

By hand, in Chrome, on versions earlier than the final one.

**On a computer** (`3aaa1d25…`)

| Test | Result |
|---|---|
| Write a Task 3 text and finish it | Works |
| Quick correction with ChatGPT | Complete, saved |
| Detailed correction of the same text | Complete. The notice was confusing, so its wording was changed |
| Create a backup | Created, then used on the tablet. The version was not written down |

**On an Android tablet** (`ac04e6ce…`)

| Test | Result |
|---|---|
| Import the backup from the computer: 8 reports and 6 practised topics | Works. The screen was hard to understand, so it was rewritten |
| Open the quick and the detailed correction of a report | Both open. The title did not change with them, so it was fixed |
| Browse the imported reports and progress charts | Works |
| Close the app and open it again | The reports were still there |
| Leave a short text unfinished and reopen the file | The draft of ten words came back |

No correction was requested from ChatGPT on the tablet. The fixes that came out of these tests were checked automatically, not by hand.

## Not tested

- Firefox, Safari and Edge
- Phones, iPad and other tablets
- Printing
- Screen readers
- Use by other learners

This is a personal, educational project. These gaps are stated so that each person can decide.

## Known limits

- When a timed session is interrupted and reopened, the clock continues where it stopped. The time in between is not counted.
- *Guide* and *Analyser* include all saved reports, not a selection, and only the current correction of each text.
- Drafts are not included in a backup.
- When two copies of a report have the same text and current correction but different *earlier* corrections, merging keeps the copy in the browser and shows no conflict.

Automated checks show that the app behaves as designed. They do not show that corrections are accurate or that learners improve.
