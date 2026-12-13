# measure-zero

An opinionated 300mm PCB ruler.

![](doc/stitched.jpeg)

![](render/render1_cropped.png)

<img width="1163" height="237" alt="Screenshot 2026-09-27 at 3 54 18 PM" src="https://github.com/user-attachments/assets/3d7c794a-21d4-488b-8077-18565eddda19" />


It has:

 - mm tick marks
 - quarter-inch tick marks 
 - Footprints of common parts
 - Common vias
 - **Angle and rounded corner stencils**
 - Common screw holes (M2, M2.5, M3, M4)
 - Other holes for tracing (5mm, 8mm, 10mm, 15mm)
 - A 5mm keychain hole
 - ENIG finish
 - Isometric tricolor hexagon design on the back


 <img src="render/back.png" style="width: 50%">


 ## Why I made this project

 I just thought that a PCB ruler would be pretty cool. I thought this project would be really simple, but I still learned some interesting things. And I improved my kicad skills, especially regarding graphics manipulation. I learned about "Edit Text and Graphics Properties," which was an absolute life saver for putting moving and copying graphics onto different layers. Also because I decided to add an inch scale I had to switch between grid sizes, which was a bit painful. But I made something cool in the end.


 If you want one for yourself, gerbers are in `PCB/measure_zero/production`. You can get 5 for $25, or about $2 per unit in bulk.

 ## Schematic

 ![](doc/schematic.png)

 All the footprints are DNP of course.

 ## PCB

 ![](doc/pcb.png)

 With overflowing back design:

 ![](doc/pcb2.png)

 ## 3D Model Screenshots

 Here it is in Blender and in a STEP viewer:

 ![](doc/blend.png)
 ![](doc/step.png)


## BOM

|Item         |Cost (USD)  |
|-------------|------|
|5x PCB       |25.94 |
|Shipping     |3.3   |
|Taxes        |3     |
|**Total Cost**   |32.24 |
