Welcome to the TopoptComec wiki!
=================================

<img width="40" height="40" alt="TopoptComec_logo" src="https://github.com/user-attachments/assets/f9c52608-3e6a-4eee-b37d-04df3979454c" />

TopoptComec is an open-source tool for topology optimization of compliant mechanisms — with a user-friendly GUI, CLI and advanced options.
It helps users dive into the world of compliant mechanisms by understanding, exploring, producing usable of compliant mechanisms.

## Background
This project started in 2021.

I (ninja7v) initially wrote some code to generate compliant mechanisms and visualize their motion. The problem? I had to tweak parameters directly in the code every single time — a real pain — and only I knew how to make it work.

To make it usable for others (and for future me), I decided to build an interface that could call each feature without manual parameter editing.

**TopoptComec v1** (September 2024) was the first public release. It featured a simple Tkinter GUI with interactive placement of forces and supports, real-time visualization, and PNG export. It was the first step toward making compliant mechanism design accessible to everyone.

**TopoptComec v2** (November 2025) brought a complete UI overhaul. We switched from Tkinter to PySide6, added a modern scalable interface with themes, live parameter preview, displacement animation, multiple forces/supports, intermediate steps, and export to .vti/.stl for ParaView and CAD software. The code was also fully refactored for easier extensions and better stability.

**TopoptComec v3** (March 2026) is the biggest leap yet. This version delivers a 10× faster optimizer, multi-material design, time estimation, analysis metrics, 3MF export, CLI support for huge mechanisms, support radius control, optional filter removal, and a refined UI with improved dark mode and bigger controls. Every area — speed, features, stability, and usability — has been significantly improved.

**TopoptComec v4** (July 2026) focuses on making the optimizer faster, more capable, and easier to use. The FEM solver has been completely reworked for better performance and accuracy, PyVista replaces Matplotlib for modern 3D visualization, and optimization can now continue directly from previous results. The release also introduces keyboard-based editing of forces and supports, material assignment, result validation, CLI plot previews, CSV loss-function export, new presets, numerous UI refinements, cleaner code, and many bug fixes.

Read below to see what it can do and how it works.

---
# 🚀 Start

### Prerequisites
- **Python 3.10+** (tested up to 3.14)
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
uv run topoptcomec -p Gripper_2D                                # Run a preset
uv run topoptcomec -p Gripper_2D -a                             # Run a preset with the analysis
uv run topoptcomec -p Gripper_2D,BeeSting_3D -f png --preview   # Parallel run with terminal preview
```
uv creates and manages an isolated virtual environment for you; no manual venv/pip setup needed.

### 3. Create
Tweak the parameters or choose a preset and hit "Create"!

### 4. Optional: Create a Standalone Executable
Bundle into a single file for easy sharing (no Python install needed on target machine).
```cmd
uv pip install pyinstaller
uv run pyinstaller TopoptComec.spec
```
Find the executable in dist/ (~170 MB).

---
# User Interface Overview

## Design View
The main display is a PyVista render of the parameters and the model.

⚠️ It may be laggy in 3D.

## Side panel
The UI is designed with PySide6. To debug (missing dll, ...), the environment variable "QT_DEBUG_PLUGINS" is very helpful.

All commands are located in the right hand side foldable panel.

The panel contains
* a header (title, info, display mode)
* a preset container (pull-down, save, delete)
* 8 foldable sections (Dimensions, Regions, Forces, Supports, Materials, Optimizers, Analysis, Displacement)
* a footer (create, binarize, save)
* a bottom bar (logs, loading bar)

![TopoptComec_foldable-sections](https://github.com/user-attachments/assets/6a5ffba9-d4eb-4fd9-a06c-757e714c8efe)

## Header
**Info button** is a link to the project GitHub page.

**Help button** is a link to the wiki.

**Report bug button** is a link to the issues GitHub page.

The **display mode button** is a light/dark mode switch.
The default mode is your OS default theme.
To have the nicest UI, every icon is saved in svg format in two variants for each mode.

![TopoptComec_display-mode](https://github.com/user-attachments/assets/d79e763d-c5fb-4b3e-94ee-6213882d467a)

## Presets
It is possible to choose a preset from the list, save, and delete.

The data will be stored in the TopoptComec\presets.json file.
There is no renaming option.
Switching preset will remove the current result.

![topoptcomec_presets](https://github.com/user-attachments/assets/b7840a54-79b3-40b7-bd83-b794c2a161d8)

## Foldables sections

### Dimensions section
Set the size of the rectangle frame. For a 2D mechanism, set the Z-axis to 0.

Then set the **volume fraction** (between 0 and 1) defines the material proportion to fill the domain.

The **scale** will expand or reduce the domain as well as all the elements positions proportionally.

🖌️ Replot: full replot of the design view (frame, axes, and all overlays) when the grid size or scale changes; the volume fraction has no visual impact.

👁️ Preview: display the frame with the axis scale and labels.

![topoptcomec_dimensions](https://github.com/user-attachments/assets/3f722d68-2e9b-46d3-a71c-5c0a9de21ee9)

### Regions section
You have the possibility to add a void/filled regions in the domain. It can be either a square or a circle (cube or sphere in 3D).

Give it a center inside the domain and a radius.
The regions don't count in the volume fraction.

In 2D, regions can also be repositioned directly on the plot: hover over a region and press `p` to select it, then use the keyboard arrow keys to move it (hold `Shift` for a larger step; press `Esc` to deselect).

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

🖌️ Replot: refreshes the support markers overlay (positions and radius). The dimension selector (sdim) doesn't trigger a replot — the cone marker shape doesn't depend on direction.

👁️ Preview: display supports as black triangles.

![topoptcomec_supports](https://github.com/user-attachments/assets/c72013e5-6502-4c60-b455-c9b74fe54114)

### Materials section
Choose an initialization type (while respecting the volume fraction):
* uniform, where each voxel will have the same density (default)
* around activity points, where material will be mostly around the forces and the supports
* random, who knows!

You have to set at least one material with the classic characteristics:
* Young’s Modulus
* Poisson’s Ratio

You can assign a colour do differentiate the materials.

At most 2 materials can be defined. The percentage sum must reach 100%, so modifying the percentage of one material will automatically adjust the other.

🖌️ Replot: refreshes the material layer (colors and distribution). Mechanical properties (E, nu) don't trigger a replot.

👁️ Preview: display the materials as shades of the selected colour.

![topoptcomec_material](https://github.com/user-attachments/assets/ce160503-e3c8-4251-ae81-748e53d30572)

### Optimizer section
The optimizer is a SIMP method with linear optimization based on a modified version of [165-line topology optimization code](https://www.topopt.mek.dtu.dk/Apps-and-software/Topology-optimization-codes-written-in-Python) from DTU.
Here are the main steps for each iteration:
* Finite element analysis to get the displacement vector
* Filtering
* Optimality criterion update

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

To speed up the process for big mechanisms, you can chose the iterative solver. It has been carefully chosen to give the faster results: Gradient Conjugate with Jacobi preconditioning.

Note:
- the cuda solver (from cupy) is not used if the user has an Nvidia GPU because the performance gains occur for huge matrices (>300000 elements) which are normally not used.
- One optimization run on a single thread
- Bistable mechanisms are not supported
- There is no "parameter exploration" tool to find out which parameters give the best results.

![topoptcomec_optimizer](https://github.com/user-attachments/assets/dbca63f3-67b4-4f44-b18e-9d380ef59271)

### Analysis section
Once you have a result, you can analyze it through the following characteristics:
* Does it contains some **checkerboard patterns**?
* Is it **watertight**?
* Is is **thresholded**?
* Is is **efficient**?

### Displacement section
Analyzing is good, seeing the mechanism in action is even better! You can here see how it will move when the input force is applied.

The **displacement value** is the total displacement, which means each iteration will move a fraction of it.

If one iteration is set, a simple linear projection will be rendered, otherwise a more complex algorithm will be operated.

🖌️ Replot: refreshes the displacement preview arrows (driven by the displacement value). The iteration count only affects the next displacement run, not the preview.

👁️ Preview: display the displacement directions at some positions as red arrows.

![topoptcomec_displacement](https://github.com/user-attachments/assets/48e16274-24a3-4beb-8b01-9499c8076b0a)

## Footer
In the footer, you will find the create button surrounded by a nice orange animation. After clicking create, you will have the possibility to stop the process.

Next to it is the binarizer to threshold the result. This will give you a pure black and white plot.

Finally, you can save your result as
* png → to set it as background
* vti → visualize in [Paraview](https://www.paraview.org/)
* stl → process in CAD (here in [Blender](https://www.blender.org/)) or 3D print it
* 3mf → keep colours/materials (view in [FreeCAD](https://www.freecad.org/))

![topoptcomec_exports](https://github.com/user-attachments/assets/c11967b9-7617-40e7-90e0-2a59b7a3425d)

# Bottom bar
It displays the latest logs line on the left for 3 seconds, and a loading bar on the right.
It informs the user about the current status, and helps to debug.

---
# Tests
Some checks and tests are integrated in the GitHub workflow thanks to the *.github/workflows/tests.yml* file, run on Python 3.10 to 3.14:
* 🇷 ruff: lint the code
```cmd
ruff check .
```
* 🇷 ruff: format check the code
```cmd
ruff format --check .
```
* 🦎 lizard: analyze the complexity of the code
```cmd
lizard -L 150 -C 30 -w topoptcomec tests
```
* 🐍 pytest: test the core functionalities
```cmd
pytest -W error --cov=topoptcomec --cov-report=term-missing --cov-fail-under=80
```
<img width="1202" height="442" alt="image" src="https://github.com/user-attachments/assets/351d9b30-df1e-49f3-af69-5f76c7fd67d7" />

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
│   │   └── cli_preview.py
│   ├── gui
│   │   ├── icons.py
│   │   ├── main_window.py
│   │   ├── parameter_manager.py
│   │   ├── plotting.py
│   │   ├── resource_path_finder.py
│   │   ├── themes.py
│   │   ├── widgets.py
│   │   └── workers.py
│   ├── icons
│   │   └── ....svg
│   ├── __main__.py
│   ├── exporters.py
│   ├── parameter_check.py
│   ├── presets_io.py
│   ├── presets.json
│   └── time_estimation.py
├── dist (once the executable is created)
│   └── TopoptComec.exe
├── docs
│   ├── ARCHITECTURE.md
│   ├── CODEMAP.md
│   ├── EXAMPLE.md
│   ├── GLOSSARY.md
│   └── SKILL.md
├── results (once a mechanism is saved)
│   ├── Preset1
│   │   ├── Preset1_creation
│   │   │   └── Preset1_creation_....png
│   │   ├── Preset1_displacement
│   │   │   └── Preset1_displacement_....png
│   │   ├── Preset1_density_field.npz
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
└── requirements-dev.txt
```

## Diagrams

### Workflow
<img width="1000" height="650" alt="architecture" src="https://github.com/user-attachments/assets/16e69b98-4544-4a06-9909-31450603b6de" />

### Mermaid
```mermaid
flowchart TB
%% ===== Entry & Config =====
main_py["main.py\n(wrapper)"]
dunder["topoptcomec/__main__.py\n(GUI / CLI switch)"]
presets_json["presets.json"]

%% ===== PACKAGE Box =====
subgraph PKG ["topoptcomec/"]
    %% ===== Shared =====
    exporters["exporters.py\n(PNG/STL/VTI/3MF)"]
    param_check["parameter_check.py\n(ParameterCheck)"]
    presets_io["presets_io.py"]
    time_est["time_estimation.py"]

    %% ===== CLI =====
    subgraph CLI ["topoptcomec/cli/"]
        cli_py["cli.py"]
        cli_prev["cli_preview.py"]
    end

    %% ===== GUI =====
    subgraph GUI ["topoptcomec/gui/"]
        ui_main["main_window.py\n(MainWindow)"]
        widgets["widgets.py"]
        plotting["plotting.py\n(PlottingMixin)"]
        param_mgr["parameter_manager.py\n(ParameterManagerMixin)"]
        themes["themes.py"]
        icons_py["icons.py\n(IconProvider)"]
        res_path["resource_path_finder.py"]
        workers["workers.py\n(QThread workers)"]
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
dunder -->|"argv>1 => CLI mode"| cli_py
dunder -->|"no args => GUI mode"| ui_main

%% ===== CLI Logic =====
cli_py -.->|"reads via"| presets_io
presets_io -.->|"locates"| presets_json
cli_py --> opt
cli_py --> exporters
cli_py -.->|"--displacement"| disp
cli_py -.->|"--analysis"| ana
cli_py -.->|"--preview"| cli_prev
cli_py --> param_check

%% ===== GUI Logic =====
ui_main -.->|"loads/saves via"| presets_io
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

%% ===== Workers into Core =====
workers --> opt
workers --> ana
workers --> disp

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

%% ===== UI/Core cross-link =====
plotting -.->|"lazy import (avoid circular)"| init

%% ===== Resources & Output =====
icons_folder["topoptcomec/icons/*.(svg|png|jpg)"]
results["results/**\n(*.png, *.stl, *.vti, *.3mf, *.npz)"]

icons_py --> res_path
res_path -.-> icons_folder
icons_py -.-> icons_folder

cli_py -.-> results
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
