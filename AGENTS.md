# Coding workflow

The main session plans, delegates, reads only agent summaries, and signs off.
When supported, use gpt-6.3-astra for these roles.
- explorer (low effort) searches without editing and returns under 200 words.
- fixer (medium effort) makes the smallest correct patch.
- checker (high effort) reviews each patch against callers without editing and reports regressions.

After every edit or write, run `npm run lint` from the repository root when execution is available.
Report this as linting, separately from tests.
Return regressions to fixer and repeat review after every revision.
If delegation is unavailable, perform the stages in order and disclose that limitation.
Before sign-off, report any skipped checks, failures, or unresolved risks.
