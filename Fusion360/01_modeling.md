# **Fusion 360 Lesson Plan + Fully Fleshed-Out Project: Multi-Angle Phone Stand (Parametric Design)**  
Student level: Intermediate (already mastered sketches → extrude; needs practice with construction planes, angled planes, projections, parametrics)

---

# **Overview**
This lesson plan teaches intermediate-to-advanced Fusion 360 techniques through a structured curriculum **centered around one capstone project**:  
👉 **A Parametric Multi-Angle Phone Stand** with adjustable angles, fillets, cutouts, ergonomic features, and manufacturing-ready drawings.

You will practice:
- Construction planes (offset, midplane, angled)
- Projecting geometry
- Parametric modeling (parameters driving geometry)
- Joints & assemblies (optional advanced)
- Create sketch from faces
- Fillets/chamfers + design for manufacturability (DFM)
- Preparing for 3D printing (slicing, tolerancing)

---

# -------------------------
# **PART 1 — LESSON PLAN**
# -------------------------

## **Lesson 1 — Mastering Parameters & Driven Geometry**
### Skills:
- Creating and organizing user parameters  
- Using parameters to control sketch dimensions  
- Using parameters to drive features (extrudes, fillets, hole sizes)  
- Updating the model dynamically  

### Mini-Exercise:
- **Detailed Instructions:**
  1. Open Fusion 360 and create a new design.
  2. Go to the "Modify" menu and select "Change Parameters."
  3. Add three user parameters:
     - `height` = 50 mm
     - `width` = 30 mm
     - `slot_thickness` = 5 mm
  4. Create a new sketch on the XY plane.
  5. Draw a rectangle with dimensions driven by `width` and `height` parameters.
  6. Add a smaller rectangle inside the first one to represent the slot, using the `slot_thickness` parameter for its width.
  7. Use constraints to center the slot within the larger rectangle.
  8. Extrude the sketch to create a 3D block.
  9. Test the parameters by changing their values and observing the dynamic updates in the model.

---

## **Lesson 2 — Construction Planes**
### Skills:
- Offset Plane  
- Midplane  
- Plane at Angle (critical for multi-angle stand)  
- Tangent plane (for curved geometry—forward looking)  

### Mini-Exercise:
- **Detailed Instructions:**
  1. Start a new design in Fusion 360.
  2. Create a new sketch on the XY plane.
  3. Draw a rectangle to represent the base of the wedge.
     - Set the base dimensions to 50 mm x 100 mm.
  4. Finish the sketch and extrude the rectangle to a height of 20 mm.
  5. Select the top face of the extruded block.
  6. Go to the "Construct" menu and choose "Plane at Angle."
  7. Select one of the vertical edges of the block and set the angle to 30°.
  8. Create a new sketch on the angled plane.
  9. Draw a triangle or wedge shape on the angled plane, ensuring it intersects the block.
  10. Use the "Extrude" tool to cut the wedge shape from the block.
  11. Inspect the final wedge and adjust the angle if needed.

---

## **Lesson 3 — Project & Intersect Geometry**
### Skills:
- Project (P)  
- Intersect  
- Slice  
- Use projected geometry to constrain angled sketches  

### Mini-Exercise:
- **Detailed Instructions:**
  1. Open Fusion 360 and create a new design.
  2. Create a new sketch on the XY plane.
  3. Draw a rectangle to represent the base of the wedge.
     - Set the base dimensions to 50 mm x 100 mm.
  4. Finish the sketch and extrude the rectangle to a height of 20 mm.
  5. Select the top face of the extruded block.
  6. Go to the "Construct" menu and choose "Plane at Angle."
  7. Select one of the vertical edges of the block and set the angle to 30°.
  8. Create a new sketch on the angled plane.
  9. Draw a triangle or wedge shape on the angled plane, ensuring it intersects the block.
  10. Use the "Extrude" tool to cut the wedge shape from the block.
  11. Inspect the final wedge and adjust the angle if needed.

---

## **Lesson 4 — Component Structure + Assemblies**
### Skills:
- Components vs bodies  
- Joint origins  
- Rigid + revolute joints (optional for adjustable stand)  
- As-built joints  

### Mini-Exercise:
- **Detailed Instructions:**
  1. Open Fusion 360 and create a new design.
  2. Create two components: "Hinge Body" and "Hinge Pin."
  3. For the "Hinge Body":
     - Create a sketch on the XY plane.
     - Draw two concentric circles with diameters of 20 mm and 10 mm.
     - Extrude the sketch to a height of 10 mm.
  4. For the "Hinge Pin":
     - Create a sketch on the same plane.
     - Draw a circle with a diameter of 8 mm.
     - Extrude the sketch to a height of 12 mm.
  5. Assemble the hinge:
     - Use the "As-Built Joint" tool to create a revolute joint between the pin and the body.
     - Test the joint by rotating the pin to ensure smooth movement.

---

## **Lesson 5 — DFM: Fillets, Strength, Printability**
### Skills:
- Adding fillets/chamfers for stress relief  
- Designing for 3D printing (overhangs, bridging, no supports)  
- Wall thickness standards  

### Mini-Exercise:
- **Detailed Instructions:**
  1. Open Fusion 360 and create a new design.
  2. Import or create a simple 3D object (e.g., a rectangular block).
  3. Select the edges where stress relief is needed.
  4. Go to the "Modify" menu and choose "Fillet."
  5. Set the fillet radius to 5 mm and apply it to the selected edges.
  6. For chamfers:
     - Select edges that require support removal.
     - Go to the "Modify" menu and choose "Chamfer."
     - Set the chamfer distance to 3 mm and apply.
  7. Inspect the object to ensure all overhangs and stress points are optimized for 3D printing.

---

## **Lesson 6 — Final Outputs**
### Skills:
- 2D drawings  
- Exploded views  
- Appearance + render  
- Export for CAM / slicing  

### Mini-Exercise:
- Generate a drawing for a simple bracket with dimensions populated from parameters.

---

# -----------------------------------------
# **PART 2 — FULL PROJECT: MULTI-ANGLE PHONE STAND**
# -----------------------------------------

## **Project Summary**
Build a **Parametric Multi-Angle Phone Stand** that:
- Allows multiple viewing angles  
- Is fully parameter-driven  
- Uses angled construction planes  
- Uses projected geometry  
- Includes fillets + lightening cutouts  
- Is optimized for 3D printing  

This is a **2–3 hour project** for intermediate users.

---

# **Step-By-Step Build**

## **Step 1 — Create Parameters**
Go to: **Modify → Change Parameters**

Create the following:

| Parameter | Value | Purpose |
|----------|--------|---------|
| `phone_width` | 75 mm | Typical phone width |
| `phone_thickness` | 12 mm | Clearance for case |
| `base_length` | 110 mm | Stand footprint |
| `base_thickness` | 8 mm | Structural thickness |
| `angle1` | 60 deg | First viewing angle |
| `angle2` | 45 deg | Second viewing angle |
| `lip_height` | 12 mm | Front lip retaining phone |
| `lip_thickness` | 4 mm | Thickness of retaining lip |
| `back_support_height` | 90 mm | Height of angled back |
| `cutout_radius` | 20 mm | Lightening cutout in back |

This makes the design **fully parametric**.

---

## **Step 2 — Base Sketch**
1. Create a new component: **Phone_Stand_Base**  
2. New sketch on XY plane  
3. Draw a rectangle:  
   - Width = `phone_width + 10 mm` clearance  
   - Length = `base_length`  
4. Extrude up: `base_thickness`

---

## **Step 3 — Create an Angled Construction Plane**
1. Select the back edge of the base  
2. **Construct → Plane at Angle**  
3. Input angle: `angle1`  

This is the first viewing angle.

Make another angled plane:
- Select same edge  
- Angle: `angle2`

---

## **Step 4 — Create the Back Support on Angled Plane**
1. Create sketch **on Plane(angle1)**  
2. Draw a rectangle:  
   - Width = same as base  
   - Height = `back_support_height`  
3. Project the back edge of the base (P key)  
4. Constrain the support rectangle bottom onto projected edge  
5. Extrude “to object” until it meets the base (join operation)

Repeat steps for Plane(angle2) **if modeling a multi-position stand with two arms**.

---

## **Step 5 — Create the Phone Support Lip**
1. Sketch on the base top face  
2. Draw lip outline:  
   - Position at front edge  
   - Height = `lip_height`  
   - Thickness = `lip_thickness`  
3. Extrude upward  

Fillet inside corner for comfort.

---

## **Step 6 — Add Lightening Cutout**
1. Sketch on back support face  
2. Draw circle: `cutout_radius`  
3. Position centered horizontally  
4. Extrude cut through the back

---

## **Step 7 — Strength Fillets**
Add fillets:
- Back support → base: 5–10 mm  
- Lip → base: 3 mm  
- Top corners: optional rounding for aesthetics  

---

## **Step 8 — Optional Advanced: Make an Adjustable Hinge Version**
If you want the phone stand to **click into multiple angles**, create:

### Components:
- Base  
- Back Support Arm  
- Pivot Pin  

### Tools:
- Revolute joints  
- Joint limits  
- Construction offset planes for hinge holes  

### Workflow:
1. Add two side arms  
2. Add matching holes  
3. Insert a pin  
4. Use **As-Built Joint** to assemble  

This allows the phone stand to physically rotate.

---

## **Step 9 — Prepare for 3D Printing**
### Modify for Printability:
- Ensure minimum wall thickness = 2.5 mm  
- Add chamfers on underside edges to reduce elephant-foot  
- Add fillets to reduce layer stress concentration  

### Export:
- **File → 3D Print → Send to slicer or save .STL**

---

## **Step 10 — Create Technical Drawing**
1. File → Create Drawing → From Design  
2. Add top, front, right views  
3. Insert parameter-driven dimensions (Fusion will automatically update if parameters change)

---

# ------------------------------
# **Deliverables (Student Should Finish With)**
# ------------------------------
- A fully parametric 3D model with multiple viewing angles  
- Use of angled construction planes  
- Clean projected geometry  
- Beautiful filleted and manufacturable geometry  
- STL ready for 3D printing  
- A drawing sheet showing dimensions and annotation  

---

# ------------------------------
# **OPTIONAL CHALLENGES (For Mastery)**
# ------------------------------
✔ Add a cable-routing slot under the phone  
✔ Add rubber insert pockets for anti-slip pads  
✔ Add branding or custom text using **Emboss**  
✔ Convert it into a fold-flat travel version  
✔ Use a **form** to create a curved ergonomic back  

---

If you'd like, I can also:  
✅ Generate **step-by-step screenshots**  
✅ Produce **a printable PDF lesson plan**  
✅ Build a **Fusion 360 timeline breakdown**  
✅ Provide **a parametric variable table** optimized for students
