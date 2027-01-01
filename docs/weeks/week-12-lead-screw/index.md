# Week 12: Lead Screw

<div class="section-box" markdown>

## Agenda

**Up Coming Events:**

- [ASME x PIT Welding Codes & Overview Seminar_Promotional Flyer.pdf](https://instructure.charlotte.edu/courses/272052/files/34939724?wrap=1)

**Today's Schedule**

- Questions
- Assignment
- Lecture
- Exam Prep Assessment

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 12 slides: Lead Screw" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

**Links and videos from the slides**

- [Slide 9: lead screw and copper nut](https://www.amazon.com/ReliaBot-200mm-Copper-Thread-Printer/dp/B07B63CVSJ/){ target="_blank" }
- [Slide 11: Roton Acme screws and nuts](https://www.roton.com/family/acme-right-screws-and-nuts-7059285/){ target="_blank" }
- [Slide 12: difference between screw pitch and lead](https://www.thomsonlinear.com/en/support/tips/difference-between-screw-pitch-and-lead){ target="_blank" }
- [Slide 24: parametric lead screw design](http://web.mit.edu/imoyer/www/portfolio/parametric/index.html){ target="_blank" }
- [Slide 24: power threads notes](http://faculty.mercer.edu/jenkins_he/documents/MAE322PowerThreads.pdf){ target="_blank" }
- [Slide 24: screw stresses notes](http://portal.ku.edu.tr/~cbasdogan/Courses/MDesign/course_notes/ScrewStresses.pdf){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A10: Tensile Tester Part 1 - Lead Screw

#### Instructions

This week you and a couple of colleagues will have the opportunity to conceptually design a tensile tester with a lead screw system. This team assignment is part one of a two-part assignment. Part one is due next week. Choose your team before you leave class. Students will turn in the assignment through their own portfolio's Design Assignments tab, including CAD files, pictures of sketches, drawings, writings etc., which will be identical to your partner(s). Along with updating your portfolio, **submit a pdf through Canvas**. Make sure your assignment is legible and laid out in a structured manner. Have one team member fill out the form [HERE](https://forms.gle/u1ykNAi8xbg9dNaE6). **If you are in 2157, your entire team has to be in a 2157 section.**

#### Readings

- *Engineering Mechanics*: Chapter 6/5 “Screws”
- *Machinery’s Handbook*:
    - Simple Mechanisms - Screw, 31st Ed - pg. 178
    - Ball and Acme Lead Screws, 31st Ed - pg. 2604-2643 (30e)

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. Document each step in the process; no step is too small.

- Document the process, which includes many pictures with an overview of images, FBDs, etc.
- Each person has a section of what they accomplished.
- Detail any mistakes throughout the process.
- Actual time it took from start to finish.
- Have a Lessons Learned section.

***Failure to put a link for downloading your CAD files will result in a 50% deduction to your final grade.***

***Failure to input headers in your assignment will result in a 15% deduction to your final grade.***

***Note: use these headers to identify individual contributions from team members (e.g., Torque and Speed: Jane Doe).***

***Each team member should have an identical copy of an ePortfolio page posted to their personal ePortfolio.***

#### Description

A **tensile tester** is a mechanical testing device used to measure how materials respond to uniaxial tension. It applies a controlled pulling force to a specimen while recording the resulting elongation, allowing engineers to determine properties such as **yield strength, ultimate tensile strength, and elongation at break**. This data is essential for understanding a material’s mechanical behavior and suitability for design applications.

<figure markdown>
![Tensile tester with two motors on top, two leadscrews, a crosshead, a frame and a load cell](images/a10-figure1-tensile-tester-concept.png){ width="420" }
<figcaption>Figure #1. Concept of the Tensile Tester</figcaption>
</figure>

Design and build a mechanically driven tensile tester capable of applying up to a **2 kN axial tensile load** with a controllable crosshead speed from **1 to 50 mm/min**. Each team is responsible for the mechanical components outlined below. The system will provide consistent, well-aligned loading for polymers and light metals, suitable for instructional use and basic materials evaluation.

##### Part 1 Scope of Work

- Develop a **lead-screw–driven crosshead**.
- Ensure **accurate, repeatable load application** to 2 kN with minimal crosshead deflection and misalignment.
- Provide **robust specimen gripping**, simple calibration provisions (mechanical), and safe, ergonomic operation.

##### Key Constraints

- **No electronics, no software**: purely mechanical.
- **Load capacity**: 2 kN (with appropriate safety factor in structure and drivetrain).
- **Speed range**: 1–50 mm/min (achieved via screw lead selection).
- **Form factor**: bench-top footprint favored; manageable overall height; 18 inch leadscrew minimum.
- **Safety Factor**: 4

#### Outline

##### Leadscrew Diameter (35pts)

In order to select a leadscrew, the team must determine the minimum diameter, a range of rotational speed, and the maximum torque.

1. (10pts) Determine the minimum diameter (d) of the lead screw using axial stress. Note there are two leadscrews, and use the safety factor above.
    1. (.5) List all the knowns and unknowns.
    2. (2) Sketch a detailed FBD.
    3. (5.5) Symbolically solve the unknown.
    4. (2) Numerically solve for the unknown.
2. (10pts) Determine the range of rotational speed given the linear speed.
    1. (.5) List all the knowns and unknowns.
    2. (2) Sketch a detailed FBD.
    3. (5.5) Symbolically solve the unknown.
    4. (2) Numerically solve for the unknown.
3. (10pts) Select a lead screw by determining the max torque to provide the 2 kN tension to the test sample.
    1. (.5) List all the knowns and unknowns.
    2. (2) Sketch a detailed FBD.
    3. (5.5) Symbolically solve the unknown.
    4. (2) Numerically solve for the unknown.
4. (5pts) Select the leadscrew from the Resources section on Leadscrews. (Both leadscrews are identical.)

##### Select a Nut and Flange (10pts)

Analyze the internal threads of the nut to select a proper bronze nut/flange.

1. (10pts) Verify the internal threads support the load using the thread bending stress analysis in the lecture notes and a safety factor.
    1. (.5) List all the knowns and unknowns.
    2. (2) Sketch a detailed FBD.
    3. (5.5) Symbolically solve the unknown.
    4. (2) Numerically solve for the unknown.

##### Design the Crosshead (25pts)

Analyze the minimum strength required for the load and the maximum deflection of .1 mm. There is much freedom to design the crosshead to determine the size and material. Use research to determine an appropriate length of the crosshead. Use the nut flange to determine the minimum base of the crosshead.

1. (10pts) Use simple beam stress/strength analysis to determine the size and material of the crosshead.
    1. (.5) List all the knowns and unknowns.
    2. (2) Sketch a detailed FBD.
    3. (5.5) Symbolically solve the unknown.
    4. (2) Numerically solve for the unknown.
2. (10pts) Use simple beam deflection analysis to determine the size and material of the crosshead.
    1. (.5) List all the knowns and unknowns.
    2. (2) Sketch a detailed FBD.
    3. (5.5) Symbolically solve the unknown.
    4. (2) Numerically solve for the unknown.
3. (10pts) Generate a multiview paper sketch of the tensile tester crosshead. The sketch should be neatly presented with appropriate views (front, top, side) and sufficient annotations to communicate geometry, proportions, and nut/flange mounting intent. Your sketch should include:
    1. Overall rough dimensions of the crosshead.
    2. Detailed dimensions for the flanges or mounting features used to attach the crosshead to the frame or nut assembly.
    3. Material selection for the crosshead, labeled clearly on the drawing.

##### Tabulating Costs

1. (10pts) Tabulate the cost of materials from McMaster-Carr, Grainger, or other. No need to cost the designed parts. In order to get credit for this portion of the assignment, you **must not** use an image for the table, and it needs to have functional links.

| Item Number | Quantity | Name | Cost/Item | Cost | Purchase Link |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 3 | x | $0.00 | $0.00 | www.xx.com |
| | | | **Total Cost** | $0.00 | |

##### Parametric Modeling

1. (20pts) Assemble the components in CAD. Parametrically model appropriate features on each component. Download appropriate CAD files. Do not create from scratch items you can download. The CAD model should include:
    1. Crosshead (designed)
    2. Leadscrew (downloaded)
    3. Nut/Flange (downloaded)
    4. Frame (parts downloaded)

##### Always Lessons Learned

1. (5pts) Detail engineering lessons learned and be specific. Eliminate words like good and bad from this section. Be more articulate. Document time spent.
    1. For example, I learned how to apply the torque formula from the leadscrew to the linear force to lift and lower a load.

#### 2157 Students Only

1. (20pts) Use Finite Element Analysis (FEA) on the crosshead (cross slide) to evaluate stiffness and strength under a 2 kN axial test load. Apply results to optimize geometry (light-weighting, fillets, thicknesses, cutouts) where appropriate while meeting constraints.
    1. **Model Setup:**
        1. Define boundary conditions: constrain interfaces to nut/flange attachment surfaces consistent with your design intent. Apply loading that represents the 2 kN axial tension path through the grips into the crosshead.
    2. **Meshing & Verification:**
        1. Use a solid mesh with local refinement at stress raisers. Perform a mesh convergence check (at least two refinements) and report key metrics (max von Mises stress and max vertical deflection).
    3. **Results to Report:**
        1. Maximum von Mises stress and location.
        2. Maximum vertical deflection at the grip line.
        3. Factor of Safety (based on chosen material yield).
        4. Brief discussion of load path and any observed twisting/warping tendencies.
    4. **Optimization Pass:**
        1. Propose targeted changes (e.g., pocketing, ribbing, thicker flange pads, larger fillets).
        2. Re-run FEA and show before/after:
        3. Mass change (or volume proxy).
        4. Stress/deflection changes.
        5. Any shift in critical locations.
        6. Ensure the final design meets constraints.
2. (20pts) Create a detailed drawing of the crosshead with a proper title block.
    1. Produce a multiview CAD drawing of the crosshead with complete dimensioning and proper tolerancing.
    2. Apply **ASME Y14.5 standards** for dimensioning and tolerancing.
    3. Include the following:
        1. Third-angle projection layout.
        2. Tolerance block consistent with course standards:
            1. X.X ± .02
            2. X.XX ± .01
            3. X.XXX ± .005
        3. A note identifying the interface features between the crosshead and nuts.

#### Resources

##### Open Source Tensile Testers

1. [Design, Manufacture, and Testing of an Open Source Tensile Testing Machine for Hands on Learning](https://repositum.tuwien.at/bitstream/20.500.12708/200949/1/Demmel%20Stella%20-%202024%20-%20Design%20manufacturing%20and%20testing%20of%20an%20open-source...pdf)
2. [Low Cost Universal Testing Machine](https://hackaday.io/project/192166-low-cost-universal-tensile-testing-machine)
3. [Free Loader](https://www.creativemachineslab.com/freeloader.html)

##### Frame & Other Components

1. [Metric Profiles for T-Slot Framing](https://www.grainger.com/category/material-handling/structural-framing-systems/t-slot-framing-systems/profiles-for-t-slot-framing/metric-profiles-for-t-slot-framing?attrs=Relative+Profile+Weight%7CHeavy~~Series%7C40+Series&filters=attrs)
2. [Load Cell](https://assets.dwyeromega.com/spec/DS-LC103B.pdf)
3. [Leadscrew and Nut/Flange](https://www.mcmaster.com/products/acme-lead-screws/precision-lead-screws-and-nuts-1~/precision-acme-lead-screws-and-nuts-6/nut-type~externally-threaded/nut-type~flange/material~bronze-1/)
4. [Lead Screw](https://www.roton.com/products/acme-lead-screws-nuts/engineering-data/)

##### Engineering Theory

1. [Column Buckling](https://mechanicalc.com/reference/column-buckling)

#### Appendix

<figure markdown>
![Grainger listing for heavy 40 Series double T-slot framing profiles](images/a10-figure2-frame-components.png){ width="700" }
<figcaption>Figure #2. Frame Components</figcaption>
</figure>

<figure markdown>
![S-type load cell with cable](images/a10-figure3-load-cell.png){ width="380" }
<figcaption>Figure #3. Load Cell</figcaption>
</figure>

</div>
