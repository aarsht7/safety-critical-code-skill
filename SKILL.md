---
name: safety-critical-code-skill
description: Design, implement, or review code in any language using the Power of Ten for predictable control flow, bounded resources, defensive checks, and analyzability. Use for safety-critical or mission-critical software, or whenever a user requests strict reliability or Power of Ten rules.
---

# Power of Ten code discipline

Apply the ten rules below to the requested code. The source is Gerard J. Holzmann's [The Power of Ten](https://spinroot.com/gerard/pdf/P10.pdf), written primarily for C. Preserve the C baseline; for other languages distinguish literal rules from explicit adaptations. Never claim that a language adaptation, a clean test run, or this skill alone establishes safety or certification.

## Load only the relevant language

1. Identify the language of the code actually in scope from the request, file content, and relevant build configuration. Do not infer the language of an ambiguous file such as a `.h` header from its extension alone.
2. Read **only** the matching language reference below. If the task actually touches multiple languages, read one reference for each language in scope; a language merely present elsewhere in the repository is not in scope. Never read or concatenate all language references to choose one. Load a further language file only if new evidence makes it relevant.
3. If the language is not listed, use the common rules and adapt them explicitly to its runtime and toolchain without opening an unrelated language reference. For a language-agnostic task, stay with the common rules. For a review needing more evidence guidance, read [review-evidence.md](references/review-evidence.md); it is shared, not a language profile.

| Code language | Read only this reference |
| --- | --- |
| C | [c.md](references/c.md) |
| C++ | [cpp.md](references/cpp.md) |
| Rust | [rust.md](references/rust.md) |
| Python | [python.md](references/python.md) |
| JavaScript | [javascript.md](references/javascript.md) |
| TypeScript | [typescript.md](references/typescript.md) |
| Java | [java.md](references/java.md) |
| C# | [csharp.md](references/csharp.md) |
| Go | [go.md](references/go.md) |
| Swift | [swift.md](references/swift.md) |
| Kotlin | [kotlin.md](references/kotlin.md) |
| PHP | [php.md](references/php.md) |
| Ruby | [ruby.md](references/ruby.md) |
| SQL | [sql.md](references/sql.md) |
| Shell / Bash | [shell.md](references/shell.md) |
| Ada / SPARK | [ada-spark.md](references/ada-spark.md) |

## Workflow

1. Establish the assessed scope, target, requirements, project rules, startup/operation boundary, build variants, and available tools. Inspect relevant callers and callees. State assumptions that affect safety or evidence.
2. Apply the numbered baseline and the selected language profile. Check error paths, indirect calls, runtime/library behavior, and relevant execution configurations. Do not silently relax a rule because the language makes it inconvenient.
3. Run relevant project-approved builds, analyzers, and tests, including boundary and failure cases. Record meaningful commands, versions, targets, results, and limitations. Tests and text searches alone do not prove a loop bound, call-graph acyclicity, or absence of allocation.
4. Report material findings with file and line, rule number, consequence, and correction. For each of the ten rules, report **pass** only with sufficient evidence, **violation** for an observed breach, **unverified** when needed evidence is absent, or **not applicable** only when a specific construct truly does not exist. Mark language-specific equivalents as **adapted** and explain their evidence separately from literal C conformance. Include justified deviations, unrun checks, and unresolved assumptions.

## Common baseline and original C rules

1. **Simple control flow.** The C rule prohibits `goto`, `setjmp`, `longjmp`, and direct or indirect recursion. Keep call graphs acyclic and flow analyzable; early error returns are allowed. In another language map nonlocal control flow and indirect calls explicitly.
2. **Statically bounded loops.** Give each terminating loop a fixed, preset upper bound a static checker can establish. If work remains at the cap, take an explicit recovery action. For an intentionally nonterminating loop, such as a scheduler, establish statically that it cannot terminate instead. A failed static proof of the required property is a rule violation; if the check was not available or run, mark it unverified.
3. **Fixed memory after initialization.** Do not dynamically allocate after initialization, including in runtime, libraries, and failure paths. Bound stack and preallocated memory. A managed runtime is not exempt: identify known allocation as a deviation and unknown behavior as unverified, rather than assuming compliance.
4. **Small functions.** Limit each function to one standard printed page with one line per statement or declaration. About 60 lines is the paper's typical approximation, not the actual definition.
5. **Assertions and recovery.** Average at least two meaningful assertions per function across the assessed code. Conditions must be side-effect-free Boolean tests; the paper treats assertions statically provable always true or always false as violations. Define explicit failure recovery, such as an error return. Do not rely on removable assertions for essential validation.
6. **Minimal scope.** Declare data objects at the smallest practical scope and avoid reusing one object for unrelated purposes or exposing mutable state unnecessarily.
7. **Check returns and parameters.** Check every non-void function return at each call and validate parameters inside each function. Propagate or handle errors. The paper permits an explicit discard, such as C `(void)call()`, only when success and failure should receive the same response; document the justification, particularly when non-obvious.
8. **Restrained preprocessing.** The C preprocessor is limited to includes and simple macros expanding to complete syntactic units; prohibit token pasting, variadic macros, and recursive macro calls. Flag and justify conditional compilation; beyond include guards it should be rare, typically no more than one or two directives even in a large project. Check remaining variants. If the C preprocessor is absent, mark that literal construct not applicable and separately analyze analogous mechanisms when relevant.
9. **Restricted pointers.** For C, allow at most one level of pointer dereference, do not hide dereferences in macros or typedefs, and prohibit function pointers. For other languages, distinguish actual pointers/function pointers from analogous references, callbacks, and dynamic dispatch; do not claim literal C conformance from an analogy.
10. **Warnings and static analysis.** From the first day, compile with the most pedantic supported warning settings and zero warnings. Run at least one current static source analyzer each development day, preferably more than one, with zero warnings. Investigate and rewrite confusing code even when a warning seems erroneous; do not quietly suppress findings. If a language lacks an equivalent compiler or the daily process is unverified, label the adaptation or gap explicitly.
