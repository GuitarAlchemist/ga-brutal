# Extraction validation

Validated on Windows with .NET SDK 10.0.113. Source: GA #840 at `644e25db913a53f43b1464677fd130fe79c75090`, which builds on GA #839.
`VALIDATION.json` keeps the log hashes of the run at `76efbffd` (10,169 MB available RAM before it); the runs since
kept no logs, and CI repeats them on each pull request.

| Project | Language | Locked restore | Serial build | Warnings | Errors |
|---|---|---|---|---:|---:|
| HelloBrutal | C# | PASS | PASS | 0 | 0 |
| HallSlice | C# | PASS | PASS | 0 | 0 |
| Colossus | C# | PASS | PASS | 0 | 0 |
| Tour | C# | PASS | PASS | 2 | 0 |
| Lego | F# | PASS | PASS | 0 | 0 |
| Lego.Cli | F# | PASS | PASS | 0 | 0 |

Commands, one project at a time:

```powershell
dotnet restore <project> --locked-mode --disable-parallel -v:minimal
dotnet build <project> --no-restore -m:1 -p:BuildInParallel=false -p:UseSharedCompilation=false -v:minimal
dotnet run -c Release --project Experiments/Brutal/Lego.Cli -p:RestoreLockedMode=true -- test
go run ./scripts/snapshot verify
go -C Experiments/Brutal/Colossus/comfyui test .
```

Tour retains two source warnings: CS8604 at Program.cs:149 and BRUTALCORE0011 at Program.cs:457.
GA's warning/advisory suppression files were not inherited. Original locks remain byte-identical.

The Lego tests run on the CPU and draw nothing. In Release, with the locked restore, all 21 pass and the locks stay
unchanged. In Debug, 20 of 21 pass: "describing again and again keeps nothing" kept 6,362,560 bytes, because unoptimised
code keeps locals alive. Run from outside the repository, `dotnet` ignored `global.json` and chose the host's newer SDK,
11.0.100-preview.3; its restore rewrote the two Lego locks with FSharp.Core 11.0.100-preview3.26207.106. They were
restored from the source blobs, and the checker passed again. CI runs every command above on `windows-latest` with
exactly SDK 10.0.113.

The integrity checker, `scripts/snapshot` in Go with its standard library only, verifies included files against their
recorded hashes, excluded assets stay absent, all six projects have no GA project references/imports, twelve textures
are present, every text file is UTF-8, and known credential/private-key patterns are absent. This pattern scan is not a
universal secret detector. Its tests break a copy of the snapshot in six of those ways, and each must fail.
`go run ./scripts/snapshot sync <GA checkout> <commit>` brings the snapshot up to a newer GA commit by the same rules:
it reads git blobs, never a working tree, and each extraction edit must match exactly once.

No GPU/window/audio/streaming test was run. No new renderer or stream process was started.
Existing screenshots/reports are historical upstream evidence, not new validation results.
Local build/restore logs and generated bin/obj are ignored; VALIDATION.json retains each log's SHA-256.
No binary release, official logo startup or complete native-distribution compliance is claimed.
## .NET 11

The six projects target net11.0 and `global.json` pins SDK 11.0.101. The sections above and below describe the runs
made with .NET 10; CI now repeats them with exactly SDK 11.0.101.

- On Linux with SDK 11.0.101, the six locked restores pass from nuget.org alone, the six projects build, and the Go
  tests, `verify` and the four city traffic cases pass.
- The Lego tests give the same results as on .NET 10 on the same Linux host: 20 pass, and `sanctuary` fails its recorded hash on both.
- The locks lose the `Microsoft.Extensions` abstractions that .NET 11 ships in its shared framework. FSharp.Core goes
  from 10.0.113 to 11.0.102, the version SDK 11.0.101 brings. No direct pin changes.
- No Windows, GPU, window or audio run was made for this change.

## PR #2 review corrections

- Snapshot sync first reads and validates every Git blob and extraction edit and
  encodes provenance. It stages all output bytes before replacing files. Reported
  publication failures roll already-applied replacements/deletions back; failed
  rollback retains recovery files and reports their location. Cooperating sync writers are serialized with an exclusive lock directory;
  stale/crash locks require inspection and manual recovery. The source ref is
  resolved to one immutable SHA before any source read. This is not a crash-safe
  transaction or a concurrent-reader atomic snapshot; external writers must stay
  away from the snapshot during sync.
- A late extraction-pattern failure is covered by a negative regression: the
  old sync overwrote City.cs before failing; the corrected sync preserves both
  source bytes and provenance. Publication success and rollback of overwrites,
  deletions and newly created files have separate tests.
- The Colossus instance budget reserves lane vehicles before clamping the swarm.
  This additional extraction edit is exact-match guarded and recorded in
  PROVENANCE.json; upstream hashes remain unchanged. The regression compiles the
  actual production budget statements in a minimal .NET program, without an
  engine/window, and covers empty, no-traffic, crowded and zero-swarm boundaries.
  CI runs it after selecting SDK 10.0.113.
- Linux local validation with Go 1.27.0 and SDK 10.0.113: Go tests/vet, snapshot
  verification, ComfyUI client tests and the four C# budget cases pass. The old
  budget fails the crowded case (39024 rather than 38743 swarm instances).
- Full locked Colossus restore/build still requires fresh Windows CI validation;
  the Linux attempt reported an FSharp.Core 10.0.113 package hash mismatch. No
  package lock or integrity requirement was changed to bypass it.
