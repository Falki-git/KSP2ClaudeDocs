# KSP2 Redux mod development

Shared guidance for **every** mod repo under `E:\GitHub\KSP2\`. Project-agnostic on purpose —
nothing here names a specific mod. Per-mod detail lives in each repo's `.claude/mod_specifics.md`;
**read that before feature work.**

<!--
  This file lives at E:\GitHub\KSP2\CLAUDE.md — one level ABOVE every repo, deliberately.
  Claude Code walks up the directory tree from wherever a session starts and loads CLAUDE.md from
  each parent, so this is picked up automatically in all 8 repos with no per-repo file.

  Sitting outside every repo also means git can never touch it. An earlier layout hard-linked a
  stub into each repo; git rewrites files on branch switches (a rewrite = a new inode), which
  silently severed those links. Nothing is hard-linked now, and nothing should be again:
    - do NOT create per-repo CLAUDE.md files
    - do NOT hard-link or symlink anything into the repos
  Verify loading with /context -> "Memory files" if it ever seems not to apply.
-->


## Git rules

- **NEVER commit or push without the user explicitly asking.** Not as part of "finishing" a task —
  wait for a direct "commit" / "commit and push".
- **NEVER commit directly to either integration branch** (released or development). Changes reach
  them **only by merging a feature/bugfix branch**.
- **Every feature or bugfix starts on a new branch cut off the development branch.** The user asks
  you to open the PR, decides when it merges, and **merges manually**. Never merge yourself.
- After a development → released merge, **fast-forward development back onto released**.
- **Branch names differ per repo — derive them from `git branch -a`, never assume:**
  - Integration pair is either `redux/master` + `redux/development` or `main` + `development`.
  - Frozen pre-Redux archive is `master` where a `redux/*` pair exists, else `pre-redux`. Holds the
    original SpaceWarp-1.x codebase — reference only, never branch off or commit to it.
  - Anything else is a feature branch; already-merged ones aren't reusable, cut a fresh one.
  - Two repos (`ShowKSP2EventsRedux`, `WASDForVABRedux`) aren't git repositories at all.
  - **The GitHub default branch may be the frozen archive**, so `gh` and `git push` defaults can
    aim at the wrong place — always name the base branch explicitly.
  - Literal per-repo names, if you need them: `repo_branch_models.md`.

## What these repos are

ThunderKit + SpaceWarp2 Unity projects. Each ships the game's reference assemblies, the ThunderKit
build pipeline, and one or more mods under `Assets/<Mod>/`.

- **Stack:** ReduxLib (loader) → SpaceWarp2 (mod API) → the mod
- **Build:** ThunderKit pipelines **in the Unity Editor** ("Build for Editor", "Build for Player",
  "Deploy to Zip File" under each mod's `Pipelines/`) — *not* `dotnet build`. Claude cannot drive
  the editor; ask the user to run pipelines.
- **Engine:** Unity 6. Read `ProjectSettings/ProjectVersion.txt` — never assume.
- **C# language version is 9.0.** No file-scoped namespaces, no `with` on structs, no implicit
  usings, no raw string literals.

## Repository layout

Mostly self-evident from the tree. The parts that aren't:

| Path | What it is |
|------|------------|
| `Assets/<Mod>/` | A mod's source. `Code/` (C# + `.asmdef` + `<Mod>Plugin.cs` entry point), `Copied/` (shipped verbatim — `localizations/`, `Patches/`), `Definitions/` (`Parts/`, `Experiments/`, `Missions/`), `Pipelines/`, `swinfo.asset`. |
| `Assets/Mods/__Testing/<Mod>/` | Build output for in-editor testing. Generated — never hand-author. |
| `Packages/KSP2_x64/` | The game's assemblies, reference-only. **Binaries — never `Read`; decompile.** |
| `Utilities/NStrip/`, `publicize.bat` | The publicizer. See below. |
| `Redux/`, `ThunderKit/`, `Library/`, `Temp/`, `obj/`, `pm_cache/`, `Logs/`, `Assets/StreamingAssets/` | Generated / large binary. Exclude from searches, never edit. |
| `*.csproj`, `*.sln` | Unity-generated. Never hand-edit. |

Everything else under `Assets/` is Unity/ThunderKit scaffolding — leave it alone.

> **Authoritative Redux docs:** `E:\GitHub\KSP2\_KSP2 Redux docs` (or
> <https://modding.ksp2redux.org>) — canonical for Redux idioms. Consult before implementing
> anything unfamiliar.

## Writing a mod

A mod extends `Redux.ExtraModTypes.KerbalMod` with three lifecycle hooks. **Default to
`KerbalMod`** — it's a MonoBehaviour, so you get `Update` and direct game references:

```csharp
using Redux.ExtraModTypes;

public class MyMod : KerbalMod {
    public override void OnPreInitialized()  { /* before assets/addressables load — register loaders */ }
    public override void OnInitialized()     { /* assets loaded; safe to touch game code */ }
    public override void OnPostInitialized() { /* all mods initialized */ }
}
```

- Use `SpaceWarp2.API.Mods.GeneralMod` instead when you don't need `Update` (the ThunderKit
  scaffold's default for a new mod).
- Both give you `SWConfiguration` (IConfigFile), `SWMetadata`, and `CreateHarmonyAndPatchAll()`.
- Each mod ships a `swinfo` manifest (`swinfo.asset` → emitted `swinfo.json`): `mod_id`, `version`,
  `main_assembly`, `dependencies`, `ksp2_version`.
- **Logging** — per-class ReduxLib logger, never `SWLogger` or `UnityEngine.Debug`:
  ```csharp
  private readonly ILogger _logger = ReduxLib.ReduxLib.GetLogger($"<modname>|{nameof(MyClass)}");
  _logger = ReduxLib.ReduxLib.GetLogger($"<modname>|{GetType().Name}");  // in a ctor/lifecycle method
  ```
  `GetType()` can't be used in a field initializer — assign in the constructor there. Decompiled
  game code uses `Debug.Log*` everywhere; that's the game, not you.

## Inspecting the game (CRITICAL)

`Packages/KSP2_x64/Assembly-CSharp.dll` is the game and cannot be read as text. Decompile with
`ilspycmd` (global `dotnet tool`):

```bash
export PATH="$PATH:$HOME/.dotnet/tools"
ilspycmd -l c "Packages/KSP2_x64/Assembly-CSharp.dll"                               # list classes
ilspycmd -t "KSP.Sim.impl.VesselComponent" "Packages/KSP2_x64/Assembly-CSharp.dll"  # one type
```

Always prefer `-t <FullTypeName>` over decompiling the whole assembly. `SpaceWarp2.dll`,
`ReduxLib.dll`, `UitkForKsp2.dll`, `SpaceWarp2.Game.dll` work the same way.

- **`-l c` lists classes only.** Much of `KSP.Sim` is structs/interfaces (`Rotation`, `Position`,
  `Vector`, `QuaternionD`, `FlightCtrlState`, `IPhysicsSpaceProvider`) — pass `-l s`, `-l i`,
  `-l e`, `-l d` before concluding a type doesn't exist. `QuaternionD` and `DebugShapes*` are in
  the **global** namespace, not under `KSP.*`.
- **Verify a decompiled field is actually assigned somewhere** before relying on it — a field whose
  name and type look right may be dead. Grep for writes, not just the declaration.
- ilspycmd's "not using the latest version" notice on stderr is noise.
- **Private/internal members: use reflection.** `publicize.bat` (NStrip) exists but is **currently
  broken**, and whether to publicize is *exclusively the user's choice* — **never run it, never
  suggest it.**

## Conventions & gotchas

Each of these fails **silently** — it compiles, the mod loads, the behaviour just never happens.
Full explanations in **`ui_and_harmony_gotchas.md`**; read the relevant entry before writing or
porting Harmony patches or UITK window code.

- KSP2 wraps Harmony as `0Harmony.dll`; patch via `CreateHarmonyAndPatchAll()`.
- **A Harmony patch class must carry a class-level `[HarmonyPatch]`** — method-level attributes
  alone are ignored, with no error. Bites every mod ported from SpaceWarp 1.x. (§1)
- **Prefer `[HarmonyFinalizer]` over `[HarmonyPostfix]`** when a prefix mutated persistent state —
  a postfix is skipped if the original throws. (§2)
- **UITK windows are `PanelRenderer`, not `UIDocument`** — `GetComponent<UIDocument>()` compiles
  and returns null. Use `GetPanelRoot()` / `GetWindowRoot()`. (§3)
- **`RegisterUIReloadCallback` fires synchronously during registration**, so registering *is* the
  first build — registering then building runs it twice. (§4)
- **Custom UITK controls instantiated by bundled UXML need `UxmlFactory`/`UxmlTraits`**, not
  `[UxmlElement]`. (§5)
- **asmdef references** — an unresolvable `precompiledReference` makes Unity skip the assembly
  quietly. See `redux_port_checklist.md`.

## Game log

`C:\Users\gfalk\AppData\LocalLow\Intercept Games\Kerbal Space Program 2\Player.log` — mod ReduxLib
output, stack traces, Unity errors. **Read it directly** when debugging a runtime issue, verifying
a fix, or when the user reports odd in-game behaviour; don't wait to be given it. Overwritten fresh
each run, so it only ever reflects the latest session.

## PatchManager Lua patches (Redux6)

Redux6 has **no C# API for patching game content**. Parts, science experiments, missions,
resources, etc. are changed via Lua patches in the mod's `Copied/Patches/`. Full reference in the
Redux docs; the essentials:

- Patches run *after* the game's content loads — read C#-visible config in a game-load message
  handler, **not** in `OnInitialized()`.
- `Config:Integer(section, key, default, description)` / `Config:String(...)` write into the mod's
  `SWConfiguration`, so C# can read them back and other mods can override.
- Typed module APIs exist for Parts, Missions, Planets, Resources, Science, Audio, VSwift.

## Shared docs — `E:\GitHub\KSP2\.claude\`

Read on demand; not loaded at startup.

- **`ksp2_assembly_csharp_reference.md`** — where each game type lives, and how to pull exact
  signatures.
- **`architectural_patterns_ksp2.md`** — recurring KSP2 / Redux / SpaceWarp2 idioms. Read before
  designing or porting mod code.
- **`ui_and_harmony_gotchas.md`** — full text of the silent-failure traps listed above.
- **`redux_port_checklist.md`** — porting a repo to a new Redux/Unity release.
- **`repo_branch_models.md`** — literal branch names per repo, and the snapshot-folder rule.
- **`settings.template.json`** and **`skills-template/`** — canonical sources for the two things
  Claude Code will **not** read from a parent directory. Settings are project-root only, and skill
  discovery walks up only to the **repository root**, so it never reaches this folder. Each repo
  therefore owns independent, git-tracked copies at `<repo>/.claude/settings.json` and
  `<repo>/.claude/skills/`. These templates are not live — they are the source to copy from.

  **Edit the template, never a repo's copy**, then push to all 8 and verify:
  ```bash
  cd "E:/GitHub/KSP2"
  for d in CustomizableUIRedux KerbalkindRedux MicroEngineerRedux OrbitalSurveyRedux \
           SASExtendedRedux ShowKSP2EventsRedux WASDForVABRedux SkipSplashScreenRedux; do
    cp .claude/settings.template.json "$d/.claude/settings.json"
    rm -rf "$d/.claude/skills" && mkdir -p "$d/.claude/skills"
    cp -r .claude/skills-template/. "$d/.claude/skills/"
  done
  md5sum */.claude/settings.json | awk '{print $1}' | sort -u        # expect exactly one hash
  md5sum */.claude/skills/*/SKILL.md | awk '{print $1}' | sort | uniq -c   # expect 8 of each
  ```
  Duplicated copies are deliberate: they can drift, but drift is **visible and fixable**, whereas
  a broken link was invisible. Do not "improve" this with links.

  > `rm -rf` on a repo's `skills/` can fail with *Device or resource busy* if a Claude session is
  > running in that repo — the `cp -r` still overwrites correctly, so verify by hash rather than
  > assuming the copy failed.

Per-repo, in that repo's own `.claude/`: **`mod_specifics.md`** — the mod's purpose, folder, entry
point, design, build notes.
