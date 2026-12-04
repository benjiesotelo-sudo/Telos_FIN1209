<h1 align="center">FIN1209</h1>

<p align="center">
  <img alt="course" src="https://img.shields.io/badge/course-Technical%20Analysis%20in%20Investment-0b1b2b">
  <img alt="chapters" src="https://img.shields.io/badge/chapters-8-f6c453">
  <img alt="school" src="https://img.shields.io/badge/FEU%20Manila-IABF-3ddc97">
</p>

<h3 align="center">Learn to read the market. One chart at a time.</h3>

<p align="center">
  <img src="docs/banner.jpg" alt="FIN1209 Technical Analysis in Investment: a painted classroom scene. The instructor points at a price chart with a head and shoulders, a breakout, Bollinger Bands and an oscillator while three students ask questions." width="100%">
</p>

## What it is

Prices leave tracks. This course teaches you to read them.

FIN1209 is the technical analysis elective of the Institute of Accounts, Business and Finance at FEU Manila, taught by Benjamin C. Sotelo.
This repository holds the course as it is actually taught: every chapter as a slide deck, with the notes and class materials that go with it.

- **Students:** open a chapter folder and download the Student Edition deck. Where a chapter has lecture notes, read those to revise or to catch up.
- **Teachers and the curious:** every deck is built by the scripts in `build/`, and `TEMPLATE.md` explains how a chapter is made.

## The chapters

| | Chapter | In the folder |
|---|---|---|
| 1 | [Introduction to the Art and Science of Technical Analysis](chapter-01/) | Both deck editions, lecture notes, teaching plan, in-class checks |
| 2 | [Introduction to Dow Theory](chapter-02/) | Both deck editions, lecture notes, run card, in-class checks |
| 3 | [Mechanics and Dynamics of Charting](chapter-03/) | Both deck editions, lecture notes, run card, in-class checks |
| 4 | [Market Phase Analysis](chapter-04/) | Both deck editions, lecture notes, run card |
| 5 | [Trend Analysis](chapter-05/) | Both deck editions |
| 6 | [Volume and Open Interest](chapter-06/) | Both deck editions, lecture notes, run card |
| 7 | [Bar Chart Analysis](chapter-07/) | Teaching deck, in-class activity |
| 8 | [Window Oscillators and Overlay Indicators](chapter-08/) | Both deck editions, a run card for each of its two classes |
| + | [Special lecture: AI coding tools, Git and GitHub](special-lecture/) | Three decks, each in both editions |

A deck comes in up to two editions. The teaching edition has the in-class checks, the reveals and the speaker notes. The Student Edition is the same deck without them.

## The course

Three units, 54 hours, elective. This semester covers Chapters 1 to 8 of the course text:
Lim, M. (2016). *The Handbook of Technical Analysis*. John Wiley & Sons.

Assessment weighting from the course booklet: class participation 20 percent, quizzes 30 percent, major examinations the balance.
Official delivery runs on Canvas; this repository is the preparation workspace.

## How a chapter is built

`build/` holds the scripts that generate every deck and document. `TEMPLATE.md` is the guide to building the next chapter. Read it first.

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
