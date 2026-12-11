# Experiment:1.2

**DESIGN AND DRAFT THE GIVEN SKETCHES IN MODELLING SOFTWARE**

**Aim:**

To sketch the given drawing with dimensions using fusion 360 tool.

**Requirements:**

1.  Autodesk fusion 360
2.  Windows 10
3.  16 GB of RAM (integrated graphics recommend 1 GB or more)
4.  2.5 Mbps or faster download; 500 Kbps or faster upload

**Procedure:**

Step 1: Set Up Reference Axes & Base Grid

1.  Draw the main vertical and horizontal centerlines so that they cross at the origin (0, 0).
2.  Offset the vertical centerline 50 mm to the left and 50 mm to the right, giving parallel centerlines at x = -50 and x = +50.
3.  Offset the horizontal centerline 60 mm up and 60 mm down, giving horizontal lines at y = +60 and y = -60.
4.  Mark the centres of the 6 outer holes:
    - **Top-left:** (-50, 60)
    - **Top-right:** (50, 60)
    - **Middle-left:** (-70, 0), which is 20 mm further left of x = -50
    - **Middle-right:** (70, 0), which is 20 mm further right of x = +50
    - **Bottom-left:** (-50, -60)
    - **Bottom-right:** (50, -60)

---

<img width="765" height="639" alt="fig_01" src="https://github.com/user-attachments/assets/a6ae67b1-2bc9-4049-8499-9a650b9a13b0" />


Step 2: Draw Central Geometry

1.  From the centre origin (0, 0):
    - Draw the innermost circle with a radius of **R16**.
    - Draw the concentric reference circles with radii **R21**, **R32** and **R40**.
2.  Construct the central web pattern:
    - Draw vertical parallel offset lines at x = ±3 through the centre (a total gap width of 6 mm).
    - Construct 6 radial slots (spokes) in the ring between **R21** and **R32**.

---

<img width="705" height="585" alt="fig_02" src="https://github.com/user-attachments/assets/99828ba3-7665-4cfe-a9fb-950446ba9994" />


Step 3: Construct Outer Circular Features

1.  **Hole circles:** Draw circles of radius **R15** at all 6 outer centre points.
2.  **Outer bosses:**
    - At top-left (-50, 60), top-right (50, 60), bottom-left (-50, -60) and bottom-right (50, -60), draw outer arcs of radius **R21**.
    - At middle-left (-70, 0) and middle-right (70, 0), draw outer concentric circles of radius **R20**.

Step 4: Connect Tangent Lines & Fillets

1.  **Outer straight tangents:** Draw straight lines tangent to the outer arcs, connecting:
    - the top-left arc (R21) to the middle-left arc (R20)
    - the bottom-left arc (R21) to the middle-left arc (R20)
    - the top-right arc (R21) to the middle-right arc (R20)
    - the bottom-right arc (R21) to the middle-right arc (R20)

---

2.  **Top and bottom inner fillets:**
    - Create internal tangent fillets of radius **R20** joining the top-left arc (R21) and the top-right arc (R21), resting smoothly against the central **R40** boundary.
    - Create identical **R20** internal fillets at the bottom, joining the bottom-left arc (R21) and the bottom-right arc (R21).

<img width="862" height="609" alt="fig_03" src="https://github.com/user-attachments/assets/bd263434-2e0c-4814-bcd5-2f543ed79ce7" />


Step 5: Final Cleanup & Dimensioning

1.  Trim all the overlapping construction geometry so that only a clean outer boundary and the inner features remain.
2.  Add the centerlines, dimensions, hatch/shading and radius annotations so the sketch matches the technical drawing.

---

**Output:**
<img width="1077" height="768" alt="fig_04" src="https://github.com/user-attachments/assets/a9ed0953-d8a1-450a-964e-588817d2cc48" />


<p align="center"><img src="assets/fig_05.png" width="97%"></p>

---

**Result:**

THUS the given sketch is drawn and drafted using fusion 360 tool.
