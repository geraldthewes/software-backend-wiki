# John Ousterhout — CS 190 modular-design notes (Winter 2018)

> Captured: 2026-12-17 from https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign
> Lecture notes for CS 190: Software Design Studio, Winter 2018. John Ousterhout.
> He assigns chapters 4–7 and 14 of *A Philosophy of Software Design* as the reading. Those chapters were not ingested. These notes are the public text this wiki uses for deep and shallow modules.
> The notes predate the July 2021 second edition. The second edition expanded the general-purpose chapter. This file is the 2018 statement, not that expansion.
> The page states no license. Treat it as all rights reserved.
> Structured summary. Not a reproduction. Course files named in the notes were not opened.

Read-only after ingest. Re-synthesize `wiki/tier2-core/design-heuristics/deep-modules.md` from this summary. The 2024 agenda is a separate file.

## Dependencies and the split inside a module

The notes ask how to minimize dependencies. Divide the system into modules that are relatively independent. Complete independence is the ideal and is not the reality: modules call each other, and some design decisions must be known outside the module that made them. A change can force the reader to understand parts of other modules.

He treats system complexity as the complexity of the worst module.

Split each module into:

- Interface: everything other modules must know. Formal parts are in the code (signatures, public variables). Informal parts are behavior, side effects, and usage constraints, and he says those can only be described with comments.
- Implementation: the code that keeps the interface's promises.

The goal is an interface much simpler than the implementation. A change that stays inside the implementation and off the interface does not touch other modules.

An abstraction is a simplified view that omits unimportant detail. The interface is the module's abstraction. The goal is a simple abstraction that still provides rich functionality.

## Deep and shallow

A deep class has a small interface and a lot of functionality, which means a lot of hidden information. His example of depth is the Unix file calls (open, close, read, write, seek): the caller uses a small set of operations while the implementation hides representation, allocation, directories, path lookup, permissions, scheduling, caching, and device differences.

A shallow class has a complex interface, or little functionality, or both. Calling it is not much easier than writing the body yourself. Shallow classes hide little. His example is a linked list. The notes also point at `User.java`. That file was not read.

Every class and every method adds complexity through its interface. The goal is a lot of functionality per unit of that complexity. A shallow class costs more to learn than it saves.

He says courses that teach "classes should be small" produce shallow classes. Classitis is that advice taken to the extreme: each class adds as little as possible on top of other classes. He names Java libraries as a bad case and does not list types. Size is not the main issue. He says classes of about 200 to 2000 lines are fine. Depth, meaning the power of the abstraction, is the important property. A simple interface matters more than a simple implementation.

## Information hiding

He credits David Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", and calls information hiding the most important idea in software design. A module encapsulates knowledge or a design decision. That knowledge stays in the module. The interface mostly does not reflect it. The benefits he names are a simpler interface (a deeper class) and the freedom to change the implementation without changing other classes.

Information leakage is the opposite. Implementation detail is exposed and other classes depend on it. Anything in the interface is leaked. Leakage can also be a back door that the interface does not show. Temporal decomposition is a common cause: the code's structure follows the order in which operations run.

Using classes does not by itself hide information. Private variables can still leak. When knowledge is leaked, bring it back into one place. A somewhat larger class often makes that possible.

Questions he gives:

- What does this class do that no other class does?
- What knowledge does it use to do that?
- What is the smallest part of that knowledge the interface must expose?

## Somewhat generic, not a pile of unused features

He asks whether a new class should be general-purpose or special-purpose. Special-purpose means doing only today's exact task. General-purpose means covering a range that might appear later. His advice is "somewhat generic": capabilities match current needs, and the interface is general enough to serve uses besides today's one caller. He says that produces a simpler and deeper interface than a special-purpose shape. He mentions an example from a text-editor project and does not describe it on this page.

Questions:

- What is the simplest API that covers all current needs?
- In how many situations will this method be used?
- Is the API convenient for those current needs?

## A new layer has to be a new abstraction

Each layer's abstraction should differ from the layer above it and the layer below it. A pass-through method is a red flag.

Decide what is important and design the interface around that. Focus on what is done most often.

- If one task is repeated, design the API around that task. Better: do it without a separate call.
- If several tasks are not identical, find what they share and design the API for the shared part.
- An API for a rare feature is acceptable when the common path does not require the caller to know about it.

He calls Java I/O a bad example. He calls Unix and Linux device-independent I/O a good one: before Unix, files and each device had different calls and different names; Unix gave devices names in the file system and one access shape (open, read, write, seek, close), with device-specific operations on one extra call. The notes include a signature for that extra call. The signature is not copied here.

## How far to plan, and who suffers

On building past today's need: prefer a general-purpose facility when that is reasonable, and do not get carried away. Do not add specific features that are not needed now; they can be added later. When a new feature or a more general architecture is actually needed, do that work immediately instead of hacking around the old shape.

He calls the next idea the martyr principle. The author of a module takes the hard problem, solves it completely, and leaves other people an easy call. Pull complexity down into the module so a few authors carry it instead of every caller. A simple API matters more than a simple implementation. Solve the problem rather than handing it back: handle error conditions rather than throwing them to the caller, and avoid configuration parameters ("voodoo constants") whose correct value the author does not know. If the author cannot choose the value, he asks how a user or an administrator would.

## Method length

Shorter methods are generally better. Split only when the split is clean, which means the pieces are not tied together by dependencies. He says a long method is sometimes right and points at `TransportDispatcher.cc`, whose method is made of relatively independent pieces. That file was not read.

## How he tells students to apply this

Applying the ideas while writing is hard at first. Make two designs and compare them. Pick one and write code. Watch for red flags. Revise. Use code review.

## Conflicts to keep visible

| Notes say | Wiki rule |
|-----------|-----------|
| Classes of about 200–2000 lines are fine | A size range, not a target and not a gate. KA3 cohesion and SOLID SRP still split a module that has two reasons to change. Foord's 30-line and 500-line figures stay prompts to look, not gates |
| Shorter methods are generally better; split only when the pieces are independent | Same resolution. Do not carve a coupled body into pass-throughs to shorten it |
| Handle error conditions rather than throw | Invalid input still fails visibly in library code. "Define errors out of existence" is a 2024 agenda item with an explicit warning not to overuse it. See `ousterhout-aposd-discussion-2024.md` and the Practical Go page. Do not catch and discard a real failure |
| Informal interface facts belong in comments | PEP 8 still decides Python comment style. Comment the constraint, the side effect, or the why. Do not restate the signature |
| He disagrees with *Clean Code* on method length and comments (book page, comparison unread) | Do not import either side of that unread comparison. Depth and PEP 8 are the working rules |
| Somewhat generic interfaces | Yagni still forbids a capability with no caller. See `fowler-yagni.md` |
