<img src="assets/brand.png" alt="AIDA Score, by kalmantic.com" width="300">

# AIDA Score for macOS — downloads

**Your agent wrote the code. You paid the price.**

Thirty rules read your Claude Code, Codex and Cursor transcripts and work out
what that price was: minutes lost per finding, and the date each one last
happened.

This repository carries the signed macOS installer and nothing else. **No source
code lives here.** The product page is
[the aidascore-releases repository](https://github.com/Kalmantic/aidascore-releases).

---

## Download

| | |
|---|---|
| **Latest** | [AIdaScore-latest.dmg](downloads/AIdaScore-latest.dmg) · [releases/latest](../../releases/latest) |
| **Version** | 0.1.0 |
| **Build** | sign-in — an account is required, and each report is filed with your organisation |
| **Platform** | macOS 11 Big Sur or later, **Apple Silicon only** |
| **Size** | 28.8 MB |
| **SHA-256** | `ccc4c42549daf7847377dee79274b62f0f083422f46c31240f2481dd143a7246` |

Every published version stays available under
[Releases](../../releases); `downloads/AIdaScore-latest.dmg` is always the
newest one, so a link to it never goes stale.

> **Apple Silicon only.** There is no Intel build. On an Intel Mac the installer
> will mount and the app will not run. Watch
> [Releases](../../releases) — an Intel build will appear here if one ships.

Verify before you open it:

```bash
shasum -a 256 ~/Downloads/AIdaScore-latest.dmg   # compare with the hash above
spctl -a -t open --context context:primary-signature -vv ~/Downloads/AIdaScore-latest.dmg
```

The second command should answer `accepted`, `source=Notarized Developer ID`,
`origin=Developer ID Application: Kashinath KS (W9YFTLP24W)`. If it says
anything else, do not open it — [tell us](#support) instead.

Full install and first-launch steps: **[docs/install.md](docs/install.md)**.

---

## What it does

Your transcripts are already on this machine. AIDA Score reads them, applies
thirty deterministic rules, and prices what went wrong.

**Reads** — `~/.claude/projects` (Claude Code), `~/.codex/sessions` (Codex CLI),
`~/.cursor/chats` (Cursor CLI). Whatever is present; none is required.

**Applies** — 30 rules across four lenses:

| Lens | Rules | Looks for |
|---|---:|---|
| Security | 13 | Sandbox off, approvals suppressed, credentials in transcripts, destructive commands |
| Practices | 5 | Stuck loops, files rewritten five times over, edits never checked by anything |
| Effectiveness | 5 | Tool errors, context pressure, shelling out for what a native tool already does |
| Repository | 7 | Nothing proves a change is sound, files too big to read |

**Produces** — one nine-page report:

1. **Your style** — described, not graded
2. **Stats** — automation index, models, tools
3. **Fun facts** — your hour, your longest run
4. **Holding it back** — the findings, priced
5. **Why agents fail** — 25 measured checks
6. **What works** — never also a finding
7. **Repo readiness** — can an agent work here alone
8. **Coding practices** — security and practice signals
9. **Owning it** — what you handed over, what you kept

Every finding carries the mechanism by which it harms agent output, what it
cost in wall-clock minutes, and when it last happened. Ranked by cost, never
alphabetically. Nothing is invented: the numbers come from event timestamps in
your own transcripts.

More detail: **[docs/the-report.md](docs/the-report.md)**.

---

## What leaves your machine

This is the **sign-in build**, and it uploads. Read this section before you
install it.

**Stays on your machine, always** — your transcripts, the rules, and the source
they read. The app holds no API key and opens no socket of its own for
analysis. Interpretation, when you ask for it, runs through the agent CLI you
already installed and signed in to.

**Goes to your organisation** — when a run finishes, the report is filed to your
organisation's storage under your own user id: `report.json` and `report.html`,
the same report you are looking at. Session identifiers are stripped first, and
the upload is blocked outright if that strip does not verify. Everything else in
the report goes up as you see it, **including project names, evidence snippets
and the file paths those snippets mention.** If that is not right for your work,
do not install this build — ask us about the variant that has sign-in compiled
out and cannot upload at all.

**Never crosses to a model, in any mode** — file contents or code excerpts, file
paths or directory names, prompt or message text, commit messages, diffs or
author identities, credentials or environment values, and transcript files of
any kind. The capsule is built field by field rather than filtered, so no code
path can send something the capsule builder did not construct.

Full detail: **[docs/what-leaves.md](docs/what-leaves.md)**.

---

## Why this is not on the Mac App Store

The app is deliberately **not sandboxed**. Its input is `~/.claude`, `~/.codex`,
`~/.cursor` and whichever repository you point it at, and the App Store sandbox
cannot express that. So it ships by direct download, signed with a Developer ID
and notarised by Apple, which is the other supported way to distribute a Mac app
that Gatekeeper trusts.

---

## Support

Something wrong with a download — bad hash, a Gatekeeper refusal, an installer
that will not mount? Open an issue on this repository with the version, the
output of the two verification commands above, and your macOS version.

Questions about the product itself belong on
[the aidascore-releases repository](https://github.com/Kalmantic/aidascore-releases).

---

AIDA Score is by [kalmantic.com](https://kalmantic.com). The installers here are
covered by the [licence](LICENSE): you may install and run them for your own
internal use. Redistribution, repackaging and reverse engineering are not
permitted.

---

Built by [Kalmantic](https://www.kalmantic.com): Kalmantic is an applied AI lab that studies the work AI can do, builds tools that do it reliably, and publishes open research; teams use our tools or engage us to solve their applied AI problems.
