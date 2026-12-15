# Shell / Bash profile

Identify the actual shell, version, supported syntax, operating system, and invoked programs. Shell scripts supervise other processes; evaluating only the script cannot prove the original rule for the whole runtime.

1. Inspect recursion through functions/scripts, sourced files, command substitutions, traps, subshells, and indirect commands; avoid opaque `eval` and document unresolved external calls.
2. Bound `for`, `while`, `until`, retry, polling, and input-reading loops with preset limits and an explicit exhaustion action. A timeout alone does not prove an iteration bound.
3. The shell and child programs may allocate or spawn processes after startup. Record observed allocation as a deviation and unknown behavior as unverified; a fixed script variable count is not proof of fixed memory.
4. Apply the one-page function measure as an adaptation; also make top-level workflows small and inspectable.
5. Use side-effect-free invariant tests and explicit recovery as adaptations; do not inflate assertion counts with no-op `test` commands. Distinguish application checks from shell assertions.
6. Minimize global variables, exports, temporary files, and mutable shared state. Quote expansions and bound input; use shell-specific features only when the target supports them.
7. Check command exit statuses and output, validate inputs, handle pipelines and cleanup failures deliberately. Do not rely solely on `set -e` for error handling; pipeline status and `pipefail` availability vary by shell.
8. Shell has no C preprocessor. Separately examine sourced scripts, generated commands, configuration branches, and environment-dependent behavior.
9. Literal C pointer restrictions generally do not apply to shell. Separately examine dynamic commands, sourced files, and child programs for unresolved control flow.
10. Run the target shell's syntax check and project-approved static analysis on applicable variants; capture diagnostic results, versions, and daily process. These checks do not establish termination or whole-process memory bounds.
