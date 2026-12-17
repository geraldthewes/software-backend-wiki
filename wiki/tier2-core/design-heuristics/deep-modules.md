# Deep and Shallow Modules (Tier 2)

> **Tier 2** | Source: John Ousterhout, CS 190 notes and the public book page | Authority: established | Derives From: SWEBOK KA3

## Summary

A deep module has a small interface and a lot of functionality behind it. A shallow module costs the caller almost as much to learn as the implementation would have cost to write. Ousterhout treats depth as the practical test of information hiding: the interface hides a design decision, so a change to that decision stays inside the module.

This page is his Winter 2018 course notes for the modular-design chapters of *A Philosophy of Software Design*, plus what his book page and his Winter 2024 course agenda actually say. The book was not read. The second-edition extract was not read. Do not attribute chapter prose, examples, or rules to the book beyond the sentences those public pages contain.

KA3 already requires an interface simpler than the implementation and a module that hides a decision likely to change. This page adds the depth test, the ban on pass-through layers, and the limit on how general the interface may be.

## Key Concepts

### Depth

| | What the caller must know | What stays inside |
|--|---------------------------|-------------------|
| Deep | A small set of operations and the behavior they promise | The decision, the mechanism, and the special cases |
| Shallow | An interface about as large as the body, or a body that does almost nothing | Little or nothing |

His deep example is Unix file I/O: open, close, read, write, and seek. Behind them sit representation, block allocation, directories, path lookup, permissions, scheduling, caching, and device differences. His shallow examples are a linked list, and Java I/O built by stacking wrappers that each add little. He also points at a course file `User.java`. That file was not read.

Every class and every method spends complexity on its interface. Depth is functionality gained per unit of that cost. If learning the interface takes longer than writing the body, the module is shallow.

He calls the extreme of "classes should be small" classitis: each type adds the least possible behavior on top of other types. He says size is not the main question, and that classes of about 200 to 2000 lines can be fine. That range is his remark. It is not a target. A module with two reasons to change is still split, whether it has 50 lines or 1500. A deep module is not split into pass-throughs to make the files shorter.

Shorter methods are generally better in the notes. Split only when the pieces do not depend on each other. A long method of independent pieces can stay. He points at `TransportDispatcher.cc` for that case. The file was not read. Foord's 30-line prompt still means "look". It does not mean "carve".

### Interface and information hiding

The interface is everything another module must know. Signatures and public variables are the formal part. Behavior, side effects, and usage constraints are the informal part, and the notes say comments are where those informal facts are written. PEP 8 still decides Python comment style: say why, and say the constraint the signature cannot show. Do not restate the code.

The implementation is the code that keeps those promises. A change that does not alter the interface does not spread.

He credits Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules". KA3 is the wiki's statement of that idea. Questions from the notes:

- What does this module do that no other module does?
- What knowledge does that require?
- What is the least of that knowledge the interface must expose?

Information leakage is detail other modules depend on. Anything on the interface is leaked, and leakage can also be a back door the signature does not show. Temporal decomposition is a common form: the structure copies the order of operations, so every caller learns the sequence. Private fields do not prevent leakage if other code still has to know the sequence or the representation. When knowledge has leaked, put it back in one module. A slightly larger module is often how.

System complexity, in the notes, is the complexity of the worst module. Improve that module. Do not average it away across a pile of thin wrappers.

### A new layer is a new abstraction

Each layer's idea must differ from the layer above and the layer below. A pass-through method is a red flag: it forwards a call and adds no decision.

Design the interface around the task callers actually repeat. Prefer doing that task inside the module so the caller does not invoke the steps. When several tasks differ, put the API on what they share. A rare option may exist when the common call does not mention it.

Unix device files are his picture of the shared API: one set of operations for files and devices, with device-specific work on a separate call the common path does not need. Java's stack of stream classes is his picture of the opposite.

### How general

"Somewhat generic", as the notes use it: the capabilities are the ones current callers need, and the interface is not shaped around one caller's incidental details. He says that kind of interface is simpler and deeper than a special-purpose one.

Do not add specific features nobody needs yet. Add them when a real caller appears. When a real caller shows that the current shape can only be extended by a hack, replace the shape in that change. Do not leave the hack in place. Yagni is the other half: an unused method or an unused parameter is not "somewhat generic". It is a presumptive feature, and it is also the unused extensibility Fowler says gets in the way.

The book page says the second edition (July 2021) expanded chapter 6, "General-Purpose Modules are Deeper", and added a chapter "Decide What Matters", which the page describes as separating what is important from what is not. Those chapters were not read. The 2018 notes already say to decide what is important and to design the interface around the frequent case. Use the notes. Do not invent the chapter.

### Errors and comments, limited to what was read

The 2018 notes say to handle the hard condition inside the module rather than throw it back to every caller, and to avoid a configuration parameter whose right value the author cannot choose. The 2024 agenda lists "define errors out of existence" and says to use it judiciously because it is easy to take too far. The agenda gives no procedure.

Working rule: invalid input still fails visibly. A case that is the normal end of the operation can be designed out of the error channel. The Practical Go page is the existing example, and it says not to delete the check. A missing production secret, a failed authorization, or a broken dependency is not a normal end. Do not catch those and continue. Hosts, ports, and credentials stay configuration under the 12-factor page. A constant the module can honestly choose does not become a caller parameter.

The book page says he disagrees with *Clean Code* on method length and on comments. The comparison was not read. Do not import either book's comment rules from that sentence. PEP 8 and the informal-interface point above are the working comment rules. The 2024 agenda also names "writing comments before code" and "make code obvious" without defining them. They are not rules on this page.

The 2024 agenda equates technical debt with tactical programming and does not define either term beyond that. KA7 remains the definition of debt.

### Applying it

For a non-trivial module, make two designs and compare them. Keep the one whose interface is smaller for the same behavior. Write that one. Watch for pass-throughs, leakage, temporal decomposition, and classitis. Revise while the tests stay green. Review is part of the loop the notes name, not a later surprise.

## Agent Guidance

### Do

- Ask whether the caller can perform the task without knowing the steps inside.
- Hide one design decision in the module that uses it, and keep that decision off the interface.
- Give each new layer a different abstraction from the layers it sits between.
- Shape the interface so today's callers share it, without implementing tomorrow's feature.
- Make two designs when the first sketch is a chain of wrappers.

### Do Not

- Do not add a function whose body is the one call the caller could have written.
- Do not split a cohesive module only to land inside a line range.
- Do not keep a 1000-line module that has two reasons to change because a range in the notes allows it.
- Do not throw a routine end-of-input at the caller when the interface can define that end as a normal result.
- Do not swallow an invalid input or a failed dependency to satisfy "handle errors inside".
- Do not describe unread chapters, the second-edition extract, or the named course files.

## Checklist

- [ ] The interface is simpler than the implementation
- [ ] The module has one unique responsibility, and the knowledge for it is not repeated outside
- [ ] No pass-through method exists only to forward a call
- [ ] A new layer would be describable without repeating the layer below
- [ ] Capabilities match current callers; the interface is not a single caller's incidental shape
- [ ] Informal constraints and side effects are written down; the comment does not restate the signature
- [ ] Invalid input still fails visibly; a normal end is not an error; real failures are not discarded
- [ ] Two designs were compared when the module is more than a single obvious function

## See Also

- wiki/tier2-core/design-heuristics/overview.md
- wiki/tier2-core/design-heuristics/yagni.md
- wiki/tier2-core/design-heuristics/wrong-abstraction.md
- wiki/tier1-sources/swebok-v4/ka03-design.md
- wiki/tier2-core/solid-principles/srp.md
- wiki/tier2-core/solid-principles/isp.md
- wiki/tier3-working/software-design-practices/nsls-ii-principles.md
- wiki/tier3-working/golang-production/practical-go.md
- wiki/tier1-sources/python-peps/pep-008-style.md

## Source

John Ousterhout, "Modular Design", lecture notes for CS 190, Winter 2018, https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign. The notes assign chapters 4–7 and 14 of *A Philosophy of Software Design*; those chapters were not read. John Ousterhout, software-design book page, last updated on the page 16 November 2021, captured 2026-12-17, https://web.stanford.edu/~ouster/cgi-bin/book.php. Second edition, July 2021. The extract PDF was not fetched. John Ousterhout, CS 190 discussion agenda, Winter 2024, https://web.stanford.edu/~ouster/cs190-winter24/lectures/aposd/. David Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", as cited by the notes; the paper was not ingested. Summaries in `references/design-heuristics/ousterhout-book-page.md`, `ousterhout-modular-design.md`, and `ousterhout-aposd-discussion-2024.md`.
