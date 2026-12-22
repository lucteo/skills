# Default C++ documentation style

Use this guide only when the project supplies no documentation style. These conventions govern presentation. Evaluate the contract separately.

## Comment format

- Place `///` comments immediately above the declaration. Match an established `//!` convention in the surrounding file.
- Leave a blank comment line between the summary and any details.
- Follow the project's line width. If the project uses `clang-format`, let it wrap comments at the end instead of wrapping manually. If neither is configured, wrap at 100 columns.

## Writing summaries

Prefer a single sentence fragment ending in a period. Use these openings when they read naturally.

| Declaration | Suggested opening |
| --- | --- |
| Class, struct or enum | "A..." or "An..." |
| Data member | "The..." |
| Constructor | "An instance..." |
| Query | "Returns..." |
| Action | A present-tense verb such as "Appends..." or "Removes..." |

## Wording and notation

- Put names, expressions and literals in backticks. Refer to parameters by name and cut filler such as "the given parameter".
- Prefer "iff" for equivalence. "If and only if" is also fine.
- Let the summary serve as the brief and include the result there. Avoid `@brief`, `@param`, `@tparam` and `@return` boilerplate.

## Contract clauses

Start each explicit clause on a separate line. Repeat the label for independent clauses.

| Clause | Prefix |
| --- | --- |
| Precondition | `/// - Requires:` |
| Postcondition | `/// - Postcondition:` |
| Type invariant | `/// - Invariant:` |
| Complexity bound | `/// - Complexity:` |

Prefer meaningful operation counts, such as predicate calls, when individual costs vary. Use short prose for other details, such as exception behavior.

## Examples

```cpp
/// Removes and returns the last sample.
Sample pop();

/// Removes and returns the last sample, or returns `std::nullopt` if empty.
std::optional<Sample> try_pop();

/// A half-open interval of sample indices.
class SampleRange {
public:
    /// An empty range beginning at `first`.
    explicit SampleRange(std::size_t first);

    /// Returns whether `i` belongs to this range.
    bool contains(std::size_t i) const;
};

/// Returns the number of samples in `stream`.
///
/// - Complexity: Linear in the number of samples in `stream`.
std::size_t sample_count(const SampleStream& stream);

/// An appointment schedule.
///
/// - Invariant: No two appointments overlap.
class Schedule {
public:
    /// Adds `appointment` and returns its identifier, or throws `Conflict` on overlap.
    ///
    /// - Requires: `appointment` starts during office hours.
    /// - Postcondition: Existing appointment identifiers remain valid.
    AppointmentId add(Appointment appointment);
};
```
