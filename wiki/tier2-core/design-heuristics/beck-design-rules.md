# Beck's Rules of Simple Design (Tier 2)

> **Tier 2** | Source: Martin Fowler, "Beck Design Rules", 2 March 2015 | Authority: established | Derives From: SWEBOK KA3, SWEBOK KA7, SWEBOK KA12

## Summary

Kent Beck's four rules of simple design are a priority list for the code that is open in front of you. Fowler's wording, which this wiki uses, is: the code passes the tests, it reveals intention, it contains no duplication, and it has the fewest elements that still do those three. Passing the tests outranks the other three.

Fowler points at the first edition of *Extreme Programming Explained*, page 57, for Beck's wording in the Simple Design practice, and at an earlier wording on page 109. The book was not read. The page numbers are his citations. Beck reviewed Fowler's post. The rule that matters from that review is below: when revealing intention and removing duplication actually conflict, which Beck recalled mainly in tests, write for the reader.

The rules do not set a coverage number, a line limit, or a license to extract on the first copy. KA5 sets coverage. The rule of three sets the timer for extraction. Metz sets the undo. Yagni is what "fewest elements" says about a future feature.

## Key Concepts

### The two lists

Use Fowler's priority order when deciding. Use the White Book list he records when the question is Beck's scope, including hidden duplication.

| Priority | Fowler's list | White Book list, as Fowler records it |
|----------|---------------|----------------------------------------|
| 1 | Passes the tests | Runs all the tests |
| 2 | Reveals intention | States every intention important to the programmer |
| 3 | No duplication | No duplicated logic. Hidden duplication counts. Parallel class hierarchies are his example |
| 4 | Fewest elements | Fewest possible classes and methods |

Page 109, as Fowler remembers it, dropped the test rule and split "fewest classes" from "fewest methods". He treats page 57 as the later, better list. Do not drop the test rule.

### What each rule requires

Passes the tests. The change does what it is supposed to do, and the tests are how you know. This matches KA7: start from green tests, refactor in small steps, stay green, and do not mix a behavior change into a structural change. It does not raise or lower KA5's coverage targets.

Reveals intention. A reader can see why the code is there. Names, and a structure that follows the idea, do that work. A comment carries a constraint the name cannot. PEP 8 still governs Python comments.

No duplication. Say each piece of knowledge once. Fowler treats the removal of duplication as a force that produces the design, not as a cleanup after the design is chosen. Hidden duplication counts. Two hierarchies that change together are duplication even when no two methods share a pasted body. DRY, from *The Pragmatic Programmer*, and SPOT, from *The Art of Unix Programming*, are the names he gives the same notion. Those books were not ingested and add no separate rule.

Fewest elements. Delete anything that does not help the first three rules. Extra types, extra parameters, and extra extension points added so a future requirement can plug in are the usual surplus. Fowler says that surplus was sold as flexibility and usually made change harder. That is the same refusal as yagni.

### Intention and duplication

The two middle rules correct each other. Fowler does not treat their relative order as important. Copying a block so each copy can have a clarifying name often hides a missing concept. Find the concept and name it once.

Beck's exception, from the review Fowler incorporated: when the rules really conflict, and he could recall that mainly in tests, empathy for the reader beats a strict count of repeated tokens. A test may repeat its setup when that repetition is what makes the case readable. Production code does not get the same exemption. Foord's page and the Flowers testing page already say this for tests.

### What the rules are for

They are checkable on the current change. Fowler quotes Beck's point that the real test of a design is cost, including delay, against benefit over the system's life, and that this can only be judged afterward, with the usual biases. The four rules are the check available before that. They are not a claim that a design which passes them is optimal. They are a claim that a design which fails them is already wrong in a way you can see.

Use them in any language. Fowler says he has. They are not an object-oriented specialty, even though the White Book list says "classes and methods". A function, a module, and a type are all elements.

## Agent Guidance

### Do

- Get the tests passing, then improve names and remove real duplication, then delete surplus.
- Treat two structures that must change together as duplication.
- Name the concept once when the third copy shows what the concept is.
- In tests, keep a repeated example when extracting it would hide the case.
- Remove an element that no current test exercises and that no reader needs in order to understand the rest.

### Do Not

- Do not refactor while the tests are red, and do not change behavior in the refactoring change.
- Do not add a class, a protocol, or a parameter so a future variant has a socket.
- Do not paste production logic twice in order to make each copy "clearer" when one name would do.
- Do not extract a test helper that exists so the test file looks dry and that forces the reader to reconstruct the case.
- Do not raise a coverage gate because the first rule says "the tests".
- Do not import rules from *Extreme Programming Explained* beyond the two lists Fowler records. The book was not read.

## Checklist

- [ ] Tests passed before the structural edit and pass after it
- [ ] The structural edit and the behavior change are not the same edit
- [ ] A reader can state the intention from the names and the structure
- [ ] Production knowledge that changes together has one home, including parallel hierarchies
- [ ] A repeated test was left repeated only because the reader needs to see the case
- [ ] Every class, function, and parameter serves a current test, a name, or real shared behavior

## See Also

- wiki/tier2-core/design-heuristics/overview.md
- wiki/tier2-core/design-heuristics/yagni.md
- wiki/tier2-core/design-heuristics/rule-of-three.md
- wiki/tier2-core/design-heuristics/wrong-abstraction.md
- wiki/tier2-core/design-heuristics/deep-modules.md
- wiki/tier1-sources/swebok-v4/ka07-maintenance.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/software-design-practices/foord-30-practices.md

## Source

Martin Fowler, "Beck Design Rules", 2 March 2015, https://martinfowler.com/bliki/BeckDesignRules.html, © Martin Fowler. Kent Beck reviewed the post. Fowler cites the first edition of Kent Beck, *Extreme Programming Explained*, pages 57 and 109; *The Pragmatic Programmer* for DRY; Eric S. Raymond, *The Art of Unix Programming*, for SPOT. Those books were not ingested. Summary in `references/design-heuristics/fowler-beck-design-rules.md`.
