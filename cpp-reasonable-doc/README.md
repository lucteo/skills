# cpp-reasonable-doc

A skill for writing and reviewing C++ documentation. It helps callers answer two questions at the point of use. Is this call valid? What can I rely on afterward?

[Installation](../README.md#installation) · [Agent instructions](SKILL.md) · [Core rules](references/core-rules.md) · [Default style](references/default-style.md)

## Philosophy

**Document the contract, not the implementation.** A caller should be able to reason about a call without opening the function body. A good summary often says enough.

During review, the agent looks for small counterexamples. If a function promises the first match, two matching elements can reveal that it returns the last. The agent reports the discrepancy so you can decide whether the code or the promise needs to change.

## Examples

### Which match does the caller get?

**Before**

```cpp
/// Scans `values` in a loop looking for `key`.
std::optional<std::size_t> find_index(std::span<const int> values, int key);
```

**After**

```cpp
/// Returns the first index of `key` in `values`, or `std::nullopt` if absent.
std::optional<std::size_t> find_index(std::span<const int> values, int key);
```

The revised summary covers duplicates and missing keys. It stays accurate if the search algorithm changes.

### When is one line enough?

**Before**

```cpp
/// Removes and returns the last sample.
///
/// - Requires: The collection is nonempty.
/// - Postcondition: The collection contains one fewer sample.
Sample pop();
```

**After**

```cpp
/// Removes and returns the last sample.
Sample pop();
```

The summary already implies both clauses. If an empty call is supported, its outcome belongs in the contract.

```cpp
/// Removes and returns the last sample, or returns `std::nullopt` if empty.
std::optional<Sample> try_pop();
```

## Usage

The skill applies when generating C++ code or changing an existing contract, even if the signature stays the same. You can also ask for a focused review or edit.

> Use cpp-reasonable-doc to review queue.hpp. Find the smallest valid sequence of calls that contradicts a documented guarantee. Report findings without editing the file.

> Use cpp-reasonable-doc to document the new overloads. Explain when returned references become invalid. Leave the implementation unchanged.

## Project style

The [core rules](references/core-rules.md) apply in every project. The agent uses the first available style guide in this order.

1. The C++ documentation guide named in your project instructions.
2. `reasonable-doc-style.md` at the project root.
3. The bundled [default style](references/default-style.md).

A project guide replaces the entire default style and may add coverage exceptions. For example, you can specify which Doxygen tags to use and which declarations may omit a separate comment.

## References

- [Better Code, Chapter 2 — Contracts](https://stlab.github.io/better-code/chapter-2-contracts.html) explains local reasoning and how to keep contracts concise.
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/) emphasize clarity at the point of use and the role of the summary.
