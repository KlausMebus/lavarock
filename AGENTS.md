# Working on LavaRock

## .NET direction

- LavaRock is intended to use .NET. C# and F# are both options; use the language that best fits the code and its callers. Do not introduce both just to make the solution mixed-language.
- If the solution uses both languages, keep project dependencies explicit and shared APIs easy to call from either language. Prefer the solution's established SDK, tooling, and conventions once they exist.
- Keep changes focused. Confirm expected behavior, edge cases, and compatibility before making changes that are hard to reverse.

## Definition of done for features

- **Acceptance criteria:** Define the observable behavior before implementation. Include relevant edge cases and failure behavior.
- **Tests:** Add or update automated tests that demonstrate the acceptance criteria. For bug fixes, add a regression test when practical. Run the relevant tests and build, and report any checks that could not be run.
- **Documentation:** Update the documentation affected by the change in the same contribution. Document how to use the feature, configuration or compatibility changes, and any migration steps that matter to users or maintainers.
- **Architecture:** Add or supersede an ADR if the feature introduces or changes a hard-to-reverse decision.

Tests and documentation are part of delivering the feature, not follow-up work. If either does not apply or cannot be completed, explain why before marking the feature done.

## Architecture Decision Records (ADRs)

Use an ADR for consequential decisions that would be costly to reverse, such as a persistent data format, a public API contract, a major dependency, or a project boundary that commits the solution to a particular C#/F# split. Routine implementation choices do not need an ADR.

- Store records under `docs/adr/`, named `short-title-NNNN.md`.
- Include the status and date, the context and constraints, the alternatives considered, the decision and its rationale, and the consequences and trade-offs.
- Keep ADRs with the change they describe. When replacing an accepted decision, write a new ADR and cross-link it with the superseded record rather than rewriting the original rationale.
