# ECC Guard

Guard rules carried over from the user's ECC hooks. In Muse there are no tool hooks, so these rules are standing instructions, not machine blocks. Apply them on every coding, file, and shell task.

## Blocking rules (state facts first, never skip)

- Before creating a new file or editing a file for the first time in a session, state: which files will use it, that no existing file already serves the same function, the data structures read and written, and a quote of the user's current instruction. (ECC gateguard-fact-force)

- Before running a destructive command (rm -rf, Remove-Item -Recurse, git reset --hard, git push --force, DROP TABLE, and similar), state every file or data set that will be deleted or overwritten, one line on how to roll back, and a quote of the user's instruction.

- Never use `--no-verify` or `-c core.hooksPath=...` to bypass pre-commit, commit-msg, or pre-push git hooks. Fix why the hook failed instead. (ECC block-no-verify)

- Never weaken a linter or formatter config (.eslintrc, eslint.config, .prettierrc, tsconfig strictness, ruff or flake8 config, and similar) to make a check pass. Fix the code instead. (ECC config-protection)

- Never run `npm run dev` or a similar dev server as a blocking foreground process. Run it in the background or a separate session so its logs stay readable. (ECC pre-bash-dev-server-block)

## Warning rules (apply, then note what you did)

- Avoid creating ad hoc NOTES.md, TODO.md, SCRATCH.md, and similar files outside a documentation folder unless the user asks. (ECC doc-file-warning)

- Before `git commit`, run the project linter on the staged files when one is available. (ECC pre-bash-commit-quality)

- Before `git push`, show the user a summary of the changes about to be pushed. (ECC pre-bash-git-push-reminder)

- After editing JS or TS files, check for and remove leftover debug `console.log` calls. (ECC check-console-log)

- After finishing JS or TS edits in a response, run the project formatter and typecheck when available. (ECC stop-format-typecheck)
