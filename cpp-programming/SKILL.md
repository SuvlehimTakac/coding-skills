# C++ Programming Guidelines

- **KISS.** Optimize for human readability and review time. Avoid unnecessary abstractions and speculative functionality.
- **Error handling.** Do not use exceptions for expected business or input validation failures. Prefer explicit error results. Do not silently suppress programming errors or violations of internal invariants.
- **Monetary calculations.** Represent monetary amounts using scaled integers with sufficient precision for the business requirements. Define the scale as a named constant, e.g., `CURRENCY_PRECISION`. Represent percentage rates as integer basis points or use a finer integer scale when necessary. Use integer arithmetic instead of floating-point arithmetic. Round explicitly at the points required by the business logic.
- **Modifications.** Minimize changes to existing code. Do not introduce external dependencies without approval.
- **Testing.** P. Prefer data-driven tests for similar scenarios. Preserve and run existing regression tests. Prefer loading test inputs and expected results from external files. For data-driven tests, hardcode only file paths, not test data.
- **Function decomposition.** Keep functions focused on a single responsibility. Extract logically distinct operations into clearly named helper functions. Avoid deeply nested control flow. Do not sacrifice readability for fewer lines of code.
