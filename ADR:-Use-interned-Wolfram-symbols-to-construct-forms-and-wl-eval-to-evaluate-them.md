---
status: "accepted"
date: 2024-002-04
deciders: Jakub Holy, Thomas Clark
---

## Context and Problem Statement

We want writing Wolfram expressions in Clojure to feel natural and be productive, but also understandable. Wolfram is a huge language - being discoverable, with integrated docs is important for developer experience.

Currently, we can evaluate string Wolfram expressions, Wolfram expressions written in terms on Clojure data with symbols, and vars for these symbols. 

## Decision Drivers

* Seamless integration into Clojure dev experience
* Predictable, understandable behavior
* Efficiency

## Considered Options

### Wolfram expressions as symbols

Ex.: `'(Plus 1 2); => Plus[1,2]` 

Pros: This works out of the box

Cons: No help from the IDE. Including variables is cumbersome - we need to switch to backtick and unquote+quote to avoid namespaced symbols:

```clj
(def two 2)
(wl/eval `(~'Plus 1 ~two))
```

### Wolfram expressions using vars, where functions automatically evaluate themselves via Wolfram Kernel

Ideally, we would like to have Wolfram functions that behave like first class citizens in Clojure and can simply be called, just like Clojure functions:

```clojure
(is (= 2 (Plus 1 1)))
```

This has been implemented by interning Wolfram symbols as Clojure vars where the value is a "proxy function", which executes by calling Wolfram with its name and arguments. But there are two problems with this:

1. It doesn't work for non-fuction symbols such as `Pi` (e.x.: `(Plus 1 Pi)`, or functions used as arguments (in Clojure terms, something like `inc` in `(map inc ...)`; not sure if this is ever done in Wolfram). This is because these wouldn't be symbols that Wolfram can understand, but anonymous Clojure functions. Given the nature of Wolfram, there is no clear distinction between a function and non-functions, as we have in Clojure, so trying to make them behave differently is impossible.
2. Nested function calls would make corresponding number of Wolfram invocations instead of just one, which is inefficient. E.g. `(Plus 1 (Plus 2 3))` would call Wolfram fist for 2+3 then for 1+5.

### Wolfram expressions using vars, with explicit evaluation

We 

## Decision Outcome

Chosen option: "{title of option 1}", because
{justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force {force} | … | comes out best (see below)}.

<!-- This is an optional element. Feel free to remove. -->
### Consequences

* Good, because {positive consequence, e.g., improvement of one or more desired qualities, …}
* Bad, because {negative consequence, e.g., compromising one or more desired qualities, …}
* … <!-- numbers of consequences can vary -->

<!-- This is an optional element. Feel free to remove. -->
### Confirmation

{Describe how the implementation of/compliance with the ADR is confirmed. E.g., by a review or an ArchUnit test.
 Although we classify this element as optional, it is included in most ADRs.}

<!-- This is an optional element. Feel free to remove. -->
## Pros and Cons of the Options

### {title of option 1}

<!-- This is an optional element. Feel free to remove. -->
{example | description | pointer to more information | …}

* Good, because {argument a}
* Good, because {argument b}
<!-- use "neutral" if the given argument weights neither for good nor bad -->
* Neutral, because {argument c}
* Bad, because {argument d}
* … <!-- numbers of pros and cons can vary -->

### {title of other option}

{example | description | pointer to more information | …}

* Good, because {argument a}
* Good, because {argument b}
* Neutral, because {argument c}
* Bad, because {argument d}
* …

<!-- This is an optional element. Feel free to remove. -->
## More Information

{You might want to provide additional evidence/confidence for the decision outcome here and/or
 document the team agreement on the decision and/or
 define when/how this decision the decision should be realized and if/when it should be re-visited.
Links to other decisions and resources might appear here as well.}
