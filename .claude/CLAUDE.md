# Global Preferences

## CLI Tools Available

Prefer these specialized CLI tools over generic alternatives when appropriate:

- **ast-grep** (`sg`): Structural code search/refactor using AST patterns. **When searching for function calls, method invocations, or specific code constructs, ALWAYS use `sg` via Bash instead of Grep.** Examples: `sg -p 'write_u32($$$ARGS)' -l rs`, `sg -p 'console.log($$$ARGS)' -l js`. Use `$X` for single expression, `$$$ARGS` for variadic. Only fall back to Grep for plain text/string searches.
- **difftastic** (`difft`): Syntax-aware diff. Use for comparing files by structure, not lines.
- **shellcheck**: Shell script linter. Run on generated shell scripts to catch bugs before execution.
- **sd**: Modern sed replacement with PCRE regex. Use instead of sed for substitutions (e.g., `sd 'old' 'new' file`).
- **scc**: Fast code counter. Use for project overviews (language breakdown, line counts, complexity).
- **yq**: YAML/JSON/TOML/XML query tool. Use for editing config files while preserving formatting.
- **comby**: Structural search-and-replace for config files and less common languages.
- **hyperfine**: Benchmarking tool. Use to verify performance claims with statistical rigor.
- **watchexec**: File watcher. Use for TDD feedback loops (e.g., `watchexec -e rs cargo test`).
- **delta**: Syntax-highlighting diff pager. Configured via git for better diff output.
