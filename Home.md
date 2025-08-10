Welcome to the Topopt-Comec wiki!
=================================

All command are located in the right hand side foldable panel.

The panel contains
* a header (title, info, display mode)
* a preset container (pull-down, save, delete)
* 7 foldables sections
* a footer (create, binarize, save)
* a bottom bar (logs, loading bar)

# Header
The info button is a link to the project GitHub page.
The display mode button is a light/dark mode switch:
![topopt-comec_display-mode](https://github.com/user-attachments/assets/a45f60b4-0817-433d-ad8c-c748312d416f)

# Foldables sections

## Dimensions section
Set the size of the rectangle frame. For a 2D mechanism, set the Z-axis to 0.
Then set the volume fraction (between 0 and 1) to fill the domain.

👁️ Preview: display the frame with the axis scale and label.

## Void Region section
You have the possibility to add a void region in the domain. It can be either a square or a circle (cube or sphere in 3D).
Give it a center inside the domain and a radius.
There is a project to add more than 1 void section.
![topopt-comec_void-region](https://github.com/user-attachments/assets/2ec545ec-0937-45be-a296-ddb5d3547abd)

👁️ Preview: display a green doted frame.


## Forces section
You have to set at least one input force (red) and one output force (blue).
The center of each force have to be located in the domain.
A force without direction will not be considered.
There is a project to add more or less than 2 output force.

👁️ Preview: display a forces as red and blue arrows.

## Supports section
Supports are fixed part on which the materials can hand on.
The supports have to be located in the domain.
At least one support have to be set.
There is a project to add more or less than 4 supports.

👁️ Preview: display a supports as black triangles.

## Material section
Set the characteristics (Young’s Modulus and Poisson’s Ratio) of the material.
On top of that you can set it with your favourite colour.

👁️ Preview: display the material as shades of the selected colour.

## Optimizer section
The optimizer is a SIMP method with linear optimization based on a modified verison of [165-line topology optimization code](https://www.topopt.mek.dtu.dk/Apps-and-software/Topology-optimization-codes-written-in-Python) from DTU.
This section doesn't have a preview display the material as shades of the selected colour.

2 filter are available:
* sensitivity: averages sensitivities to ensure stable and physically meaningful optimization gradients
* density: smooths the material distribution to avoid checkerboard patterns and mesh dependency
In general you will get a good result starting a around 30 iterations.

## Displacement section
One you have a result, you can see how it will move when the input force is applied.
The displacement value it the total displacement, which means each iteration will move a fraction of it.
If one iteration is set, a simple linear projection will be rendered, otherwise a more complex algorithm will be operated.

👁️ Preview: display the displacement directions at some positions as red arrows.

# Footer
In the footer, you will find the create button surrounded by a nice orange animation. After clicking create, you will have the possibility to stop the process.
Next to it is the binarizer to threshold the result. This will give you a pure black and white plot.
Finally, you can save your result as
* png, to set it as your new background
* vti, to see it even better in Paraview
* stl, to process it in your favorite CAD software, or 3D print it

# Bottom bar
It displays the last logs line on the left for 3 seconds, and a loading bar on the right.
It informs the user about the current status, and helps to debug.