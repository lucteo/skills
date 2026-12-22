---
name: cpp-reasonable-doc
description: "Write, update or check C++ declaration documentation in Dave Abrahams' contract-oriented style. Use when explicitly requested, when generating new C++ code, and when changing an existing C++ contract, even if the signature stays the same."
---

# C++ Reasonable Doc

Document the contract, not the implementation. A caller should be able to reason about a use from the declaration and its documentation alone.

## Select the rules

Always read [Core rules](references/core-rules.md). Apply them in both writing and review. Resolve bundled references relative to this skill.

For each project, use the first applicable style guide in this order.

1. The C++ documentation guide specified in applicable project instructions.
2. `reasonable-doc-style.md` at the project root.
3. The bundled [Default style](references/default-style.md).

Read only the selected style guide. A project guide replaces the entire default style, including on points it leaves open. Apply any additional coverage exceptions it specifies when writing and checking documentation. The core contract rules still apply.

If a named guide is inaccessible, report that limitation before using the next available guide. For a standalone snippet, use the bundled style unless the user supplies a guide.

## Choose the scope

- **New C++ code.** Document each new entity covered by the core rules as you write it, including in generated snippets.
- **Existing C++ code.** Compare the old and intended contracts. Update the documentation for affected entities in the same change, even when only a body changes. For example, changing a lookup from the first match to the last changes its contract. Replacing a loop while preserving every guarantee needs no documentation change.
- **Explicit documentation request.** Cover the requested declarations, files or changes. Keep unrelated code and comments untouched. For a documentation-only task, leave behavior, names and signatures alone.

## Actively look for counterexamples

When writing or checking, try to disprove each substantive promise. Choose the smallest valid input or sequence of calls that could expose a difference. Predict the result, state changes and callbacks from the documentation alone, then trace the code or check tests.

- Try empty and single-element inputs, duplicates, equivalent elements and ties.
- Toggle flags, repeat operations, and consider aliasing, invalidation and rejected or failed mutations.
- Stop a callback early. Which later callbacks still run? Consider callbacks that reenter the operation or destroy an object before control returns.
- For concurrent operations, pause one participant between observable steps. What can another participant observe or do in that intermediate state? Check which phase establishes each guarantee, especially when accepting work, starting it and completing it are separate events.
- Check that the summary, conditions, examples and detailed prose agree with one another.

Choose cases relevant to the claim. A call outside the stated preconditions cannot refute a guarantee. A promised rejection is a valid case to check.

For example, joining `{"", "x"}` with `","` should produce `",x"`. An implementation that adds a separator only when the accumulated output is nonempty produces `"x"`. Report the input, promised outcome and observed or inferred outcome. Flag a possible code defect before weakening the contract.

## Keep the comment simple

Use counterexamples to check the contract. Include a case in the comment only if it reveals something a caller needs to know. When reviewing, flag redundant clauses and accept a summary alone when it conveys the contract.

## Write or check

**Writing.** Read the result at a representative call site. Verify each claim against the available evidence. Ask about any ambiguity that prevents a reliable comment.

**Checking.** Leave files unchanged unless fixes were requested. Group findings by violated rule, separating contract issues from style. Give the location, the problem and a concrete correction or question. Prioritize false promises and missing contracts over presentation. Report limits on what you could verify. If there are no findings, say so and identify the scope checked.
