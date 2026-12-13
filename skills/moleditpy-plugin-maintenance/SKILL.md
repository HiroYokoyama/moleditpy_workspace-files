---
name: moleditpy-plugin-maintenance
description: >-
  End-to-end runbook for auditing, debugging, verifying against real QC outputs via Job Manager,
  sanitizing test fixtures, releasing, dispatching registry updates, and syncing wiki pages for
  existing MoleditPy plugins in DEV_MAIN. Use whenever scanning a plugin for bugs ("Wrong results"),
  updating/releasing an existing plugin, running reference calculations, or updating moleditpy-plugins.wiki.
---

# MoleditPy Plugin Audit, Update, Job Verification & Release Runbook

Distilled from full audits and releases across the ORCA, Gaussian, GAMESS, Molden, PySCF, Quantum ESPRESSO, and MCP Server plugins. For scaffolding a *brand-new* plugin repository from scratch, also consult `moleditpy-plugin-workflow`.

---

## 1. Pre-Flight & Git Hygiene

1. **Check branch and pull first**: Before auditing, editing, or running workspace check scripts, verify each target repo (plus `moleditpy-plugins` and `moleditpy-plugins.wiki`) is on `main` (or `master` for the wiki) with a clean tree, and run `git pull --ff-only`. A checkout left on an old feature branch causes false version mismatches.
2. **Scratch isolation**: Put all temporary drivers, debug scripts, job inputs, `run.sh` wrappers, and downloaded raw calculation files in the session scratch directory — **never** in `$HOME` and **never** inside a plugin repository working tree.
3. **Test file naming & placement**: Never name test files after version numbers (e.g., `test_503.py`, `test_audit_042.py`). Add regression cases to the matching domain test file (such as `tests/test_regression_wrong_results.py`, `tests/test_regression_postproc.py`, or `tests/test_regression_gui.py`) and use `tempfile.TemporaryDirectory()` for any temporary files.
4. **Commit attribution**: When the user requests a model attribution trailer (`Assisted-by: <Model Name>`), match the human-readable name of the currently active model; if the user switches models before pushing, update the unpushed commit trailer accordingly.

---

## 2. Scientific & Bug Audit Playbook ("Wrong results" First)

Always prioritize **Wrong results** — bugs that produce plausible-looking numbers, spectra, or 3D visuals with no error message and cannot be caught by eye — ahead of UI or cosmetic issues.

### High-risk scientific bug patterns across MoleditPy plugins

- **MO / Basis-set evaluation**:
  - Program-specific spherical harmonic sign/phase conventions (e.g., ORCA and `orca_2mkl` Molden invert signs on high-`|m|` spherical components `l=3..6`).
  - Cartesian shell ordering and component-dependent double-factorial `(2l-1)!!` normalization across programs (`6D`/`10F`/`15G`/`21H`/`28I` in Gaussian `.fchk` vs `.log`, GAMESS including numberless labels on `H`/`I`, Turbomole/CFOUR/Psi4 Molden writers).
  - Primitive-normalized vs pre-folded contraction coefficients in Molden files.
  - Symmetry-ordered `[MO]` listings (sort by energy before HOMO/LUMO detection), 1-based vs 0-based orbital/mode numbering, and ECP valence charge vs atomic number `Z`.
- **Periodic / Plane-wave (Quantum ESPRESSO & PBC)**:
  - Every header variant a program prints for the same physics: e.g., in QE `pw.x`, spin-orbit (`lspinorb = .true.`) without `starting_magnetization` prints `"Non magnetic calculation with spin-orbit"` instead of `"Noncollinear calculation"`, yet still uses 1-electron spinor bands; `projwfc.x` with SOC prints `(j=... l=... m_j=...)` (`j` before `l`).
  - Grouping projections: only append `j=...` on orbital-resolved groupings (`element_l`, `atom_l`), never on total `element` or `atom` sums.
  - Band-gap edge cases: in electron-count (`bands` runs without `E_F`) or two-Fermi-energy spin-polarized runs, check `cbm < vbm - tol` (band overlap) and report metallic behavior — never a negative band gap.
  - Constraints & handedness in CIF / POSCAR exports: convert left-handed cells (`det < 0`) to right-handed cells preserving exact Cartesian positions; remember QE `if_pos` constrains **Cartesian** `(X, Y, Z)` axes while VASP `Selective dynamics` under `Direct` constrains **fractional lattice vectors** (switch to `Cartesian` POSCAR when partial `if_pos` constraints appear on a non-axis-aligned cell).
  - Complex phonon eigenvectors at `q != 0`: static 3D displacement arrows evaluated at `phase = 0` vanish when a mode's global phase sits near `±i`. Choose `phase = -0.5 * atan2(Im(sum u^2), Re(sum u^2))` (with a `pi/4` fallback for circularly polarized modes where `sum u^2 == 0`).
  - Quoted file paths in Fortran namelists: allow `/` inside `'...'` and `"..."` (e.g., `flfrc = './si444.fc'`), compare basenames via `os.path.basename`, and filter `&input` files by program-specific keywords so `dynmat.in` / `q2r.in` are not mistaken for `matdyn.in` (which would skip `1/sqrt(M)` mass-weighting on `fleig`).
- **Fortran fixed-width output & multi-step runs**:
  - Column fusion on large negative values (e.g., `-120000.00-120000.00` in `3f10.2` kbar stress, `<= -1000` in `3F14.8` forces, `8f9.4` eigenvalues) and contiguous `****` field overflows (split asterisk runs by fixed field width).
  - Blank lines inside `&plot` files (`filband`, `flfrq`) shifting k-point/band alignment.
  - Multi-job / compound outputs (`$new_job`, `$$$ JOB NUMBER n $$$`, `Link1`), unconverged geometry/SCF runs misreported as converged, small imaginary modes (`< 10 cm⁻¹`) silently dropped, and ghost/Bq/NICS probe atoms polluting molecular formulas or NMR tables.
- **Ground-truth cross-check**: Compare parsed/computed quantities directly against **what the QC program itself writes** (`orca_plot` / `cubegen` `.cube` grids, `bands.x`, `dos.x`, `projwfc.x` `.pdos_tot`, `dynmat.x`, or PySCF reference evaluations).

---

## 3. Running Reference Calculations via Job Manager & Fixture Sanitization

When real program outputs are missing for an unverified physical regime (e.g., high-`l` `h`/`i` shells, SOC `projwfc.x`, noncollinear runs, edge-case dynamics):

1. **Use the `moleditpy-job-manager` skill** (`moleditpy_job_manager/skills/moleditpy-job-manager/SKILL.md`):
   - Probe `python moleditpy_job_manager/job_manager/api_client.py --json ping` (requires running outside the terminal sandbox on Windows to read `~/.moleditpy/job_manager/api.json` and reach localhost).
   - Discover hosts, presets, queue load, and installed wrapper scripts with `--json hosts`, `--json host-status <host>`, and `--json host-ls <host> <bin-dir>`. Never invent hostnames, paths, or wrapper names.
   - Respect active jobs on shared workstations: submit with accurate `--cpus` and `--memory` to the normal queue. **Never use `--force` or `force <job-id>` unless the user explicitly tells you to.**
2. **Sanitize every output before it touches a repository**:
   - Raw QC and MPI logs leak hostnames, usernames, local/remote paths, and IP addresses.
   - Run the repo's sanitizer (e.g., `python tools/sanitize_qe_output.py IN OUT --host <host> --host <user> --strip-preamble`) and scan for usernames, hostnames, private IPs, `/home/`, `/Users/`, and `DESKTOP-` before copying into `tests/sample_outputs/`.
   - Never commit `run.sh` wrapper scripts or raw logs. If an existing test asserts exact file counts on `tests/sample_outputs/postproc/`, place new fixtures in a sibling subfolder (e.g., `tests/sample_outputs/postproc_soc/`) and run `pytest tests/test_fixture_privacy.py`.

---

## 4. Testing, Stubbing & CI Pitfalls

1. **Headless Qt stubbing**: Plugin test runners (`run_tests.py`) stub `PySide6` and `rdkit` so CI can run with `pytest` alone. Load package modules in tests via the repo's harness (`gui_harness.load_isolated(...)`, `_parser_loader.load_standalone_parser(...)`, or pre-import stub installers) rather than bare top-level `from <pkg> import ...` on Qt-importing modules.
2. **`MagicMock` truthiness trap**: `bool(getattr(self.parent(), "_flag", False))` returns **`True`** when `self.parent()` is a `MagicMock` in GUI unit tests! Always test boolean flags on potentially mocked objects with identity: `getattr(obj, "_flag", False) is True` (or `is not True`).
3. **GUI lifecycle checks**:
   - Close all child and post-processing windows (`SUB_DIALOGS` *and* dynamic window lists like `postproc_windows`) on file reload, hub close, and `File -> New` (`_on_document_reset`).
   - Suppress structure restoration into the 3D viewer during `File -> New` so closing child dialogs does not resurrect the old molecule onto a freshly cleared document.
   - Guard `QApplication.processEvents()` loops (such as GIF export) against mid-loop dialog close (`_is_closing`).
4. **Match CI linters locally from the plugin repo root**:
   - Materialize shared submodules first when applicable: `python scripts/materialize_shared.py`.
   - Run `python -m pylint <pkg>/ --rcfile=.pylintrc --fail-under=9.0` (eliminating any `E` error diagnostics) and `python -m ruff check --config ruff.toml` from inside the plugin repo directory (running Ruff from `DEV_MAIN` picks up workspace defaults instead of the repo's `ruff.toml`).
   - Run `python scripts/release_common.py verify --version <ver>` before tagging.

---

## 5. Release, Registry Dispatch & Wiki Sync Procedure

Only bump versions, tag, or publish when the user asks for a release.

1. **Version & Changelog**:
   - Update `PLUGIN_VERSION` in `<pkg>/__init__.py` (the single source of truth).
   - Use SemVer: patch (`0.4.1` -> `0.4.2`) for bug / `Wrong results` / display fixes; minor for compatible feature additions; major (`1.0.0`, `2.0.0`, `6.0.0`) when removing `[Under development]` or completing a major correctness overhaul agreed with the user.
   - In `CHANGELOG.md`, group silent calculation fixes under `### Wrong results` with the affected version range and which results/cubes/structures users should recheck or regenerate.
2. **Open a PR, Verify CI, Merge, then Tag**:
   - **Never push commits directly to `main` on plugin repositories.** Always work on a feature/fix branch, push the branch, open a Pull Request (`gh pr create`), watch all PR CI checks (`Tests`, real-`PluginContext` integration, linters) to green (`gh pr checks --watch`), and merge via PR (`gh pr merge --squash --delete-branch`).
   - After merging to `main`, pull `main` (`git pull --ff-only`), then create and push tag `v<ver>` and watch the `Release` workflow to completion (`gh run watch <id> --exit-status`).
   - When major `Wrong results` were fixed, update the GitHub Release notes (`gh release edit v<ver>`) with concrete examples (e.g., percentage MO shift on organic molecules, why it could not be caught by eye, and that comprehensive automated regression tests now cover all features).
3. **Update `moleditpy-plugins` Registry**:
   - Many external plugin repos do not have the `REGISTRY_PAT` secret, so `release_common.py notify` is a no-op (`continue-on-error: true`). Check `gh run list --repo HiroYokoyama/moleditpy-plugins --limit 3`; if no auto-register run triggered, dispatch `register-remote-plugin.yml` explicitly:
     ```bash
     gh workflow run register-remote-plugin.yml --repo HiroYokoyama/moleditpy-plugins \
       -f release_url=https://github.com/HiroYokoyama/<repo>/releases/download/v<ver>/<pkg>_<ver>.zip \
       -f plugin_id=<pkg> -f visible=true
     ```
   - Watch that workflow to green, then `git -C g:\DEV_MAIN\moleditpy-plugins pull --ff-only`. Never edit `REGISTRY/plugins.json` by hand (and never flip its LF line endings).
4. **Sync `moleditpy-plugins.wiki`**:
   - Run `python g:\DEV_MAIN\check_wiki_versions.py` to detect:
     - Source `PLUGIN_VERSION` vs `REGISTRY/plugins.json` mismatches
     - Visible plugins missing from `Official-Plugins.md` / `Official-Plugins-JP.md`
     - Stale version footers across all `Plugin-*.md` and `Plugin-*-JP.md` pages.
   - Update both the feature/fix prose and the bottom version footer on **both** EN and JP pages.
   - On analyzer/calculator pages with past silent `Wrong results`, include a top `> [!WARNING]` banner advising users on older versions to upgrade and recheck affected outputs. **Only list genuine pre-existing silent calculation bugs in the warning banner** — never list newly added features as old bugs.
   - Re-run `python g:\DEV_MAIN\check_wiki_versions.py` and require exit code `0` (`... source, registry and wiki all agree.`) before committing and pushing `moleditpy-plugins.wiki`.
