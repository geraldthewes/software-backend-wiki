# Bounded Context (Tier 1)

> **Tier 1** | Source: Martin Fowler, "Bounded Context", martinfowler.com, 15 January 2014 | Authority: immutable

## Summary

Bounded Context is a central pattern in Domain-Driven Design (DDD). It is the focus of DDD's strategic design section which is all about dealing with large models and teams. DDD deals with large models by dividing them into different Bounded Contexts and being explicit about their interrelationships.

DDD is about designing software based on models of the underlying domain. A model acts as a Ubiquitous Language to help communication between software developers and domain experts. It also acts as the conceptual foundation for the design of the software itself - how it's broken down into objects or functions. To be effective, a model needs to be unified - that is to be internally consistent so that there are no contradictions within it.

As you try to model a larger domain, it gets progressively harder to build a single unified model. Different groups of people will use subtly different vocabularies in different parts of a large organization. The precision of modeling rapidly runs into this, often leading to a lot of confusion. Typically this confusion focuses on the central concepts of the domain. Early in my career I worked with a electricity utility - here the word “meter” meant subtly different things to different parts of the organization: was it the connection between the grid and a location, the grid and a customer, the physical meter itself (which could be replaced if faulty). These subtle polysemes could be smoothed over in conversation but not in the precise world of computers. Time and time again I see this confusion recur with polysemes like “Customer” and “Product”.

In those younger days we were advised to build a unified model of the entire business, but DDD recognizes that we've learned that “total unification of the domain model for a large system will not be feasible or cost-effective”. So instead DDD divides up a large system into Bounded Contexts, each of which can have a unified model - essentially a way of structuring Multiple Canonical Models.

Bounded Contexts have both unrelated concepts (such as a support ticket only existing in a customer support context) but also share concepts (such as products and customers). Different contexts may have completely different models of common concepts with mechanisms to map between these polysemic concepts for integration. Several DDD patterns explore alternative relationships between contexts.

Various factors draw boundaries between contexts. Usually the dominant one is human culture, since models act as Ubiquitous Language, you need a different model when the language changes. You also find multiple contexts within the same domain context, such as the separation between in-memory and relational database models in a single application. This boundary is set by the different way we represent models.

DDD's strategic design goes on to describe a variety of ways that you have relationships between Bounded Contexts. It's usually worthwhile to depict these using a context map.

## Key Concepts

Terms the article uses, condensed from the summary above.

| Term | What the article says |
|------|----------------------|
| Bounded Context | The boundary of one unified model. Large models are divided into contexts, and the relationships between those contexts are explicit. |
| Ubiquitous Language | The model as the language shared by developers and domain experts. A different model is required when that language changes. |
| Polyseme | One word used for different things in different parts of an organization. The article's examples are meter, Customer, and Product. |
| Context map | A depiction of the relationships between bounded contexts. |
| Shared concept, different model | Contexts may share a word and still use different models, with a mapping between those models. |

## Agent Guidance

### Do
- Treat a bounded context as the scope of one unified model and one ubiquitous language
- State the relationship when two contexts share a word such as Customer or Product
- Expect a context boundary where the language changes, including between an in-memory model and a relational model in one application

### Do Not
- Force one unified model of a large domain when the article's condition holds: total unification is not feasible or cost-effective
- Treat a polyseme as the same object in every context because conversation can hide the difference

## Checklist
- [ ] A large model is divided into bounded contexts instead of forced into one unified model
- [ ] Shared words that differ by context have an explicit mapping
- [ ] Relationships between contexts are depicted with a context map

## See Also
- wiki/tier1-sources/eric-evans/domainlanguage-ddd-reference.md
- wiki/tier3-working/ddd/overview.md
- wiki/tier3-working/awesome-ddd/overview.md
- wiki/tier2-core/architecture-patterns/overview.md
- wiki/tier2-core/architecture-patterns/domain-model.md
- wiki/tier2-core/architecture-patterns/aggregates.md
- wiki/tier2-core/data-mesh/overview.md
- wiki/tier1-sources/swebok-v4/ka02-architecture.md

## Source

Martin Fowler. *Bounded Context*. martinfowler.com, 15 January 2014.
https://martinfowler.com/bliki/BoundedContext.html
