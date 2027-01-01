# Shell

**zsh doesn't split an unquoted `$var` into words.** `cmd $opts` passes `"-a -b"` as one argument. Use `${=opts}` or an array. (verified: zsh 5.9, 2026-11)

**In an interactive zsh, `!` inside double quotes triggers history expansion.** This bites agents that type commands into an editor's terminal pane: `"done!"` can fail with "event not found" or turn into a different command. Use single quotes, or `setopt no_bang_hist`. Scripts and `zsh -c` aren't affected. (verified: zsh 5.9, 2026-11)

**In zsh, a word starting with `=` expands to a command's path**, so `echo ====` fails with "==== not found". Quote it, or use `printf`. (verified: zsh 5.9, 2026-11)

**macOS (BSD) `sed` has no `\b` word boundary, and it fails silently.** `sed 's/\bfoo\b/bar/'` matches nothing and exits 0, so a rename looks done when it isn't. Use `perl -pi -e` for word-boundary edits. (verified: macOS 27 sed, 2026-12)

**zsh applies history-style modifiers to `$var:x`, even inside double quotes.** `"$ref:lib/x"` lowercases the value and drops the `l`, `"$sha:refs/heads/main"` loses the `r`, and `"$ref:src/x"` fails with "bad substitution". This breaks `git show "$ref:path"` and `git push origin "$sha:refs/heads/main"`, often with a confusing git error. Always write `"${ref}:path"`. bash doesn't do this. (verified: zsh 5.9, 2026-12)

**In zsh, an unquoted glob that matches nothing is an error, and the command doesn't run.** `grep -rn foo --include=*.md .` fails with "no matches found", because zsh tries to expand `--include=*.md` itself. Quote it: `--include='*.md'`. (verified: zsh 5.9, 2027-01)
