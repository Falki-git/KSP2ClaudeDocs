# KSP2 modding - claude setup

This is a repository that holds the Claude setup I use for KSP2 modding.
This makes all project repositories free of all shared instructions, with only mod specific instructions commited, which minimizes the risk of drift.

## CLAUDE.md
- this goes into the parent directory of all project repositories, i.e _"E:\GitHub\KSP2\CLAUDE.md"_
- all repositories are one level above this, so _"E:\GitHub\KSP2\<repository_folder>\ "_
- when starting a new claude code session, claude goes up the directory hierarchy and finds this shared CLAUDE.md instruction file

## .claude directory
- contains all shared information for all projects
- claude will read those if it finds them relevant
- `settings.template.json` and `skills-template/` are **canonical sources**, not live files.
  Claude Code will not read settings or skills from a parent directory, so each mod repo owns a
  copy at `<repo>/.claude/settings.json` and `<repo>/.claude/skills/`. Edit the template here,
  then run the copy-to-all-8 loop documented in `CLAUDE.md` and verify by hash.

---

## How this repo is laid out on disk

The tracked files **are** the live files. There is no copy step and no sync, so this repo cannot
drift from what Claude actually loads.

That works because the git directory sits in `_claudeDocsRepo\` while the **working tree is the
KSP2 root**:

```
E:\GitHub\KSP2\
  CLAUDE.md            <- tracked, and the file Claude loads
  README.md            <- tracked
  .gitattributes       <- tracked
  .gitignore           <- tracked; allowlist, ignores everything else here
  .claude\             <- tracked, and the files Claude reads
  _claudeDocsRepo\
    .git\              <- core.worktree = E:/GitHub/KSP2
  <mod repos>\         <- ignored; each is its own separate repository
```

Run git from inside `_claudeDocsRepo`:

```bash
cd E:/GitHub/KSP2/_claudeDocsRepo
git status          # shows ../CLAUDE.md, ../.claude/..., etc.
```

`E:\GitHub\KSP2` itself is deliberately **not** a git repository. If it were, the two mod folders
that aren't repositories (`ShowKSP2EventsRedux`, `WASDForVABRedux`) would resolve their Claude
auto-memory to it and end up sharing one memory directory.

## Setting this up on a new machine

`core.worktree` lives in `.git/config`, which is **not** version controlled — a fresh clone will
not have it. After cloning, you must set it, and move the checkout to the right place:

```bash
cd E:/GitHub/KSP2
git clone https://github.com/Falki-git/KSP2ClaudeDocs.git _claudeDocsRepo
cd _claudeDocsRepo
git config core.worktree "E:/GitHub/KSP2"

# the clone checked the files out inside _claudeDocsRepo; the worktree is now the
# KSP2 root, so move them up and let git see them in their real home
mv CLAUDE.md README.md .gitattributes .gitignore ..
mv .claude ..
git status          # should report a clean tree
```

Adjust the path if the KSP2 folder lives somewhere other than `E:\GitHub\KSP2`.

## One warning

The working tree spans the whole KSP2 folder, and everything except the tracked files is ignored.
**Never run `git clean -fdx` from this repo** — it deletes ignored paths, which here means every
mod repository and reference folder under `E:\GitHub\KSP2`. Plain `git clean -fd` is safe, as it
leaves ignored files alone.
