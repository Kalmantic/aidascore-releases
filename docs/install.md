# Installing AIDA Score

macOS 11 Big Sur or later, **Apple Silicon only**. There is no Intel build.

## 1. Download

Either file is the same build:

- [`downloads/AIdaScore-latest.dmg`](../downloads/AIdaScore-latest.dmg) — always the newest version
- [Releases](../../../releases) — every version, named with its number

## 2. Verify

Two commands, both worth running. The first proves you got the bytes we
published; the second proves Apple recognises the signature.

```bash
shasum -a 256 ~/Downloads/AIdaScore-latest.dmg
```

Compare with the hash in [SHA256SUMS](../SHA256SUMS). If it differs, stop.

```bash
spctl -a -t open --context context:primary-signature -vv ~/Downloads/AIdaScore-latest.dmg
```

Expected:

```
AIdaScore-latest.dmg: accepted
source=Notarized Developer ID
origin=Developer ID Application: Kashinath KS (W9YFTLP24W)
```

The build is notarised by Apple **and stapled**, so this check passes on a
machine with no network connection. Anything other than `accepted` means the
file was modified after we signed it.

## 3. Install

Open the DMG and drag **AIDA Score** to Applications. Eject the disk image.

## 4. First launch

Double-click AIDA Score in Applications. Because the build is notarised and
stapled, macOS opens it without the "unidentified developer" dialog. If you
see one anyway, the download was damaged or altered — verify it again rather
than working around the warning.

You will be asked to sign in. This is the sign-in build: an account is
required, and each completed report is filed with your organisation. See
[what-leaves.md](what-leaves.md) for exactly what that upload contains.

## 5. Run one

1. **Scope** — *Everything* reads every session on this machine. *One repo*
   also scores that repository's readiness, which needs a repository to point
   at.
2. **Reports folder** — where the HTML report is written. It is written there
   whether or not the upload succeeds.
3. **Analyse.**

A first run over a few hundred sessions takes well under a minute. Nothing is
written to your repository: the config changes the report suggests are a
preview until you apply them yourself.

## Uninstalling

```bash
rm -rf /Applications/AIDA\ Score.app
rm -rf ~/Library/Application\ Support/com.kalmantic.aidascore
rm -rf ~/Library/Caches/com.kalmantic.aidascore
```

Reports already written to your reports folder are yours; delete them or keep
them. Reports already filed with your organisation are removed by your
organisation, not by uninstalling.

## If something goes wrong

| Symptom | What it means |
|---|---|
| Hash does not match | Do not open it. Re-download; if it still differs, open an issue. |
| `spctl` says anything but `accepted` | The file was altered after signing. Do not open it. |
| "damaged and can't be opened" | Almost always a truncated download. Re-download and re-verify. |
| App opens, Analyse does nothing | Open an issue with your macOS version and the version number from the app. |
| Runs, but finds no sessions | Nothing to read at `~/.claude/projects`, `~/.codex/sessions` or `~/.cursor/chats`. |

Issues go on this repository. Include the version, your macOS version, and the
output of the two verification commands.
