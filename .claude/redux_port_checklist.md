# Porting a repo to a new Redux / Unity release

Applies to every KSP2 mod repo under `E:\GitHub\KSP2\`. A Redux update replaces
`Packages/KSP2_x64/` wholesale and usually bumps the Unity editor, the SDK/UitkForKsp2 git tags in
`Packages/manifest.json`, and ThunderKit. The recurring breakages, in the order worth checking:

## 1. Stale `precompiledReferences` in a mod's asmdef

The list names DLLs by filename. If the update *drops* one from `Packages/KSP2_x64/`, Unity
refuses to compile that assembly entirely — and does so **quietly**. The only symptom is a missing
`<Mod>.dll` in `Library/ScriptAssemblies/` while every other assembly built fine.

Diff the asmdef's list against the actual package contents:

```bash
python -c "import json,os;r=json.load(open('Assets/<Mod>/Code/<Mod>.asmdef'))['precompiledReferences'];p=set(os.listdir('Packages/KSP2_x64'));print([x for x in r if x not in p])"
```

Known casualties: the 0.2.9.0 game package dropped glTFast (and its four companions),
`System.Memory`, and `VInspector`.

## 2. Types migrating into Unity packages

Redux is moving the sim onto ECS, so game types increasingly derive from / expose
`Unity.Entities` types. That forces a new entry in the asmdef's **`references`** (not
`precompiledReferences`) even when the mod never names an ECS type itself.

**`Unity.Entities` never travels alone:**
- its source generator raises `DC0061` unless the assembly *also* references
  **`Unity.Collections`** (Entities exposes `AllocatorHandle`) — add it by default;
- `DC0060` demands **`Unity.Burst`** for any assembly containing `Entities.ForEach` /
  `Entities.OnUpdate` invocations — add it only if the mod actually writes ECS jobs.

## 3. Verify by actually compiling, not by eyeballing

Unity regenerates `<Mod>.csproj` with the full resolved reference list. Feed that to Roslyn
directly for ground truth without driving the editor:

```bash
# <refs> = every <HintPath> in <Mod>.csproj, <srcs> = every <Compile Include>
dotnet "/c/Program Files/dotnet/sdk/<ver>/Roslyn/bincore/csc.dll" \
  -target:library -nostdlib+ -langversion:9.0 -define:<DefineConstants from csproj> \
  -r:<refs...> <srcs...>
```

The csproj is only as fresh as the last editor import, so add any reference introduced in step 2
by hand.

**Know what this check cannot see.** It is plain Roslyn: it validates that every game type/member
the mod calls still exists with a compatible signature, and nothing more. Unity additionally runs
source generators and IL post-processors whose diagnostics (the DOTS `DC00xx` family, Burst,
`[UxmlElement]` codegen) only ever appear in the editor. Worse, adding a `-r:` by hand to satisfy
the Roslyn run can **mask** a missing asmdef entry — Roslyn is happy with the reference on the
command line while Unity still errors because it is absent from the asmdef. Treat a clean Roslyn
run as "no signature breaks", not as "it builds". Only an editor compile settles that.

## 4. Diff the game API you actually depend on

Compile success only proves signatures still exist — it says nothing about a reworked control law
or a changed call order, which is where the real regressions live.

The user snapshots the whole project as `<repo> - CopyYYYYMMDD_*` before updating, so the previous
`Packages/KSP2_x64/` is still on disk. `ilspycmd -t <Type>` both builds and diff the output for
every game type the mod leans on.

## 5. Bump the version metadata

Bump `minKsp2Version` in **`swinfo.asset`** (source of truth) *and* **`swinfo.json`** (the emitted
copy, which also serves as the version-check endpoint). The game build number is
`VersionID.VERSION_TEXT`:

```bash
ilspycmd -t VersionID "Packages/KSP2_x64/Assembly-CSharp.dll"
```

Also update `ProjectSettings/ProjectVersion.txt` expectations in any docs that pin the editor
version.
