# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 2-11-2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Launch Autodesk Fusion 360 and start a new design from the File menu.
Choose the Front view (XY Plane) as the sketch plane, then click Create
Sketch so the canvas turns to face you.

<img width="401" height="382" alt="image" src="https://github.com/user-attachments/assets/99ac9a66-de8e-4468-ae0a-f7ccc45db8ee" />

2. Using the Line tool, draw a horizontal and a vertical reference line through
the sketch centre (origin). Their intersection marks the centre of the fork's
rounded, eye end, so make sure both lines pass exactly through the origin
and, if needed, convert them to construction lines so they do not form part
of the final profile.

<img width="462" height="362" alt="image" src="https://github.com/user-attachments/assets/9700f593-f03d-4d1e-99a5-26c5407932c2" />

3. At the intersection point, use the Centre Diameter Circle tool to create two
concentric circles: an outer circle of Ø32 mm and an inner circle of Ø16
mm. Apply the dimensions using Sketch Dimension, and check that both
circles are centred on the origin and fully constrained (the sketch lines turn
black).

4. From the top and bottom points of the Ø32 mm circle, draw two horizontal
lines to the right, each extending 36 mm from the circle centre. Apply
Tangent constraints where the lines meet the circle so the transition is
smooth, then connect the right ends of the two lines with a vertical line to
close the shape.

<img width="520" height="368" alt="image" src="https://github.com/user-attachments/assets/35d3ccb3-ef42-4856-9f1b-88359fc968e0" />

5. Use the Trim tool to remove the extra circle and line segments, hovering
over each one to preview what will be deleted before clicking. This leaves
a closed profile with a rounded left end, a height of 32 mm, and a Ø16 mm
hole. Verify that the profile is closed, then click Finish Sketch.

<img width="506" height="322" alt="image" src="https://github.com/user-attachments/assets/1e0427e2-e60a-4397-a327-b25346c7168b" />

6. Select the outer profile, leaving the Ø16 mm hole region unselected so that
it stays open, and choose Extrude. Set the distance to 40 mm and choose
Symmetric as the direction so that the block extends evenly on both sides
of the sketch plane. This creates the width shown in the Right view. Click
OK to confirm.

7. Start a new sketch on the top face of the block or on the XZ Plane. Draw
an 18 mm wide rectangle centred on the reference line. Begin it at the
rounded end and extend it toward the right, stopping before the block's far
end as shown in the Top view. Use Sketch Dimension to fix the width and
the length, then click Finish Sketch.

8. Choose Extrude, select the rectangle, set the operation to Cut, and set the
extent to Through All. This creates the slot and leaves two arms, each 11
mm thick on either side of the 18 mm slot, forming the fork.

<img width="510" height="563" alt="image" src="https://github.com/user-attachments/assets/8995779b-8444-472e-b778-2a8ea2405f7e" />

9. Check that the Ø16 mm hole passes through both fork arms by rotating the
model and looking through the eye. If it doesn't, create a sketch on the
Front view (XY Plane), draw a Ø16 mm circle at the eye centre, and use
Extrude with Cut and Through All in both directions so the hole runs fully
through both arms.

10. Start a sketch on the Right view (YZ Plane) or on the block's end face.
Draw a centred Ø18 mm circle with the Circle – Center Diameter Circle
tool, snapping its centre to the middle of the face. Add its dimension using
Sketch Dimension and click Finish Sketch.

  11.Select the circle and use Extrude to extend it 32 mm outward from the
block. Set the operation to Join so that the new cylinder merges with the
block and forms the rod as a single body.

12. Check the dimensions against the orthographic drawing:
R16 and Ø16 mm for the eye

36 mm from the hole centre to the block end

52 mm overall fork length

40 mm width

32 mm height

11 mm arm thickness

18 mm slot width

Ø18 mm diameter by 32 mm length for the rod.

Then save the completed model.

13. Open the Drawing workspace and create an ISO-standard drawing with
Front, Top, Right, and Isometric views. In the Right view, show the Ø18
mm rod with centre lines and the Ø16 mm hole as hidden lines. Add the
required dimensions, check each view for correct alignment and
completeness, and save the drawing.


## INPUT:

<img width="465" height="323" alt="image" src="https://github.com/user-attachments/assets/aad5d2da-24ff-42eb-bf2e-28c93edffa6e" />


## OUTPUT:

<img width="627" height="435" alt="image" src="https://github.com/user-attachments/assets/c37bcc47-6516-4ee8-9470-92cba61a50ec" />

<img width="597" height="427" alt="image" src="https://github.com/user-attachments/assets/e11e160c-07ef-4356-be83-2dc25220f93c" />


## RESULT:
Thus, 3D model is created from orthographic projection.
