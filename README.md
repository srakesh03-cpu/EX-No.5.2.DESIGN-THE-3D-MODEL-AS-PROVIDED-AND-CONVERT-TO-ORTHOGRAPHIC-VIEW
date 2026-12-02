# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:


## Example dimensions:


- Tabletop length: 1000 mm
- Tabletop width: 600 mm
- Tabletop thickness: 40 mm
- Leg size: 50 × 50 mm
- Leg height: 700 mm
- Leg inset from edges: 50 mm

  
## STEP 1. Create a new design


1. Open Fusion 360.
2. Select File > New Design.
3. Create a New Component.
4. Set the units to millimeters.


## STEP 2. Create the tabletop


1. Select the XY Plane.
2. Click Create Sketch.
3. Select Rectangle > Center Rectangle.
4. Click the origin.
5. Draw the rectangle.
6. Press D for Sketch Dimension.
7. Set the length to 1000 mm.
8. Set the width to 600 mm.
9. Click Finish Sketch.
10. Select Extrude.
11. Enter 40 mm.
12. Set the operation to New Body or Join.
13. Click OK.

<img width="1000" height="532" alt="Screenshot 2026-12-02 212833" src="https://github.com/user-attachments/assets/e387afbd-6e0f-45f0-b1e3-5f50c140bfb4" />



## STEP 3. Create the four leg profiles


1. Select the top face of the tabletop.
2. Click Create Sketch.
3. Select Rectangle > 2-Point Rectangle.
4. Draw a rectangle near one corner.
5. Set its size to:
   - Length: 50 mm
   - Width: 50 mm
6. Position it 50 mm from the two nearby edges.
7. Draw three more rectangles at the other corners.
8. Give all four rectangles the same dimensions: 50 × 50 mm.
9. Click Finish Sketch.
You should now see four closed rectangular profiles on the tabletop.


## STEP 4. Extrude the legs


1. Select all four rectangular profiles.
2. Click Extrude.
3. Drag the arrow downward.
4. Enter 740 mm.
The distance is:

Tabletop thickness + leg height = 40 + 700 = 740 mm
5. Set the operation to Join.
6. Click OK.
The four legs should now extend downward from the tabletop.


## STEP 5. Add edge fillets


1. Select the outer edges of the tabletop.
2. Select Modify > Fillet.
3. Enter a small radius, such as 2 mm.
4. Click OK.
5. Repeat for the leg edges if required.

<img width="1072" height="590" alt="Screenshot 2026-12-02 212819" src="https://github.com/user-attachments/assets/a3c5d7ff-3540-499f-8b0d-7c0f7f8edd77" />

   
## STEP 6. Check the model


1. Select Inspect > Measure.
2. Check the tabletop and leg dimensions.
3. Rotate the model to confirm that all four legs touch the tabletop.
4. Select Modify > Appearance to add a material or color.
5. Save the design.

## INPUT
![image](https://user-images.githubusercontent.com/113594316/199412055-fa1f658d-65f4-42c2-9c3c-78c93512e905.png)

## OUTPUT
<img width="1225" height="571" alt="Screenshot 2026-12-02 212743" src="https://github.com/user-attachments/assets/2cad520b-eaed-49f7-abe5-ff2f46ecfd4e" />

## RESULT
 Above model created successfully



## RESULT:
Thus, the given 3D model is converted into orthographic view.
