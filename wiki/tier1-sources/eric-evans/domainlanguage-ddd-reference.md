# Domain-Driven Design Reference (Tier 1)

> **Tier 1** | Source: Eric Evans, Domain-Driven Design Reference, Domain Language, Inc., 2015 | Authority: immutable

## Summary

This document is meant as a convenient reference for those who know the principles of Domain-Driven Design (DDD). It does not contain full explanations of DDD or even of the terms and patterns covered. It is intended to be used as a complement to books and other resources available to those learning about DDD.

The DDD Reference contains a brief summary of every definition and pattern in Eric Evans’ 2004 book, plus three patterns that didn’t make it into the original book, which Eric now thinks of as part of his understanding of DDD.

All the patterns of the book, Domain-Driven Design: Tackling Complexity in the Heart of Software, Addison-Wesley 2004, are contained in this document in summary form. These summaries were extracted from the original text of the book, edited for brevity, but otherwise unmodified.

This text has been placed in the Creative Commons to encourage the creation of derivative works.

## Key Concepts

The DDD Reference provides concise, authoritative definitions of core Domain-Driven Design patterns including:

- **Bounded Contexts**: Logical boundaries within which a particular domain model is defined and applies
- **Ubiquitous Language**: A common language used by developers and domain experts to ensure clear communication
- **Aggregates**: Clusters of domain objects that can be treated as a single unit
- **Entities**: Objects defined by their identity rather than their attributes
- **Value Objects**: Objects that describe characteristics or attributes but lack identity

This reference supports the strategic design aspects of DDD, particularly important for large-scale systems where modeling complexity requires decomposition into manageable contexts with explicit interrelationships.

## Agent Guidance

### Do
- Use this page for the short definitions of bounded context, ubiquitous language, aggregate, entity, and value object
- Use the architecture-pattern pages when the task is to implement those terms

### Do Not
- Treat this reference as a tutorial. The source says it does not contain full explanations of DDD or of the terms it defines
- Let a Tier 3 reading list replace these definitions

## Checklist
- [ ] Bounded context is used as the boundary where one domain model applies
- [ ] Ubiquitous language is the shared language of developers and domain experts in that context
- [ ] Aggregate, entity, and value object are distinguished the way this reference defines them

## See Also
- wiki/tier1-sources/martin-fowler/martin-fowler-bounded-context.md
- wiki/tier3-working/ddd/overview.md
- wiki/tier3-working/awesome-ddd/overview.md
- wiki/tier2-core/architecture-patterns/overview.md
- wiki/tier2-core/architecture-patterns/domain-model.md
- wiki/tier2-core/architecture-patterns/aggregates.md
- wiki/tier2-core/architecture-patterns/repository.md
- wiki/tier1-sources/swebok-v4/ka03-design.md

## Source

Eric Evans. *Domain-Driven Design Reference*. Domain Language, Inc., 2015. Definitions summarized from *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2004, plus three later patterns.
https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf
Creative Commons Attribution 3.0 Unported License.
