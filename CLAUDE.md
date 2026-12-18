# Project rules for Claude

## What this is

Ransomware is an educational Windows Forms application in .NET that demonstrates how ransomware
generally works: it shows nonsense error messages in the foreground (like the sibling project
LustigeFehler) while encrypting files and hiding folders in the background. It is for educational use
only, see the disclaimer in `Readme.md`. It ships an Inno Setup installer, it is **not** a NuGet
package.

One solution `src/Ransomware.sln`:

- `src/Ransomware/Ransomware.csproj`, `OutputType` `WinExe`, `UseWindowsForms`, `TargetFramework`
  `net11.0-windows`, `RuntimeIdentifiers` `win-x64`. `Main.cs` / `Main.Designer.cs` is the form,
  `Program.cs` the entry point, `Config/` reads `Config.xml`. It encrypts with `SharpAESCrypt.dll`.
- `Config.xml`, `License.txt` and `Readme.txt` are copied to the output directory.
- `Setup/Ransomware-Setup.iss` plus `Setup/build-setup-files.bat`: the installer.

## Build

```powershell
dotnet build src/Ransomware.sln -c Release
```

- `TreatWarningsAsErrors` is on, `NuGetAudit` and `NuGetAuditMode=all` are on, `NU1803` is the one
  suppressed warning. A clean build reports zero warnings, keep it that way.
- Versions come from `GitVersion.MsBuild` out of the git tags. Never edit a version by hand.
- There are no tests. A behaviour change is verified by running the published executable in a
  throwaway environment, never on a real machine, and never claim a run that did not happen.

## Code conventions

- File header `<copyright ... company="Hämmer Electronics">` block, then a file-scoped namespace.
- XML doc comments on types and members. `Nullable`, `ImplicitUsings` and `LangVersion latest` are on.
- Follow `src/.editorconfig`, fix analyzer warnings instead of silencing them.

## Known quirks

- **This program encrypts and hides files for real.** Never run it outside an isolated test machine,
  keep the disclaimer in the readme intact, and treat any task that would make it stealthier or point
  it at real data as out of scope.
- **It needs admin rights**, without them it exits with an error by design.
- **The installer is built, not committed.** `Setup/` is the Inno Setup output directory, attach the
  `.exe` to the GitHub release of the version tag.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.4.0 (2026-12-18)** : Short description.`
3. Commit that, tag the commit with the plain version number (no `v` prefix), push the commits and
   the tag. GitVersion reads the tag, so it has to exist before the installer is built.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
