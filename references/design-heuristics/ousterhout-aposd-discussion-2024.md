# John Ousterhout — CS 190 discussion agenda, Winter 2024

> Captured: 2026-12-17 from https://web.stanford.edu/~ouster/cs190-winter24/lectures/aposd/
> CS 190, Winter 2024. A session agenda for discussing *A Philosophy of Software Design*.
> The page is a topic list plus two instructions. It is not a chapter digest. The assigned chapters were not read.
> The page states no license. Treat it as all rights reserved.
> Structured summary. Not a reproduction.

Read-only after ingest. Use this file only for what the agenda itself states. Do not fill the topic names with book text.

## Instructions on the page

Students read the book except chapters 19 and 20 before class. The page does not title those two chapters. Students are asked whether they have seen similar problems or solutions, and whether they have been given advice that contradicts the book.

## Topics named

Interface versus implementation. Deep and shallow classes. Abstraction. Temporal design versus information hiding. Dependencies. General-purpose versus special-purpose. Make code obvious. Tactical programming versus strategic programming, with the note that technical debt is another term for tactical programming. Define errors out of existence, with the note to use the idea judiciously because it is easy to take too far. Comments. Writing comments before code. Choosing names. What matters. Design it twice.

## What this adds to the 2018 notes

The 2018 notes already define interface, depth, abstraction, temporal decomposition, general-purpose design, and making two designs. This agenda shows those topics were still the course's reading of the book in Winter 2024.

Two statements are on this page and not in the 2018 notes file:

- Technical debt is another term for tactical programming. SWEBOK KA7 remains the wiki's definition of debt (principal and interest). This page does not define tactical or strategic programming beyond that equation.
- Define errors out of existence, used judiciously. The page gives no procedure. The Practical Go summary already records one application (a normal end should not be an error the caller interprets) and says not to delete checks.

The remaining topic names are not defined here. Do not treat "writing comments before code" or "make code obvious" as rules until a source that states them has been read.
