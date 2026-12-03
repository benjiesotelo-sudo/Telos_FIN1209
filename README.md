# FIN1209 - Technical Analysis in Investment

Course workspace for FIN1209, Institute of Accounts, Business and Finance, FEU Manila.
Taught by Benjamin C. Sotelo.

## The course

Three units, 54 hours, elective. This semester covers Chapters 1 to 8 of the course text:
Lim, M. (2016). *The Handbook of Technical Analysis*. John Wiley & Sons.

Assessment weighting from the course booklet: class participation 20 percent, quizzes 30 percent, major examinations the balance.
Official delivery runs on Canvas; this repository is the preparation workspace.

## What is here

| Path | What it is |
|---|---|
| `TEMPLATE.md` | How to build the next chapter. Read it first. |
| `chapter-01/` | Chapter 1: both deck editions, the instructor's 26 page teaching plan, the students' lecture notes, and the in-class checks |
| `chapter-02/` | Chapter 2: both deck editions, the instructor's three page run card, the students' lecture notes, and the in-class checks |
| `chapter-03/` | Chapter 3: the same set as Chapter 2 |
| `chapter-04/` | Chapter 4: the lean deck, 79 slides with a picture beside every idea, in both editions, with the three page run card and the students' lecture notes. Its answer sheet and check audit are kept outside this repository |
| `chapter-05/` | Chapter 5: the lean deck again, 157 slides for a chapter nearly twice as long, in both editions. No run card or lecture notes |
| `chapter-06/` | Chapter 6: 191 slides in the teaching edition and 153 in the student edition, with the run card and the students' lecture notes |
| `chapter-07/` | Chapter 7: the teaching deck and the in-class activity. The book's figures are left out of the committed copy |
| `chapter-08/` | Chapter 8: both deck editions and a run card for each of its two classes. The book's figures are left out of the committed copy |
| `special-lecture/` | The special lecture on AI coding tools, Git and GitHub: three decks, each in both editions, and the prompts for the third |
| `build/` | The scripts that generate all of them |

The deck, the instructor's document and the lecture notes are three views of
one chapter, generated from the same content files. The lecture notes are what
students read to revise or to catch up.

**The instructor's document changed shape between the two chapters.** Chapter
1 has a 26 page teaching plan and it went unused; what the instructor needed
was pacing, and he ran out of time at Part 4 of 6. Chapter 2 ships three pages
instead: what each part costs in minutes, what to cut first, and what must
never be cut. See `chapter-02/README.md`.

## What is deliberately not here

Source material inherited from the previous course holder is not committed.
That includes the textbook PDF, the publisher's scanned chapters, the FEU course booklet, and the previous holder's own lecture decks and assessments.
Those are third-party copyrighted works and stay outside version control.
Answer keys for graded assessments are also kept out of this repository.

The textbook figures are third-party copyrighted works too, so they are not committed either.
The decks place them from `assets/figures/`, which is gitignored and absent here.
In the committed deck every figure slide renders a placeholder carrying the figure number, what the figure shows, the credit line and the speaker cue, so the chapter stays complete and rebuildable without the artwork.
See each chapter's own `README.md` for the command that builds each version.

The charts this course draws for itself are a different matter. They are ours,
so they are generated from code in this repository on every build and they are
in the committed deck and the committed lecture notes with their artwork in
place. They are lettered and credited separately from the book's figures, and
their data is invented rather than taken from any market.

## Teaching design

Slides are built for a class that includes students with ADHD:

- One idea per slide, never a wall of text.
- Every new term glossed in plain language, with a concrete example before the formal definition.
- A visible progress marker so students always know where they are.
- A two-question multiple choice check after every two or three new terms, with the answer revealed on the following slide.
- Where a term is being explained, a chart of it on the slide immediately after. Chapter 1 Part 1 is the pilot at nine charts; Chapter 2 draws eight across six parts, because that chapter comes with twenty six figures of its own.
- Every check answerable from the slides alone, with the answering slide ahead of the question. Chapters 1 to 3 each carry the audit that proves it.
