# What leaves your machine

Written for the **sign-in build**, which is the one distributed here. The CLI
(`npx aidascore`) and the test build behave differently and are noted where they
differ.

## The short version

| | Stays local | Leaves |
|---|---|---|
| Your transcripts | ✓ always | never |
| The rule engine and its findings | ✓ | — |
| The rendered report | ✓ written to your reports folder | ✓ filed with your organisation |
| Evidence capsule (counts, rule ids, durations) | ✓ in Light mode | to the agent CLI you already signed in to, in Analysis and Deep |

## The upload

When a run finishes, this build writes the report to your reports folder and
then files a copy with your organisation, under your own user id:

```
reports/<your-uid>/<run>/report.json
reports/<your-uid>/<run>/report.html
```

**Before it goes**, per-session identifiers are stripped from the JSON — the
opaque session UUIDs whose only use is drilling into one developer's individual
session. The strip is a whitelist over evidence rows, not a delete, so a field
added upstream later cannot start leaking by default. The result is then checked
for those identifiers, and **an upload that fails the check is abandoned**; the
local report is unaffected and you are told.

**What that upload does contain**: the report as you see it. Metrics, rule
findings and their costs, project names, evidence snippets, and any file paths
those snippets mention. It is not a redacted summary — it is your report, minus
session ids.

If that is more than you want to share, use the CLI. `npx aidascore` has no
account, no upload, and produces the same nine pages.

Writes only ever go to your own uid, and only for a signed-in, email-verified
account. Reading another user's reports is not possible from the app.

## The evidence capsule

Interpretation is optional and mode-dependent. AIDA Score holds no API key and
opens no socket of its own for it; it goes to the agent CLI you already
installed and signed in to, at minimum authority, with no tools and read-only.

| Mode | Account | What crosses |
|---|---|---|
| **Light** | not needed | Nothing. No network call is made at all. |
| **Analysis** | required | Aggregate metrics (counts, rates, durations, token totals), rule findings (id, lens, severity, title, cost), repository shape (file counts, line counts, extension mix). |
| **Deep** | required | Everything in Analysis, plus redacted command shapes (program and flags only, operands removed) and aggregate git counts. |

## Never crosses to a model, in any mode

- file contents or code excerpts
- file paths or directory names
- prompt or message text
- commit messages, diffs, or author identities
- credentials, environment values, or tokens
- transcript files of any kind

The capsule is built field by field rather than filtered, so there is no code
path that can send something the capsule builder did not construct.

This list is printable rather than asserted:

```bash
npx aidascore egress          # the policy for every mode
npx aidascore egress deep     # one mode
```

## What is never written

The report suggests changes to `CLAUDE.md`, `.claude/settings.json` and
`.gitignore`. They are a **preview**. Nothing is written to your repository
unless you run the CLI with `--fix`, and the desktop app does not write them at
all.
