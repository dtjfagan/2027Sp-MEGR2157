# Week 4: Bending Stress and Stiffness

<div class="section-box" markdown>

## Agenda

This week you will continue to learn how to design using strength and to design using deflection. Furthermore, you will compare the two distinct outcomes then learn to properly select the appropriate geometry.

- Reach out to the TAs about your grade first
- Snipping tool for taking screen shots
- Use the Issue Tracker
- Bring your Machinery's Handbook next week
- Notes from the TAs about work [HERE](https://docs.google.com/document/d/1sjDu-8vghzbiK5iQ99el8D7R_jMCd-F4bPpnZjdrnYI/edit?usp=sharing)
- Questions
- Objectives:
    - bar vs beam
    - Design for Stiffness under bending
    - Design for Strength under bending
    - Be able to use Section Moduli
- Assignment
- Lecture
- Exam Prep Assessment

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 4 slides: Bending Stress and Stiffness" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A4: Motor Mount

#### Instructions

This week you obtain working knowledge designing a motor mount. You approach the design in two distinct directions: the first is obtained from stress and the second is from deflection using the beam calculations. Turn in the assignment through your portfolio, including CAD files, pictures of sketches, drawings, calculations, writings etc., in the Design Assignments tab. **Submit a pdf through canvas.** Make sure your assignment is legible and laid out in a structured manner.

- *If applicable, scan your written work and **embed** it in your assignment page in your portfolio.*

#### Readings

*Machinery’s Handbook*, 32nd Edition

- Beams: Beam Calculations, pg. 256 to 274

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. A thorough example of documentation can be found [HERE](https://uncc.instructure.com/eportfolios/2995/Home/Design_a_Simple_Machine).

- Document each step in the process, no step is too small.
- Document the process which includes many pictures with an overview of images.
- Detail any mistakes throughout the process.
- Actual time it took from start to finish.
- Have a Lessons Learned section

**Failure to put a *link* for downloading your CAD file will result in a 15% deduction to your final grade.**

**Failure to input *headers* in your assignment will result in a 15% deduction to your final grade.**

#### Description

Design a motor mount using the Brushed 24V DC Gear Motor 3.6Kg.cm/46RPM w/ 99.5:1 Planetary Gearbox [HERE](https://www.omc-stepperonline.com/brushed-24v-dc-gear-motor-3-6kg-cm-46rpm-w-99-5-1-planetary-gearbox-pa28-28245800-g100) which attaches to the rigid wall **A**. For **both features,** first design for yield strength and then design for a maximum deflection of .30 mm at the free end. You may select [ABS](https://omnexus.specialchem.com/selection-guide/acrylonitrile-butadiene-styrene-abs-plastic), [PETG](https://www.matweb.com/search/DataSheet.aspx?MatGUID=4de1c85bb946406a86c52b688e3810d0&ckck=1), or [PLA](https://www.matweb.com/search/DataSheet.aspx?MatGUID=ab96a4c0655c4018a8785ac4031b9278) as a motor mount material. When designing the motor mount take into account a safety factor of 3 and neglect the weight of the motor. For steps 1 and 2 draw an **FBD** of the forces and a concept of your design. Research the design of different motor mounts and place the links in an appendix on your page. Make justifiable approximations in your design to simplify your analysis (i.e. use the beam calculations). Follow Appendix B for the initial approach to set up the design analysis.

<figure markdown>
![Side view of the motor held by an L-shaped mount attached to rigid wall A, with force P acting on the motor shaft toward the wall](images/a4-figure1-motor-and-wall.png){ width="340" }
<figcaption>Figure #1. Shows motor, the rigid wall and the force received on the shaft of the motor, where P = 300 N.</figcaption>
</figure>

**In order to get credit for the assignment you must use Headers in documentation.** For example:

- **Feature 1** ...
- **Feature 2** ...
- **Sketch** ...
- **CAD Model (Parametric)** ...

#### Outline

1. (30%) **Feature 1:** Design a feature of the mount that is attached to the motor. (See Appendix B for clarification.) Assume the deflection of the feature attached to the wall is zero and the derivative with respect to x is also zero (aka treat as a cantilever beam). Assume the safety factor accounts for the holes for the motor shaft and the screws in your calculation. Determine the cross-sectional area geometry using the beam **bending equations from the lecture**. (Make sure to provide analysis for both stress and deflection.)
    1. (2%) List all the knowns and unknowns.
    2. (5%) Sketch an FBD of the feature.
    3. **(20%) Model the equations and symbolically solve.**
    4. (3%) Numerically solve for the cross-sectional geometry.
2. (30%) **Feature 2:** Design a feature of the mount to be attached to the wall. Assume the rigid wall A can support bolts. Determine the cross-sectional geometry using the beam **bending equations discussed (both stress and deflection equations) in lecture**. Choose a material for the mount with enough yield strength.
    1. (2%) List all the knowns and unknowns.
    2. (5%) Sketch an FBD of the feature.
    3. **(20%) Model the equations and solve them symbolically.**
    4. (3%) Numerically solve for the cross-sectional geometry.
3. (10%) On paper, sketch the motor mount design as an isometric view. (Determine the dimensions from the previous problems.)
4. (30%) Generate a 3D CAD model of the motor mount.
    1. (6%) Design features on the motor mount to minimize deflection.
    2. **(20%) Where appropriate, use parametric modeling techniques to design.**
    3. (4%) Create clearance holes for the shaft and bolts (3.4 mm clearance holes for bolts).

#### 2157 Students Only

**(20%) Topic:** Drawings

##### Instructions

- Using your finished **3D CAD model** of the motor mount, create a **multiview drawing** in CAD.
- Include the **Front View, Right Side View, Top View, and an Isometric View** on the sheet.
- Apply **ASME standard conventions** for:
    - View alignment and placement
    - Line types (hidden lines, centerlines, visible lines)
    - Projection method (third-angle projection)

##### Dimensions

- **Size dimensions**: Width, height, depth of each part or feature.
- **Location dimensions**: The position of holes, edges, and other features relative to datums or reference geometry.
- **Hole callouts**: Example — *Ø3.4 mm clearance holes for M3 bolts*, using proper annotation format.
- Dimension so that the **part can be manufactured without referencing the CAD model**.
- Avoid redundant or over-dimensioning — follow the “**fully define, but don’t repeat**” rule.

##### Best Practices

1. **Choose an appropriate scale** so all views are legible without crowding.
2. **Place the isometric view** in the upper-right corner; it’s not dimensioned, but it helps visualize the part.
3. **Add center marks/centerlines** for circular features.
4. **Maintain consistent units** (likely mm, per provided motor dimensions).
5. Include a **title block** with:
    - Your name
    - Date
    - Part name (“Motor Mount”)
    - Scale
    - Material (ABS, PLA, or PETG)
    - Any drawing number or course-specific details your instructor wants.
6. Save/export the drawing as a **PDF** for submission, while also **embedding** it into your portfolio.

#### Appendix A

<figure markdown>
![Dimensioned front and side views of the gear motor, with four M3 holes on a 22 mm circle, a 28 mm body diameter and a 6 mm shaft](images/a4-appendixA-gear-motor-dimensions.png){ width="640" }
<figcaption>Figure #2. Dimensions of the Gear Motor in mm.</figcaption>
</figure>

#### Appendix B

<figure markdown>
![Side sketch of the mount: Feature 1 is horizontal and Feature 2 is vertical against wall A](images/a4-appendixB-2d-motor-mount.png){ width="340" }
<figcaption>A 2D representation of a Motor Mount.</figcaption>
</figure>

<figure markdown>
![Isometric CAD view of an L-shaped mount, with Feature 1 the plate holding the motor and Feature 2 the plate with four bolt holes](images/a4-appendixB-isometric.png){ width="420" }
<figcaption>An isometric view of the motor mount.</figcaption>
</figure>

<figure markdown>
![Feature 1 drawn as a beam fixed on the right with a moment PL at its left end](images/a4-appendixB-feature1.png){ width="420" }
<figcaption>Feature 1.</figcaption>
</figure>

<figure markdown>
![Feature 2 drawn as a vertical beam on wall A with a moment PL at the bottom; the section below the lower bolt is circled and labeled free to bend](images/a4-appendixB-feature2.png){ width="380" }
<figcaption>Feature 2.</figcaption>
</figure>

</div>
