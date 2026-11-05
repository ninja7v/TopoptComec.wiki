Welcome to the TopoptComec wiki!
=================================

<img width="40" height="40" alt="TopoptComec_logo" src="https://github.com/user-attachments/assets/f9c52608-3e6a-4eee-b37d-04df3979454c" />

TopoptComec is an open-source tool for topology optimization of compliant mechanisms — with a user-friendly GUI, CLI and advanced options.
It helps users dive into the world of compliant mechanisms by understanding, exploring, and producing usable compliant mechanisms.

## Background
This project started in 2021.

I (ninja7v) initially wrote some code to generate compliant mechanisms and visualize their motion. The problem? I had to tweak parameters directly in the code every single time — a real pain — and only I knew how to make it work.

To make it usable for others (and for future me), I decided to build an interface that could call each feature without manual parameter editing.

**TopoptComec v1** (September 2024) was the first public release. It featured a simple Tkinter GUI with interactive placement of forces and supports, real-time visualization, and PNG export. It was the first step toward making compliant mechanism design accessible to everyone.

**TopoptComec v2** (November 2025) brought a complete UI overhaul. We switched from Tkinter to PySide6, added a modern scalable interface with themes, live parameter preview, displacement animation, multiple forces/supports, intermediate steps, and export to .vti/.stl for ParaView and CAD software. The code was also fully refactored for easier extensions and better stability.

**TopoptComec v3** (March 2026) is the biggest leap yet. This version delivers a 10× faster optimizer, multi-material design, time estimation, analysis metrics, 3MF export, CLI support for huge mechanisms, support radius control, optional filter removal, and a refined UI with improved dark mode and bigger controls. Every area — speed, features, stability, and usability — has been significantly improved.

**TopoptComec v4** (November 2026) focuses on making the optimizer faster, more capable, and easier to use. The FEM solver has been completely reworked for better performance and accuracy, PyVista replaces Matplotlib for modern 3D visualization, and optimization can now continue directly from previous results. The release also introduces keyboard-based editing of forces and supports, material assignment, result validation, CLI plot previews, CSV loss-function export, new presets, numerous UI refinements, cleaner code, and many bug fixes.

Read below to see what it can do and how it works.

---
# 🚀 Start

### Prerequisites
- **Python 3.12+** (CI covers 3.12 to 3.15; 3.15 is experimental)
- Git (to clone the repo)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) — manages an isolated environment for you, no manual venv/pip setup needed

### 1. Get the code
Open the folder you want TopoptComec to be in a terminal and run:
```cmd
git clone https://github.com/ninja7V/topoptcomec.git
cd topoptcomec
```

### 2. Run
Install [uv](https://docs.astral.sh/uv/getting-started/installation/) if you don't already have it.
#### GUI Mode (Interactive – Best for Exploring)
```cmd
uv run topoptcomec
```
#### CLI Mode (Batch/Huge Mechanisms/Parallel Runs)
```cmd
uv run topoptcomec -h                                           # Full help & options
uv run topoptcomec --version                                    # Installed version
uv run topoptcomec -p Gripper_2D                                # Run a preset
uv run topoptcomec -p Gripper_2D -a                             # Run a preset with the analysis
uv run topoptcomec -p Gripper_2D --preview                      # Terminal plot preview
uv run topoptcomec -p Gripper_2D,BeeSting_3D -f png --preview   # Parallel run with terminal preview
uv run topoptcomec -p Snake_2D --restart-from results/Snake_2D/Snake_2D_density_field.npz
```
uv creates and manages an isolated virtual environment for you; no manual venv/pip setup needed.

A CLI optimization run writes a density-field cache, a loss-function CSV, and
the requested exports under `results/` (change it with `-o`). A cached result is
reused only when its parameter hash and grid still match. `--restart-from`
continues from a `.npz` density field instead, and defaults to the previous
result of the same preset when the preset initializes from the current result.

`--preview` prints a true-color terminal plot after optimization. It uses the
material colors, and 3D results are max-projected along Z so the whole part is
visible without opening the GUI.

### 3. Create
Tweak the parameters or choose a preset and hit "Create"!

### 4. Optional: Create a Standalone Executable
Bundle into a single file for easy sharing (no Python install needed on target machine).
```cmd
uv pip install pyinstaller
uv run pyinstaller TopoptComec.spec
```
Find the executable in dist/ (~170 MB).

# Update
Check for a new release from the terminal:
```bash
uv run topoptcomec update --check
uv run topoptcomec update
uv run topoptcomec update --yes      # Non-interactive
```
or click the update button in the GUI header. Git checkouts update
automatically when they have no uncommitted changes outside `results/`.
Standalone executables and installed packages are sent to the release page
for a manual update. See
[docs/UPDATING.md](docs/UPDATING.md) for supported installation methods,
exit codes, and manual update steps.

---
# User Interface Overview

## Design View
The main display is a PyVista render of the parameters and the model.
Repositioning and rotation are interactive: rotate, pan, and zoom the camera
without replotting. 2D results are drawn as a colored density image, while 3D
results draw one cube per element so individual voxels stay visible.

Very large 3D grids can still be slow to render, especially with many
semi-transparent voxels. Reduce the grid size or use the CLI if the view
becomes unresponsive.

## Side panel
The UI is designed with PySide6. To debug (missing dll, ...), the environment variable "QT_DEBUG_PLUGINS" is very helpful.

All commands are located in the right hand side foldable panel.
In v4 the plot area is larger and the side panel is wider, so parameters and
long values are easier to read.

The panel contains
* a header (title, update, help, bug, display mode)
* a preset container (pull-down, save, delete)
* 8 foldable sections (Dimensions, Regions, Forces, Supports, Materials, Optimizer, Analysis, Displacement)
* a footer (create, binarize, save)
* a bottom bar (logs, loading bar)

![TopoptComec_foldable-sections](https://github.com/user-attachments/assets/6a5ffba9-d4eb-4fd9-a06c-757e714c8efe)

## Header
**Update button** checks the GitHub releases page and installs a new version
when the installation supports automatic updates. It replaces the former info
button. Click the **TopoptComec** title to open the project GitHub page.

**Help button** is a link to the wiki.

**Report bug button** is a link to the issues GitHub page.

The **display mode button** is a light/dark mode switch.
The default mode is your OS default theme.
To have the nicest UI, every icon is saved in svg format in two variants for each mode.

![TopoptComec_display-mode](https://github.com/user-attachments/assets/d79e763d-c5fb-4b3e-94ee-6213882d467a)

## Presets
It is possible to choose a preset from the list, save, and delete.

Presets are layered; on a name clash, the later layer wins:
* built-in presets shipped with TopoptComec
* presets saved by you in `~/.topoptcomec/presets.json`
* `./presets.json` in the current working directory

The GUI writes only to `~/.topoptcomec/presets.json`, so the source checkout
stays clean for the git updater and built-in presets from a new release always
appear alongside your own. The CLI merges the same layers, unless
`--presets FILE` is used; that file is then the only source.

The built-in set includes `Gripper_2D`, `ForceInverter_1Sup_2D`,
`ForceInverter_2Sup_2D`, `Butterfly_2D`, `Bird_2D`, `Bridge_2D`, `Shelf_2D`,
`Snake_2D`, `KeyboardKey_3D`, and `BeeSting_3D`.

There is no renaming option.
Switching preset will remove the current result.

![topoptcomec_presets](https://github.com/user-attachments/assets/b7840a54-79b3-40b7-bd83-b794c2a161d8)

## Foldables sections

### Dimensions section
Set the size of the rectangle frame. For a 2D mechanism, set the Z-axis to 0.

Then set the **volume fraction** (between 0 and 1); it defines the material proportion to fill the domain.

The **scale** will expand or reduce the domain as well as all the elements positions proportionally.

🖌️ Replot: full replot of the design view (frame, axes, and all overlays) when the grid size or scale changes; the volume fraction has no visual impact.

👁️ Preview: display the frame with the axis scale and labels.

![topoptcomec_dimensions](https://github.com/user-attachments/assets/3f722d68-2e9b-46d3-a71c-5c0a9de21ee9)

### Regions section
You have the possibility to add void or material-filled regions in the domain.
They can be either a square or a circle (cube or sphere in 3D).

Give it a center inside the domain and a radius.
A region does not count in the volume fraction: its elements are passive.

The **Contains** list assigns the region to `Void`, `Material 1`, or
`Material 2` (when two materials are defined). The entry colors match the
Material section, so a material can be placed exactly where the design needs
it before optimization starts.

In 2D, regions can also be repositioned directly on the plot: hover over a
region and press `p` to select it, then use the keyboard arrow keys to move it
(hold `Shift` for a larger step; press `Esc` to deselect).

🖌️ Replot: refreshes the region overlay and the material layer (the density field is re-initialized with the new region applied).

👁️ Preview: display a green dotted frame.

![topoptcomec_regions](https://github.com/user-attachments/assets/ea5c17ef-d190-4944-8d0d-45e134e04fca)

### Forces section
You have to set at least one input force (red).
If no support is set, one output force (blue) is also mandatory.
The mechanism will be compliant when giving output forces, otherwise, it will be a rigid structure.

The center of each force have to be located in the domain.

A force without direction, or in Z-direction for a 2D mechanism will not be considered.

Forces can be removed or added up to 10.

In 2D, forces can also be repositioned directly on the plot: hover over a force and press `p` to select it, then use the keyboard arrow keys to move it (hold `Shift` for a larger step; press `Esc` to deselect). To rotate the selected force's direction, press `r` (`Shift`+`r` reverses the cycle); this also works in 3D.

🖌️ Replot: refreshes the force arrows overlay (positions and directions). Force magnitudes (finorm/fonorm) don't trigger a replot — the arrow length is fixed.

👁️ Preview: display forces as red and blue arrows.

![topoptcomec_forces](https://github.com/user-attachments/assets/0cdd289c-e7a2-46c4-b476-fb5178520428)

### Supports section
Supports are fixed points on which the materials can attach.

Supports are not required, unless no output force (blue) is defined. They can be removed or added up to 10.

The supports have to be located in the domain.

In 2D, supports can also be repositioned directly on the plot: hover over a
support and press `p` to select it, then use the keyboard arrow keys to move
it (hold `Shift` for a larger step; press `Esc` to deselect).

🖌️ Replot: refreshes the support markers overlay (positions and radius). The dimension selector (sdim) doesn't trigger a replot — the cone marker shape doesn't depend on direction.

👁️ Preview: display supports as black cones.

![topoptcomec_supports](https://github.com/user-attachments/assets/c72013e5-6502-4c60-b455-c9b74fe54114)

### Materials section
Choose an initialization type (while respecting the volume fraction):
* uniform, where each voxel will have the same density (default)
* around activity points, where material will be mostly around the forces and the supports
* random, who knows!
* from current result, which continues from the last valid result instead of
  starting from scratch (available once a result exists, and rescaled when the
  grid size changed)

To continue an optimization, select `from current result` and click Create.
The new run starts from the last valid density field, so you can add iterations
or adjust optimizer settings without starting again from a uniform field. In
the CLI, the same mode is selected by the preset's initialization type and can
read an explicit file with `--restart-from`.

You have to set at least one material with the classic characteristics:
* Young’s Modulus
* Poisson’s Ratio

You can assign a colour to differentiate the materials.
The same colours are used in the Regions section to assign a material to a region.

At most 2 materials can be defined. The percentage sum must reach 100%, so modifying the percentage of one material will automatically adjust the other.

The initialization type is shared by every material. A region can force one
material (or void) inside its shape; the remaining free elements follow the
selected initialization.

🖌️ Replot: refreshes the material layer (colors and distribution). Mechanical properties (E, nu) don't trigger a replot.

👁️ Preview: display the materials as shades of the selected colour.

![topoptcomec_material](https://github.com/user-attachments/assets/ce160503-e3c8-4251-ae81-748e53d30572)

### Optimizer section
The optimizer is a SIMP method with linear optimization based on a modified version of [165-line topology optimization code](https://www.topopt.mek.dtu.dk/Apps-and-software/Topology-optimization-codes-written-in-Python) from DTU.
Here are the main steps for each iteration:
* Finite element analysis to get the displacement vector
* Filtering
* Optimality criterion update

The reworked FEM solver assembles one stiffness matrix and solves every load
case together, which is faster and keeps multiple input/output forces
consistent.

If no output force is defined, the classic optimization algorithm for rigid structures will be used. Otherwise, the modified algorithm for compliant mechanisms will be used. The difference between the two versions lies in the objective and its associated sensitivity: the rigid case minimizes total compliance, while the compliant case maximizes the output displacement.

Two **filters** are available:
* sensitivity: averages sensitivities to ensure stable and physically meaningful optimization gradients
* density: smooths the material distribution to avoid checkerboard patterns and mesh dependency

It is however possible to run without any of them.

Once the filter chosen, there many parameters to tweak:

* The **penalization** parameter penalizes the intermediate densities. The higher, the faster the shades of grey will disappear.

* The **eta** parameter is an exponent coefficient in the OC update to controls aggressiveness of density updates. The lower, the slower and more stable, the higher, the faster but riskier.

* The **maximum change** parameter limits the material displacement between the iterations. Similarly to eta, the lower, the slower but more stable, the higher, the faster the result appears but often at a result quality cost.

* The **number of iterations** let you control the convergence. In general you will get a good result starting around 30 iterations.

The **solver** list selects how the linear system is solved:
* `Auto` estimates the factorization cost: it uses a direct LU factorization
  when fill-in stays small, and the iterative conjugate-gradient solver with
  Jacobi preconditioning for large systems.
* `Direct` always uses the sparse LU factorization. It is robust but can need
  a lot of memory on large 3D grids.
* `Iterative` always uses conjugate gradient with Jacobi preconditioning. It
  uses less memory and is faster on large systems.

Every completed run with a selected preset records its objective history and
writes `<preset>_loss_function.csv` next to the result, which helps compare
convergence between parameter sets.

After optimization, the result is validated: a density field containing NaN or
infinite values, or with a mean density below 1%, is rejected as
"No valid structure was found". Analysis, displacement, and export are then
disabled instead of showing a misleading result.

Note:
- The GUI runs one optimization at a time; the CLI can run several presets in
  parallel processes.
- Bistable mechanisms are not supported.
- There is no "parameter exploration" tool to find out which parameters give the best results.

![topoptcomec_optimizer](https://github.com/user-attachments/assets/dbca63f3-67b4-4f44-b18e-9d380ef59271)

### Analysis section
Once you have a result, you can analyze it through the following characteristics:
* Does it contain some **checkerboard patterns**?
* Is it **watertight**?
* Is it **thresholded**?
* Is it **efficient**?

Click **Analyze** to run the checks and **Stop** to cancel a long analysis.
The efficiency check compares the output displacement with the input
displacement and is unit-free.

Result validation is separate and automatic: after every optimization (and
after binarization) TopoptComec checks that the field is finite and contains
enough material. An invalid optimization is reported immediately and cannot be
analyzed, displaced, or exported.

### Displacement section
Analyzing is good, seeing the mechanism in action is even better! You can here see how it will move when the input force is applied.

The **displacement value** is the total displacement, which means each iteration will move a fraction of it.

If one iteration is set, a simple linear projection will be rendered, otherwise a more complex algorithm will be operated.

🖌️ Replot: refreshes the displacement preview arrows (driven by the displacement value). The iteration count only affects the next displacement run, not the preview.

👁️ Preview: display the displacement directions at some positions as red arrows.

![topoptcomec_displacement](https://github.com/user-attachments/assets/48e16274-24a3-4beb-8b01-9499c8076b0a)

## Footer
In the footer, you will find the create button with a pulsing glow. Its color
shows the estimated optimization time, from green (fast) to red (very slow).
After clicking create, the button is replaced by Stop.

Next to it is the binarizer to threshold the result. This will give you a pure black and white plot.

Finally, you can save your result as
* png → to set it as background
* vti → visualize in [Paraview](https://www.paraview.org/)
* stl → process in CAD (here in [Blender](https://www.blender.org/)) or 3D print it
* 3mf → keep colours/materials (view in [FreeCAD](https://www.freecad.org/))

Every successful run also saves two files automatically next to the result:
* `<preset>_density_field.npz` → density field, displacement, parameter hash,
  grid size, and convergence flag; reused as a cache and as the restart field
* `<preset>_loss_function.csv` → objective history as `iteration,objective`

![topoptcomec_exports](https://github.com/user-attachments/assets/c11967b9-7617-40e7-90e0-2a59b7a3425d)

# Bottom bar
It displays the latest logs line on the left for 3 seconds, and a loading bar on the right.
It informs the user about the current status, and helps to debug.

---
# Tests
Some checks and tests are integrated in the GitHub workflow thanks to the *.github/workflows/tests.yml* file.
* The quality job runs ruff and lizard on Python 3.14.
* The test matrix runs the full suite with coverage on Python 3.12 to 3.14,
  plus the core tests on Python 3.15 (experimental: VTK has no cp315 wheel
  yet).
* A platform job runs the core, exporter, and validation tests plus a CLI
  smoke test on Windows and macOS.

Install the runtime and dev dependencies once:

```cmd
uv sync --group dev
```

* 🇷 ruff: format check the code
```cmd
uv run ruff format --check .
```
* 🇷 ruff: lint the code
```cmd
uv run ruff check .
```
* 🦎 lizard: analyze the complexity of the code
```cmd
uv run lizard -L 150 -C 30 -w topoptcomec tests
```
* 🐍 pytest: test the core functionalities
```cmd
uv run pytest -W error --cov=topoptcomec --cov-report=term-missing --cov-fail-under=80
```
<img width="652" height="630" alt="TopoptComec_tests" src="https://github.com/user-attachments/assets/f11d7611-899f-42a0-8896-02f1a91cf4b7" />

---
# Architecture

## File structure
```
TopoptComec
├── topoptcomec
│   ├── core
│   │   ├── analyzers.py
│   │   ├── displacements.py
│   │   ├── fem.py
│   │   ├── grid.py
│   │   ├── initializers.py
│   │   ├── model.py
│   │   ├── optimizers.py
│   │   ├── post_processing.py
│   │   └── preset_format.py
│   ├── cli
│   │   ├── cli.py
│   │   ├── cli_preview.py
│   │   └── update.py
│   ├── gui
│   │   ├── icons.py
│   │   ├── main_window.py
│   │   ├── parameter_manager.py
│   │   ├── plotting.py
│   │   ├── resource_path_finder.py
│   │   ├── themes.py
│   │   ├── widgets.py
│   │   └── workers.py
│   ├── update
│   │   ├── errors.py
│   │   ├── github.py
│   │   ├── installer.py
│   │   ├── models.py
│   │   ├── service.py
│   │   └── transport.py
│   ├── icons
│   │   └── ....svg
│   ├── __main__.py
│   ├── exporters.py
│   ├── parameter_check.py
│   ├── preset_normalization.py
│   ├── presets_io.py
│   ├── presets.json
│   ├── result_cache.py
│   ├── time_estimation.py
│   └── version.py
├── dist (once the executable is created)
│   └── TopoptComec.exe
├── docs
│   ├── ARCHITECTURE.md
│   ├── CODEMAP.md
│   ├── EXAMPLE.md
│   ├── GLOSSARY.md
│   ├── SKILL.md
│   └── UPDATING.md
├── results (once a mechanism is saved)
│   ├── Preset1
│   │   ├── Preset1_creation
│   │   │   └── Preset1_creation_....png
│   │   ├── Preset1_displacement
│   │   │   └── Preset1_displacement_....png
│   │   ├── Preset1_density_field.npz
│   │   ├── Preset1_loss_function.csv
│   │   ├── Preset1.png
│   │   ├── Preset1.stl
│   │   ├── Preset1.vti
│   │   └── Preset1.3mf
│   └── ...
├── tests
│   ├── conftest.py
│   ├── presets_test.json
│   ├── references
│   │   └── ....npz
│   └── test_....py
├── .github
│   ├── FUNDING.yml
│   └── workflows
│       └── tests.yml
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE.txt
├── README.md
├── TopoptComec.spec
├── main.py
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
└── uv.lock
```

## Diagrams

### Workflow
<img width="1000" height="650" alt="architecture" src="https://github.com/user-attachments/assets/16e69b98-4544-4a06-9909-31450603b6de" />

### Mermaid
```mermaid
flowchart TB
%% ===== Entry & Config =====
main_py["main.py\n(wrapper)"]
dunder["topoptcomec/__main__.py\n(GUI / CLI / update switch)"]
presets_json["presets.json\n(built-in / user / local)"]

%% ===== PACKAGE Box =====
subgraph PKG ["topoptcomec/"]
    %% ===== Shared =====
    exporters["exporters.py\n(PNG/STL/VTI/3MF/CSV)"]
    param_check["parameter_check.py\n(ParameterCheck)"]
    presets_io["presets_io.py\n(preset layers)"]
    preset_norm["preset_normalization.py"]
    result_cache["result_cache.py\n(hash + validated cache)"]
    time_est["time_estimation.py"]
    version["version.py"]

    %% ===== CLI =====
    subgraph CLI ["topoptcomec/cli/"]
        cli_py["cli.py"]
        cli_prev["cli_preview.py"]
        cli_update["update.py"]
    end

    %% ===== GUI =====
    subgraph GUI ["topoptcomec/gui/"]
        ui_main["main_window.py\n(MainWindow)"]
        widgets["widgets.py"]
        plotting["plotting.py\n(PlottingMixin, PyVista)"]
        param_mgr["parameter_manager.py\n(ParameterManagerMixin)"]
        themes["themes.py"]
        icons_py["icons.py\n(IconProvider)"]
        res_path["resource_path_finder.py"]
        workers["workers.py\n(QThread workers)"]
    end

    %% ===== UPDATE =====
    subgraph UPDATE ["topoptcomec/update/"]
        update_service["service.py\n(check / install)"]
        update_github["github.py\n(releases client)"]
        update_installer["installer.py\n(download / git update)"]
        update_models["models.py / errors.py /\ntransport.py"]
    end

    %% ===== CORE =====
    subgraph CORE ["topoptcomec/core/"]
        grid["grid.py\n(StructuredGrid)"]
        model["model.py\n(Load/Support/Region)"]
        preset_fmt["preset_format.py"]
        init["initializers.py"]
        opt["optimizers.py"]
        ana["analyzers.py"]
        disp["displacements.py"]
        post["post_processing.py"]
        fem["fem.py\n(FEM)"]
    end
end

%% ===== Entry Flow =====
main_py -->|"delegates"| dunder
dunder -->|"argv[1] == update"| cli_update
dunder -->|"other argv => CLI mode"| cli_py
dunder -->|"no args => GUI mode"| ui_main

%% ===== CLI Logic =====
cli_py -.->|"loads presets"| presets_io
presets_io -.->|"reads"| presets_json
cli_py --> result_cache
result_cache --> preset_norm
result_cache --> presets_io
cli_py --> opt
cli_py --> exporters
cli_py -.->|"--displacement"| disp
cli_py -.->|"--analysis"| ana
cli_py -.->|"--preview"| cli_prev
cli_py --> param_check
cli_update --> update_service

%% ===== GUI Logic =====
ui_main -.->|"loads/saves via"| presets_io
ui_main -.->|"cache / restart"| result_cache
ui_main -->|"inherits mixin"| plotting
ui_main -->|"inherits mixin"| param_mgr
ui_main --> widgets
ui_main --> themes
ui_main --> icons_py
ui_main --> workers
ui_main --> exporters
ui_main --> param_check
ui_main --> time_est

widgets --> icons_py

%% ===== Workers into Core / Update =====
workers --> opt
workers --> ana
workers --> disp
workers --> update_service

%% ===== Update Service =====
update_service --> update_github
update_service --> update_installer
update_installer --> update_models
update_service --> version

%% ===== Core Dependencies =====
opt --> init
opt --> fem
opt --> preset_fmt
opt --> post
disp --> fem
disp --> post
fem --> grid
fem --> model
preset_fmt --> model
opt --> grid
ana --> preset_fmt
ana --> grid

%% ===== UI/Core cross-link =====
plotting -.->|"lazy import (avoid circular)"| init

%% ===== Resources & Output =====
icons_folder["topoptcomec/icons/*.(svg|png|jpg)"]
results["results/**\n(*.png, *.stl, *.vti, *.3mf, *.npz, *.csv)"]

icons_py --> res_path
res_path -.-> icons_folder
icons_py -.-> icons_folder

cli_py -.-> results
ui_main -.-> results
exporters --> results

%% ===== Tests Box =====
subgraph Tests ["tests/"]
    conftest["conftest.py"]
    tests_py["test_*.py"]
    presets_test["presets_test.json"]
    references["references/\n(regenerate_references.py)"]
end

Tests -.->|"imports and tests"| PKG
tests_py -.->|"reads"| presets_test
tests_py -.->|"compares against"| references
```
---
💬 Contributions, feedback, and ideas are always welcome!
