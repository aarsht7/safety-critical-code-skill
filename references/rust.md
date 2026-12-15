# Rust profile

Treat these as Rust adaptations of the C baseline unless a literal construct is present. Establish the target, `std`/`no_std`, allocator, panic strategy, and features.

1. Examine direct and mutual recursion, trait-object calls, closures, and panic/unwind paths for analyzable control flow. A safe type signature alone does not prove an acyclic call graph.
2. Establish static maxima for `loop`, `while`, iterators, and retries; check iterator termination and counter overflow. An intentional perpetual task needs a nontermination argument.
3. Inspect `Vec`, `String`, `Box`, `format!`, cloning, allocator-backed collections, libraries, and failure paths for allocation after initialization. `no_std` or absence of explicit `alloc` in the changed file is not proof of no runtime allocation.
4. Apply the page measure to functions, methods, and substantial closures.
5. Count useful, side-effect-free assertions and define recovery. `debug_assert!` can be removed in optimized builds; `assert!` normally panics rather than returning an error. Use explicit `Result`/validation when recovery is required.
6. Minimize bindings, borrow lifetimes, interior mutability, and unsafe shared state.
7. Validate ranges, lengths, indices, and inputs at boundaries. Check or propagate `Result` and `Option`; review `unwrap`, `expect`, and intentionally ignored results for defined failure behavior.
8. The C preprocessor rule is not literal Rust. Separately review `macro_rules!`, procedural macros, feature flags, and `cfg` variants for analyzability and coverage.
9. Inspect raw-pointer/unsafe dereferences and actual `fn` pointers against the applicable pointer policy. Separately analyze references, closures, and trait-object dispatch; they are not all C function pointers, and borrow checking does not prove call-graph or timing properties.
10. Run project-approved `cargo check`/build and lint or static-analysis tools with strict warnings for relevant targets and features. Clippy or successful compilation alone is not a proof of bounded execution, no allocation, or a daily process.
