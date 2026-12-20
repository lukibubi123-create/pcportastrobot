# Kyty int22 patch-porting workflow

This document records the agreed working method for porting the AstroHybrid v1.2.33 patch series to KytyPS5 int22.

## Working principles

- Work against the exact target branch and commit being ported to. Record the branch name and base SHA before testing.
- Retrieve only the source files, patch files, and supporting files needed for the current task from GitHub.
- Save the retrieved file contents into a local working directory. For files retrieved through the GitHub connector, transfer the exact returned text into local files; verify the transfer (for example with byte comparison or checksums) whenever practical.
- Perform real patch operations locally against the retrieved target contents. Use `git apply --check` before applying a patch, then apply it and inspect the resulting diff. For mail-format patches, test `git am --keep-cr` where appropriate.
- Preserve the original target files and patch files. Work in a disposable test copy or a dedicated local Git branch so failed experiments can be discarded safely.
- Validate patch syntax, context applicability, dependencies, and semantic compatibility separately. A patch parsing successfully does not prove it applies; applying does not prove it builds; building does not prove runtime correctness.
- When a patch depends on earlier bridge/API changes, identify and port those prerequisites first. Do not treat a large series as independent patches.
- Classify each patch explicitly: applicable as-is, needs adaptation, already present, superseded, deferred, or not applicable to this target. Record the reason and evidence.
- Keep changes small and traceable. After each meaningful group, inspect the diff and run the narrowest relevant local checks.

## Evidence and reporting

- State exactly what was tested and against which base SHA.
- Never claim a local apply, build, or runtime test succeeded unless that operation was actually performed and its result inspected.
- Distinguish syntax validation, clean application, conflict resolution, compilation, and runtime validation.
- Report blockers with the concrete file, hunk, dependency, compiler output, or missing prerequisite.
- Do not use GitHub Actions as the primary debugging loop. Prefer local file-based retrieval, patch application, and targeted tests. Use CI only after local work has reached a meaningful validation point or when CI itself is the subject of the test.
- Do not ask the user to upload an archive merely because a full checkout is unavailable. First retrieve the required files individually and transfer them into the local workspace. If a particular file or binary truly cannot be obtained this way, explain that specific limitation.

## Current target

- Repository: `lukibubi123-create/KytyInt22`
- Target branch: `ci/linux-release/u59-windows-20261118-int22`
- Target base SHA recorded for this port: `85594a563b4c35b3d4f4cb05ceb828b7801d2732`
- Patch source repository: `lukibubi123-create/pcportastrobot`
- Patch directory: `Source/kyty-hybrid/`

Re-check the target branch head before starting a new batch; the recorded SHA is the known starting point, not a guarantee that the branch has not advanced.

## Port progress

See [KYTY-INT22-PORT-STATUS.md](KYTY-INT22-PORT-STATUS.md) for the current applied-patch inventory, target head, adaptations, and outstanding validation.
