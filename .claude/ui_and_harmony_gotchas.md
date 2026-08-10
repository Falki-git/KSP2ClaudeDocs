# Harmony & UITK gotchas (KSP2 Redux)

Full detail for the traps listed one-line-each in `CLAUDE.md` → Conventions. Every one of these
fails **silently** — it compiles, the mod loads, and the behaviour simply never happens. Read the
relevant entry before writing or porting Harmony patches or UITK window code.

---

## 1. A Harmony patch class MUST carry a class-level `[HarmonyPatch]`

Method-level attributes alone are **silently ignored**.

`CreateHarmonyAndPatchAll()` is `PatchAll(GetType().Assembly)`, and `PatchClassProcessor`'s
*constructor* bails out when the type itself has no Harmony attribute — so `Patch()` returns
before the method attributes are ever enumerated. **Nothing is logged, nothing fails to compile.**
The patches just never run.

The legacy SpaceWarp 1.x idiom `Harmony.CreateAndPatchAll(typeof(Patches))` tolerated an
unannotated class, and that overload no longer exists in the shipped Harmony — so this bites every
ported mod.

**Fix:** a bare `[HarmonyPatch]` with no arguments on the class. (The bulk-patch path needs
`[HarmonyPatchAll]` / `[HarmonyTargetMethods]`, so a bare attribute won't trigger it by accident.)

**Symptom to recognise:** the mod loads, the UI works, but nothing the patches were supposed to do
happens — and the patch class's own logger prints nothing at all.

## 2. Prefer `[HarmonyFinalizer]` over `[HarmonyPostfix]` when a prefix mutated persistent state

A postfix is skipped when the original method throws; a finalizer isn't. Returning `void` from the
finalizer leaves any in-flight exception untouched for Harmony to rethrow.

Use this whenever a prefix has changed game state that must be restored no matter how the original
method exits.

---

## 3. UITK windows are `PanelRenderer`, not `UIDocument`

(Unity 6.5 / UitkForKsp2 26w32b.)

`Window.Create` returns a `PanelRenderer`, and no `UIDocument` is ever added to the window
GameObject — so `GetComponent<UIDocument>()` still *compiles* and silently returns null.

- Type window fields as `PanelRenderer` **explicitly**; never `var` off `Window.Create`.
- `PanelRenderer.rootVisualElement` is internal. Reach the tree through the UitkForKsp2 extensions:
  - `GetPanelRoot()` replaces `rootVisualElement`
  - `GetWindowRoot()` replaces `rootVisualElement[0]` — it already descends through the
    `TemplateContainer` wrappers, so **don't index it again**
- A panel rebuild releases every cached element. Re-wire from `RegisterUIReloadCallback`, and gate
  `Update()` until the wiring completes.

## 4. `RegisterUIReloadCallback` fires **synchronously, during registration**

…if the panel's tree is already live (`rootVisualElement.panel != null`) — which it is by the time
`Window.Create` has returned. So **registering *is* the first build**, and an `OnEnable` that
registers *and then* calls its build method runs the build twice.

**Visible symptom:** every dynamically-added control appears twice while the authored UXML elements
look fine. (`RegisterCallback` dedupes by delegate, so authored click handlers don't double-fire —
which is exactly what makes it read as a layout bug rather than a wiring bug.)

**Fix, both halves:**
- Guard the explicit build behind a flag the build method sets, **and**
- make the build idempotent — a genuine reload re-runs it, and in the "tree cloned but not yet
  attached" path it re-runs over the *same* tree. Clear the containers you populate, or remove your
  own control types by query so authored children survive.

## 5. Custom UITK controls: `[UxmlElement]` vs `UxmlFactory`/`UxmlTraits`

`[UxmlElement]` / `[UxmlAttribute]` is only safe for controls built **purely in C#**.

A control that a **bundled UXML instantiates by tag** must ship the legacy
`UxmlFactory`/`UxmlTraits` form instead. Unity 6 serializes `[UxmlElement]` controls into the
`VisualTreeAsset` as `UxmlSerializedData`, which the runtime cannot resolve for a late-loaded mod
assembly.

---

## 6. asmdef references

Covered in full in `redux_port_checklist.md` §1–§2 — unresolvable `precompiledReferences` make
Unity skip the assembly *quietly* (missing `<Mod>.dll` in `Library/ScriptAssemblies`, everything
else builds), and `Unity.Entities` always needs `Unity.Collections` alongside it.
