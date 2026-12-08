GRIMOIRE 2.3.1 — CUSTOM NOTEBOOK OPTIONS (EXPERIMENTAL SOURCE ONLY)

This overlay is for the exact v2.3.1 source archive supplied by the user. It is NOT a Kindle installer and contains no compiled Kindle binary. The Rust compiler and Kindle ARM cross-toolchain were unavailable here. The changes have NOT been compiled or tested on a Kindle. Use a disposable notebook first and back up all of /mnt/us/grimoire/ and documents/Grimoire.sh off-device before installing a built launcher.

FEATURES (all OFF by default; open the Shapes icon in the notebook toolbar)
- Horizontal toolbar: switches to a row below the status area. Drag the grip to reposition; toggle off to return to a vertical layout. Position persists.
- Scratch to erase: a single quick zigzag with at least three substantial reversals; remove intersected nearby whole ink strokes. It deliberately skips highlighter, linked ink, strokes affected by later precise erasures and very large strokes. If it cannot identify safe targets, the scratch remains ordinary ink. Undo uses the existing erase history.
- Circle to select: close a single loop around visible handwriting with the normal pen and lift; the existing lasso's whole-stroke selection and action bar appear. Move/resize/copy/cut/delete use Grimoire's existing selection tools. The circle itself is discarded only when a selection succeeds. An empty circle or small letter remains ink. Done or tapping outside returns to pen mode. Deliberately held smart shapes take precedence.
- Strict palm rejection: additionally suppresses finger input in the notebook while the pen is near/touching and for 900 ms after it leaves proximity, including the toolbar. It is not a new hardware palm sensor. Lift your pen away and lift any resting fingers before touching controls. Existing palm handling remains when disabled.

HOW TO APPLY
Option A: extract the original grimoire-scribe-2.3.1.zip, then merge the folders rust and .github from this overlay into that source folder (replace existing files). The original ZIP is required: do not copy this overlay to the Kindle.
Option B: from the original source repository root, git apply --check custom-grimoire.patch, then git apply custom-grimoire.patch. Use one option, not both.

HOW TO BUILD (GitHub Actions)
1. Put the patched source tree in a GitHub repository on your own account. Preserve hidden .github files and upstream source files. The supplied custom-build.yml is a manually triggered workflow, not a release publishing workflow. If not using upstream CI, disable its Validate and package Grimoire workflow (or remove release.yml from your own copy before pushing) so it does not also run.
2. Open Actions > Build custom Grimoire 2.3.1 (experimental) > Run workflow. GitHub Actions must be enabled and the workflow must exist on the default branch. The workflow uses the exact Rust, Zig and cargo-zigbuild versions and Mac runner family from the source archive's upstream release workflow. It runs gesture geometry, touch and store tests, then make package. It may fail; read the logs and do not install a failed or partial build. This workflow has not been executed here.
3. On a successful run, download the Grimoire-2.3.1-custom-experimental artifact. It contains documents/Grimoire.sh and SHA256SUMS.txt. Verify the checksum and back up the original launcher and data. Completely exit Grimoire. Copy the built documents/Grimoire.sh to /mnt/us/documents/Grimoire.sh (replace the original, not the data folder). Launch it normally. The upstream self-contained launcher uses its build ID to unpack the new app.
4. On a new disposable notebook, enable each option separately and test ordinary handwriting, erasure, undo/redo, a circle with/without existing ink, selection actions, palm contacts, toolbar buttons, collapse, rotation and reopening the notebook. If anything fails, disable the custom option or restore the original launcher and relaunch. Keep the data backup until you confirm notebook compatibility. Avoid automatic updates overwriting your custom launcher.

LOCAL BUILD (on a supported development machine)
Install Rust 1.97.1 plus the armv7-unknown-linux-musleabihf target, Zig 0.16.0 and cargo-zigbuild 0.23.0. Follow the upstream docs/RELEASING.md and .github/workflows/release.yml. Run make package with RUST_BIN pointing at the installed Rust bin directory; built launcher is build/dist/stage/documents/Grimoire.sh.

LIMITATIONS
Fixed conservative gesture thresholds; no sensitivity slider in this draft. Only whole-stroke automatic selection; the existing lasso's exact-area mode is still available manually. A deliberately drawn circle around ink may be interpreted as a selection while the option is enabled. No OCR or text recognition. No format changes intended; existing notebook compatibility still needs real tests. No claim of successful compilation, device testing, or a usable binary.
