# Core rules for C++ contracts

**Document the contract, not the implementation.** At a call site, a reader should be able to decide whether a call is valid and what can be relied on afterward without opening the body. An implementation can change while preserving that agreement. Would the comment survive the change?

**Write for the direct client.** Describe a public API in terms of observable behavior. For private helpers and data members, explain the assumptions, relationships and invariants that other code in the implementation relies on. For example, if a counter can temporarily lag behind the collection it measures, say when a reader can rely on it.

## Cover every entity in scope

By default, require one documentation comment per entity declared outside function bodies, including private members. Exclude namespaces. Each overload is a distinct entity. A forward declaration and its definition share a single contract. Put the comment where callers read the declaration, usually in the header. If the definition is the only declaration, document it there.

### When a separate comment is optional

Omit a separate comment in these common cases when the declaration, type or applicable interface already conveys the contract.

- **Constructors**, especially when there is only one. Document any surprising initial state, ownership transfer or input constraint. For overloads, explain distinctions that callers need to choose among them.
- **Destructors** with ordinary cleanup semantics. Document observable effects such as blocking until a worker finishes or rolling back an uncommitted transaction.
- **Defaulted members** (`= default`), such as copy and move operations or comparisons, when their semantics follow from the type's contract.
- **Overrides and interface implementations** when the documented interface contract fully describes the operation. This includes informal interfaces, such as a set of traits whose requirements are documented by the consuming template. Document any additional guarantees or meaningful differences.
- **Tests** when the name adequately describes the behavior being verified. Explain subtle expectations, unusual scenarios or assumptions that the name leaves unclear.

A project style guide may add further exceptions. For any exempt entity, skip boilerplate when writing and do not flag the absence of a separate comment during review. Keep non-obvious obligations and guarantees discoverable on the entity or its enclosing type. Check existing comments for accuracy even when optional.

## Establish the agreement

Read the declaration alongside a representative use. Check existing specifications, inherited contracts, definitions and tests where available. Use the implementation to check a promise. A loop's traversal order, a particular container or a caller's assumption alone cannot establish that promise.

If a documented guarantee conflicts with the code, show the discrepancy. Preserve the guarantee until intent is clear. Ask a focused question if the answer changes the contract. For example, if the specification promises the first match and the code returns the last, show an input with two matches. Silently changing "first" to "a" would weaken the API.

## Make the summary carry the meaning

- For a type, define the abstraction. For a member, constant or enumerator, give its meaning in that abstraction. For a constructor, describe the resulting object and its initial state.
- For a query, relate the result to the arguments and receiver. For an action, identify the affected object, the change and any result. Distinguish a returned copy from a mutation. Explain what a status or empty result means.
- Use the terminology established by the project, specification or relevant C++ concepts. Preserve distinctions that matter to callers. Supply units, bounds, formats or domain rules where the types leave them open.
- Check that the name, types and prose agree at the point of use. Flag misleading names or a design that resists a simple explanation. Keep design changes separate from documentation work.

## Keep implicit conditions implicit

Simplicity is a goal. Work out the full contract, then write the shortest clear summary that conveys it. The summary usually expresses the entire postcondition. Improve it before adding a separate clause.

Following [Making It Tractable](https://stlab.github.io/better-code/chapter-2-contracts.html#making-it-tractable), try deleting each extra clause. If removing a clause leaves a caller with the same clear understanding of valid calls and their effects, omit it. Count the signature, summary and established type or interface contracts as context. State subtle implications explicitly.

```cpp
/// Removes and returns the last element.
T pop_back_value();
```

A last element must exist. Removing it implies the size decreases by one and the other elements retain their values. Omit all three clauses. If an empty call instead returns a sentinel, say so in the summary. Iterator invalidation can also warrant explicit documentation because it does not follow from the change in size.

## Provide context when needed

**Explain why when it helps understanding.** Include motivation or domain knowledge when the purpose or behavior of an abstraction would otherwise be difficult to understand. When removing implementation details from API documentation, retain non-obvious design rationale and representation constraints in ordinary comments near the code they explain.

**Use examples sparingly.** Include a small example when it communicates an aspect of the contract more clearly than prose alone. Prefer improving the summary when that is sufficient.

## Questions for checking the contract

**What must already hold?** A precondition is the caller's responsibility. Cover relevant state, valid ranges, aliasing and semantic requirements on template arguments or callbacks. An input with a specified rejection outcome is part of the supported domain. A defensive check alone does not establish a promised error response.

**What follows from a valid call?** Account for relevant boundary cases, side effects, result ordering, ownership, lifetimes and invalidation. State what happens on failure, including exceptions and any guarantee about remaining state, when established. Prefer improving the summary before adding a separate postcondition.

**Does the claim go both ways?** For "P iff Q", check that P implies Q and Q implies P. If only one direction holds, state just that implication.

**What might callers assume?** Correct plausible misconceptions suggested by a name, type or familiar abstraction. State meaningful limits on guarantees. If any minimum may be returned, make clear that the choice among ties is unspecified. Verify that freedom before claiming it.

**What must survive a change?** Describe permitted sequences of operations and how identities, references or ordering carry across mutations. For example, distinguish the stability of surviving elements' indices from possible reuse of a removed element's index.

**Which representations are observable?** Document encodings, serialization formats and interoperability requirements that clients depend on. Link to an existing format specification when available. Keep private storage details out of the public contract.

**What stays true?** Put shared invariants on the type. Successful construction establishes them and operations preserve them at observable boundaries. Document requirements and guarantees specific to an operation on that operation. A schedule may promise disjoint appointments. Equal lengths of two private arrays belong in a maintainer comment beside the representation.

**Whose promises apply?** An override must support calls valid under the base contract and preserve its guarantees. Flag stronger requirements or weaker guarantees. Document meaningful refinements. For callbacks, distinguish what the algorithm supplies from what it requires of the callback.

**Can a caller infer the cost?** Document time or space complexity only when it is hard to infer from the operation and its types. A linear-time size query deserves a warning. A straightforward linear scan of an unsorted sequence usually needs none. Identify what is counted and define the input size. Qualify bounds that depend on argument types, such as the iterator category. Distinguish worst-case, average and amortized bounds when relevant. If the bound is uncertain, flag the question instead of promising one.

## Test the distinction

For a capacity limit, "Checks the sign bit and writes the field" leaves a caller guessing about rejection. These are two different agreements for the same signature.

```cpp
/// Sets the capacity to `n` and returns `true` if `n >= 0`. Otherwise returns `false` without changes.
bool set_capacity(int n);
```

```cpp
/// Sets the capacity to `n` and returns `true` if space permits.
/// Otherwise returns `false` without changes.
///
/// - Requires: `n >= 0`.
bool set_capacity(int n);
```

Only the first permits a caller to pass a negative value and rely on rejection. Choose wording from evidence.

## Primary sources

Adapted for C++ from [Better Code, Chapter 2, Contracts](https://stlab.github.io/better-code/chapter-2-contracts.html) on local reasoning and contract boundaries and the [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/) on clarity at the point of use and summary-driven documentation.
