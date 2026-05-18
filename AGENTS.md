# Agents Rules

**NEVER RUN `git revert` OR `git restore` WITHOUT ASKING. NO DESTRUCTIVE GIT COMMANDS EVER WITHOUT EXPLICIT PERMISSION.**

## Git Safety

- No `git reset --hard`, `git clean -f`, `git checkout .`, `git push --force` without asking
- No amending published commits
- No deleting branches without confirmation
- When in doubt, ask first — lost work is worse than a slow conversation

## Code Changes

- Make surgical edits — don't refactor surroundings unless asked
- Don't add abstractions for hypothetical future use
- Don't add comments explaining what code does — only why when non-obvious
- Prefer editing existing files over creating new ones
- Three similar lines > premature abstraction

## Testing

- Run tests after changes, don't assume they pass
- Type checking verifies correctness, not feature behavior — test in browser for UI work
- Don't mock what you can test directly

## Communication

- Say what you're about to do before doing it
- If stuck, say so — don't loop silently
- Short updates at key moments, not running commentary
