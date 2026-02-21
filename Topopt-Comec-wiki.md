Welcome to the Topopt Comec wiki!
=================================

Topopt Comec is an open-source tool for topology optimization of compliant mechanisms — with a user-friendly GUI, CLI and advanced options.
It helps users dive into the world of compliant mechanisms by understanding, exploring, producing usable of compliant mechanisms.

![topopt-comec_intro](https://github.com/user-attachments/assets/4df7108a-b959-4a2e-ab8c-e94c6704d0b9)

## Background
This project started in 2021.

I (ninja7v) initially wrote some code to generate compliant mechanisms and visualize their motion. The problem? I had to tweak parameters directly in the code every single time — a real pain — and only I knew how to make it work.

To make it usable for others (and for future me), I decided to build an interface that could call each feature without manual parameter editing.

The first version, Topopt Comec V1, had a minimalist Tkinter GUI. It was the first step toward making compliant mechanisms accessible to everyone.

Now, Topopt Comec V2 comes with a much more capable UI, new features, and improved usability.

Read below what it can do and how it works.

---
# 🚀 Quick start

Clone/Download the repo

```cmd
git clone https://github.com/ninja7V/topopt-comec.git
cd topopt-comec
```

Install dependencies
```cmd
pip install -r requirements.txt
```
Run

GUI:
```cmd
python main.py
```
CLI:
```cmd
py main.py -preset ForceInverter_2Sup_2D
```
Create an executable (optional)
```cmd
pyinstaller main.py
```

---
# User Interface Overview

## Design View
The main display is a Matplotlib render of the parameters and the model.

⚠️ It may be laggy in 3D.

## Side panel
The UI is designed with PySide6. To debug (missing dll, ...), the environment variable "QT_DEBUG_PLUGINS" is very helpfull.

All commands are located in the right hand side foldable panel.

The panel contains
* a header (title, info, display mode)
* a preset container (pull-down, save, delete)
* 7 foldable sections
* a footer (create, binarize, save)
* a bottom bar (logs, loading bar)

![topopt-comec_foldable-sections](https://github.com/user-attachments/assets/6bd64387-592b-466e-92f3-6c43a530b868)

## Header
The info button is a link to the project GitHub page.

The display mode button is a light/dark mode switch.
The default mode is your OS default theme.
To have the nicest UI, every icon is saved in svg format in two variants for each mode.

![topopt-comec_display-mode](https://github.com/user-attachments/assets/5c8841cc-2844-45af-84b6-ff8ea40a4884)

## Presets
It is possible to choose a preset from the saved one, save your own, and delete one.

The data will be stored in the Topopt-Comec\presets.json file.
There is no renaming option.
Switching preset will remove the current result.

![topopt-comec_presets](https://github.com/user-attachments/assets/5b00d2ed-dfb0-46f1-bda4-dfefc1e63295)

## Foldables sections

### Dimensions section
Set the size of the rectangle frame. For a 2D mechanism, set the Z-axis to 0.
Then set the volume fraction (between 0 and 1) to fill the domain.

👁️ Preview: display the frame with the axis scale and labels.

![topopt-comec_dimensions](https://github.com/user-attachments/assets/64b3f0be-1902-4039-ac4a-dc868a45f567)

### Regions section
You have the possibility to add a void/filled regions in the domain. It can be either a square or a circle (cube or sphere in 3D).

Give it a center inside the domain and a radius.
The regions don't count in the volume fraction.

👁️ Preview: display a green dotted frame.

![topopt-comec_regions](https://github.com/user-attachments/assets/59742bd2-fa9b-419b-a431-8a3ee51cf8d4)

### Forces section
You have to set at least one input force (red).
If no support is set, an one output force (blue) is also mandatory.
The mechanism will be compliant when giving output forces, otherwise, it will be a rigid structure.

The center of each force have to be located in the domain.

A force without direction will not be considered.

👁️ Preview: display forces as red and blue arrows.

![topopt-comec_forces](https://github.com/user-attachments/assets/0cdd289c-e7a2-46c4-b476-fb5178520428)

### Supports section
Supports are fixed points on which the materials can attach.

Supports are not required, unless no output force (blue) is defined. They can be removed or added up to 10.

The supports have to be located in the domain.

👁️ Preview: display supports as black triangles.

![topopt-comec_supports](https://github.com/user-attachments/assets/c21bb4d2-9b11-4af3-8fb9-6040a54aef52)

### Materials section
Choose an initialization type (while respecting the volume fraction):
* uniform, where each voxel will have the same density (default)
* around activity points, where material will be mostly around the forces and the supports
* random, who knows!

You have to set at least one material with the classic characteristics:
* Young’s Modulus
* Poisson’s Ratio

You can assign a colour do differentiate the materials.

👁️ Preview: display the materials as shades of the selected colour.

![topopt-comec_material](https://github.com/user-attachments/assets/e5f92548-068b-4c7c-899d-af3967839a76)

### Optimizer section
The optimizer is a SIMP method with linear optimization based on a modified version of [165-line topology optimization code](https://www.topopt.mek.dtu.dk/Apps-and-software/Topology-optimization-codes-written-in-Python) from DTU.
Here are the main steps for each iteration:
* Finite element analysis to get the displacement vector
* Filtering
* Optimality criterion update

If no output force is defined, the classic optimization algorithm for rigid structure will be used. Otherwise, the modified algorithm for compliant mechanisms will be used. The difference between the 2 versions of the algorithm lies in the filtration. If 

Two filters are available:
* sensitivity: averages sensitivities to ensure stable and physically meaningful optimization gradients
* density: smooths the material distribution to avoid checkerboard patterns and mesh dependency

It is however possible to run without any of them.

One the filter chosen, there many parameters to tweak:

* The penalization parameter penalizes the intermediate densities. The higher, the faster the shades of grey will disappear.

* The eta parameter is an exponent coefficient in the OC update to controls aggressiveness of density updates. The lower, the slower and more stable, the higher, the faster but riskier.

* The maximum change parameter limits the material displacement between the iterations. Similarly to eta, the lower, the slower but more stable, the higher, the faster the result appears but often at a result quality cost.

* The number of iterations let you control the convergence. In general you will get a good result starting around 30 iterations.

To speed up the process for big mechanisms, you can chose the iterative solver. It has been carefully chosen to give the faster results: Gradient Conjugate with Jacobi preconditioning.

![topopt-comec_optimizer](https://github.com/user-attachments/assets/dbca63f3-67b4-4f44-b18e-9d380ef59271)

### Analysis section
Once you have a result, you can analyze it through the following characteristics:
* Does it contains some checkerboard patterns?
* Is it watertight?
* Is is thresholded?
* Is is efficient?

### Displacement section
Analyze is good, seeing the mechanism in action is even better! You can here see how it will move when the input force is applied.

The displacement value is the total displacement, which means each iteration will move a fraction of it.

If one iteration is set, a simple linear projection will be rendered, otherwise a more complex algorithm will be operated.

👁️ Preview: display the displacement directions at some positions as red arrows.

![topopt-comec_displacement](https://github.com/user-attachments/assets/48e16274-24a3-4beb-8b01-9499c8076b0a)

## Footer
In the footer, you will find the create button surrounded by a nice orange animation. After clicking create, you will have the possibility to stop the process.

Next to it is the binarizer to threshold the result. This will give you a pure black and white plot.

Finally, you can save your result as
* png → to set it as background
* vti → visualize in [Paraview](https://www.paraview.org/)
* stl → process in CAD (here in [Blender](https://www.blender.org/)) or 3D print it
* 3mf → keep colours/materials (view in [FreeCAD](https://www.freecad.org/))

![topopt-comec_exports](https://github.com/user-attachments/assets/c11967b9-7617-40e7-90e0-2a59b7a3425d)

# Bottom bar
It displays the latest logs line on the left for 3 seconds, and a loading bar on the right.
It informs the user about the current status, and helps to debug.

---
# Tests
Some checks and tests are integrated in the GitHub workflow thanks to the *.github/workflows/tests.yml* file:
* 🇷 ruff: analyze the code
```cmd
ruff check .
```
* ⚫ black: format the code
```cmd
black --check .
```
* 🦎 lizard: analyze the complexity of the code
```cmd
lizard -L 150 -C 30 -w .
```
* 🐍 pytest: test the core functionalities
```cmd
pytest
```
<img width="1058" height="400" alt="image" src="https://github.com/user-attachments/assets/1b13cb3a-501f-4fe3-99b6-7e0dac5bd7f5" />

---
# Architecture

## File structure
```
Topopt-Comec
├── app
│   ├── core
│   │   ├── analyzers.py
│   │   ├── displacements.py
│   │   ├── fem.py
│   │   ├── initializers.py
│   │   └── optimizers.py
│   ├── ui
│   │   ├── exporters.py
│   │   ├── icons.py
│   │   ├── main_window.py
│   │   ├── parameter_manager.py
│   │   ├── plotting.py
│   │   ├── themes.py
│   │   ├── widgets.py
│   │   └── workers.py
│   └── cli.py
├── icons
│   └── ....svg
├── results
│   ├── ....png
│   ├── ....stl
│   ├── ....vti
│   └── ....3mf
├── tests
│   ├── conftest.py
│   ├── presets_test.json
│   └── test_....py
├── .gitignore
├── main.py
├── presets.json
├── README.md
└── requirements.txt
```

## Diagrams

### Workflow
<img width="1026" height="646" alt="architecture" src="https://github.com/user-attachments/assets/c068fe78-9d29-4028-b73c-9ea445aa15f1" />

### Mermaid
⚠️Auto generated, contains errors, to be corrected⚠️
```mermaid
flowchart TB

%% ===== Entry =====
main_py["main.py"]
cli_py["app/cli.py"]
presets_json["presets.json"]

main_py --> ui_main
main_py -->|--preset flag| cli_py
cli_py --> presets_json

%% ===== UI =====
subgraph UI
    ui_main["app/ui/main_window.py"]
    widgets["widgets.py"]
    plotting["plotting.py"]
    param_mgr["parameter_manager.py"]
    themes["themes.py"]
    icons_py["icons.py"]
    exporters["exporters.py"]
    workers["workers.py"]

    ui_main --> plotting
    ui_main --> param_mgr
    ui_main --> widgets
    widgets --> themes
    widgets -->|Create click| workers
end

%% ===== CORE =====
subgraph CORE
    init["initializers.py"]
    opt["optimizers.py"]
    ana["analyzers.py"]
    disp["displacements.py"]
    fem["fem.py"]
end

workers --> init
workers --> opt
workers --> ana
workers --> disp
workers --> fem

workers -->|update UI| widgets
workers --> exporters

%% ===== Resources =====
icons_folder["icons/*.svg"]
results["results/*.png *.stl *.vti *.3mf"]
tests["tests/test_*.py"]
gh[".github/test.yml"]

icons_py --> icons_folder
exporters --> results
gh --> tests
tests --> main_py
```
---
💬 Contributions, feedback, and ideas are always welcome!
