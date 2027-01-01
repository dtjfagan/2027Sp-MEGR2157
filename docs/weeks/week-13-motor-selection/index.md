# Week 13: Motor Selection

<div class="section-box" markdown>

## Agenda

**Housekeeping**

- Guest Speakers the last day of class
- 2156 Superlative Awards
    - TBD
- Final Exam:
    - 2.5 - 3 hours
    - 25 questions
    - Cumulative

This week we will discuss how mechanical engineers begin to specify motors for their design. We cover how the speed-torque curve is developed for a DC motor. Additionally how a mechanism attached to the motor changes the output of the speed-torque curve.

- Questions
- Assignment
- Lecture

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 13 slides: Motor Selection" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

**Links and videos from the slides**

- [Slide 2: Nema 17 stepper motors](https://www.moonsindustries.com/series/nema-17-standard-hybrid-stepper-motors-b020105){ target="_blank" }
- [Slides 3, 15 and 17: EC-i 52 speed torque calculations](https://docs.google.com/spreadsheets/d/176FhwS55u49W6yKXPzfS6RWH5Q0xldArhrtUtS2tAQE/edit?usp=sharing){ target="_blank" }
- [Slides 3, 5, 6, 15 and 16: maxon motor page](https://www.maxonmotor.com/maxon/view/product/motor/dcmotor/re/re25/118749){ target="_blank" }
- [Slide 17: maxon DC and EC motor key information](https://www.maxongroup.com/medias/sys_master/8804419338270.pdf?attachment=true){ target="_blank" }
- [Slide 17 video: brushed DC motor speed torque curve](https://www.youtube.com/watch?v=pxtRlKs0pAg){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A11: Tensile Tester Part 2 - Motor Selection

#### Instructions

This week you and your team will continue to design a portion of a tensile tester using two leadscrews: selecting a motor, designing a frame, and designing a floating bearing. This team assignment is part two of a two-part assignment. Part two is due next week. Students will turn in the assignment through their own portfolio's Design Assignments tab, including CAD files, pictures of sketches, drawings, writings etc., which will be identical to your partner(s). Along with updating your portfolio, **submit a pdf through Canvas**. Make sure your assignment is legible and laid out in a structured manner.

#### Readings

- [How to calculate DC motor torque based on supply voltage and speed: A Motion Control Classroom video](https://www.youtube.com/watch?v=hgW1fH08cVc)

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. Document each step in the process; no step is too small.

- Document the process, which includes many pictures with an overview of images, FBDs, etc.
- Each person has a section of what they accomplished.
- Detail any mistakes throughout the process.
- Actual time it took from start to finish.
- Have a Lessons Learned section.

***Failure to put a link for downloading your CAD files will result in a 15% deduction to your final grade.***

***Failure to input headers in your assignment will result in a 15% deduction to your final grade.***

***Note: use these headers to identify individual contributions from team members (e.g., Torque and Speed: Jane Doe).***

***Each team member should have an identical copy of an ePortfolio page posted to their personal ePortfolio.***

#### Description

A **tensile tester** is a mechanical testing device used to measure how materials respond to uniaxial tension. It applies a controlled pulling force to a specimen while recording the resulting elongation, allowing engineers to determine properties such as **yield strength, ultimate tensile strength, and elongation at break**. This data is essential for understanding a material’s mechanical behavior and suitability for design applications.

<figure markdown>
![Tensile tester with two motors on top, two leadscrews, a crosshead, a frame and a load cell](images/a11-figure1-tensile-tester-concept.png){ width="420" }
<figcaption>Figure #1. Concept of the Tensile Tester</figcaption>
</figure>

Develop the motorized drive and structural integration for the **2 kN tensile tester**, focusing on **motor selection**, **mounting**, **frame stability**, and **clamp design**. This phase will ensure that the crosshead moves smoothly under controlled torque and speed while maintaining precise load alignment and secure specimen gripping.

##### Part 2 Scope of Work

- Select a motor.
- Design motor mounts.
- Select or design a coupler.
- Design a frame to support crosshead stability and the tensile load.
- Select or design a clamp (analysis and design).
- Provide a complete CAD model of the engineered parts of the tensile tester.
- Deliver a Bill of Materials and engineering cost.

##### Key Constraints

- **No electronics, no software**: purely mechanical.
- **Load capacity**: 2 kN (with appropriate safety factor in structure and drivetrain).
- **Speed range**: 1–50 mm/min (achieved via screw lead selection).
- **Form factor**: bench-top footprint favored; manageable overall height; 18 inch leadscrew minimum.
- **Safety Factor**: 4

#### Outline

##### Motor Selection and Attachments

1. (10pts) Use the torque and speed requirements derived from the lead screw design to select an appropriate **motor** (DC, stepper, or gearmotor). Document all relevant motor parameters: rated torque, speed, efficiency, voltage/current, and mounting interface. Verify that:
    1. The motor provides sufficient **output torque** to achieve the maximum 2 kN load across the entire speed range (1–50 mm/min).
    2. Provide a speed-torque curve showing the selected motor.
2. (10pts) Design a **motor mount bracket or housing** to securely attach the motor to the tester frame. Use the mounting holes in the motor as a pattern for features in the bracket. Select a four-hole pattern to secure the mount to the top of the frame. The mount must (a) maintain **precise alignment** with the lead screw to prevent binding or eccentric loading, (b) accommodate service access for assembly and maintenance, and (c) withstand both operational torque and reaction forces without excessive deflection.
    1. List all the knowns and unknowns.
    2. Detail an FBD for the bearing stress.
    3. Model the equations to solve for thickness.
    4. Numerically solve for the minimum thickness.
3. (10pts) Select/design a coupler to connect the motor shaft to the leadscrew. Use shear stress torsion analysis to determine the inner and outer diameter of the coupler.
    1. List all the knowns and unknowns.
    2. Detail an FBD for the torsional stress.
    3. Model the equations to solve for thickness.
    4. Numerically solve for the thickness.

##### Analyze and Design a Frame

1. (10pts) Analyze the twist caused by the motors to design a bracket to affix the vertical standoffs of the frame to the top of the frame. Select proper connectors for T-slot framing using the resources.
    1. List all the knowns and unknowns.
    2. Detail an FBD for the top of the frame.
    3. Symbolically represent the forces required to stabilize the top of the frame at the ends.
    4. Using the appropriate stress analysis, select the proper mounting from the top to the vertical frame.
2. (20pts) Verify the top of the frame, constructed from heavy 40 Series, will provide the strength necessary to hold the lead screw load and torque. Conduct an FEA using the proper constraints and loads.
    1. **Model Setup:** Define boundary conditions: constrain interfaces to frame brackets and motor brackets. Apply loading that represents the two 1 kN axial tension paths through the leadscrews and the two moments applied from the motors.
    2. **Meshing & Verification:** Use a solid mesh with local refinement at stress raisers. Perform a mesh convergence check and report key metrics.
    3. **Results to Report:**
        1. Maximum von Mises stress and location.
        2. Maximum vertical deflection at the grip line.
        3. Factor of Safety (based on chosen material yield).
        4. Brief discussion of load path and any observed twisting/warping tendencies.
    4. **Optimization Pass:**
        1. Propose targeted changes (e.g., pocketing, ribbing, thicker flange pads, larger fillets).
        2. Any shift in critical locations.
3. (20pts) Verify the vertical components of the frame, constructed from heavy 40 Series, will provide the strength necessary to hold the lead screw load and torque. Conduct an FEA using the proper constraints and loads. Note: there should be two forces, one axial compression and one transverse load.
    1. **Model Setup:** Define boundary conditions: constrain interfaces to frame brackets and motor brackets. Apply loading that represents the two loads.
    2. **Meshing & Verification:** Use a solid mesh with local refinement at stress raisers. Perform a mesh convergence check (at least two refinements) and report key metrics (max von Mises stress and max vertical deflection).
    3. **Results to Report:**
        1. Maximum von Mises stress and location.
        2. Maximum vertical deflection at the grip line.
        3. Factor of Safety (based on chosen material yield).
        4. Brief discussion of load path and any observed twisting/warping tendencies.
    4. **Optimization Pass:**
        1. Propose targeted changes (e.g., pocketing, ribbing, thicker flange pads, larger fillets).
        2. Any shift in critical locations.

##### Design Floating Bearing Mount

1. (10pts) Design a bearing mount which allows the end of the leadscrew to rotate using an RC3 fit class and affixes to the bottom of the frame. Clearance holes for bolts must be researched in the *Machinery’s Handbook*.
    1. Justify each size and location dimension of the mount.
    2. Note the functional tolerances for the appropriate dimensions.

##### Bill of Materials and Labor Costs

1. (10pts) Tabulate all the costs associated with both assignment parts. Use the following [template](https://docs.google.com/spreadsheets/d/16f5pxdqBjcTQvPsFllHpT16Jl3tXx7pKOUOkf08laoY/edit?usp=sharing) to show the associated costs. Use an entry-level mechanical engineering designer cost of $35/hour.

##### Lessons Learned

1. (5pts) Detail engineering lessons learned and be specific. Eliminate words like good and bad from this section. Be more articulate. Document time spent.
    1. For example, I learned how to apply the shear stress torque equation and compare the stresses to the material shear strength while using a safety factor to design the geometry of a motor shaft to lead screw coupler.

#### 2157 Students Only

1. (30pts) Create a drawing package which includes detailed drawings of the designed components, an assembly isometric drawing, and a Bill of Materials (BOM). Note: include the crosshead drawing from the previous assignment.
    1. Each drawing has its proper title block.
    2. Apply **ASME Y14.5 standards** for dimensioning and tolerancing.
    3. Include the following:
        1. Third-angle projection layout.
        2. Tolerance block consistent with course standards:
            1. X.X ± .02
            2. X.XX ± .01
            3. X.XXX ± .005

#### Resources

##### Open Source Tensile Testers

1. [Design, Manufacture, and Testing of an Open Source Tensile Testing Machine for Hands on Learning](https://repositum.tuwien.at/bitstream/20.500.12708/200949/1/Demmel%20Stella%20-%202024%20-%20Design%20manufacturing%20and%20testing%20of%20an%20open-source...pdf)
2. [Low Cost Universal Testing Machine](https://hackaday.io/project/192166-low-cost-universal-tensile-testing-machine)
3. [Free Loader](https://www.creativemachineslab.com/freeloader.html)

##### Frame & Other Components

1. [Metric Profiles for T-Slot Framing](https://www.grainger.com/category/material-handling/structural-framing-systems/t-slot-framing-systems/profiles-for-t-slot-framing/metric-profiles-for-t-slot-framing?attrs=Relative+Profile+Weight%7CHeavy~~Series%7C40+Series&filters=attrs)
2. [Connectors for T-Slot Framing](https://www.grainger.com/category/material-handling/structural-framing-systems/t-slot-framing-systems/connectors-for-t-slot-framing?categoryIndex=3)
3. [Load Cell](https://assets.dwyeromega.com/spec/DS-LC103B.pdf)
4. [Leadscrew and Nut/Flange](https://www.mcmaster.com/products/acme-lead-screws/precision-lead-screws-and-nuts-1~/precision-acme-lead-screws-and-nuts-6/nut-type~externally-threaded/nut-type~flange/material~bronze-1/)
5. [Lead Screw](https://www.roton.com/products/acme-lead-screws-nuts/engineering-data/)

##### Engineering Theory

1. [Column Buckling](https://mechanicalc.com/reference/column-buckling)

#### Appendix

<figure markdown>
![Flexible beam coupler with set screws](images/a11-figure2-coupler.png){ width="280" }
<figcaption>Figure #2. Coupler to affix the leadscrew to the motor shaft</figcaption>
</figure>

<figure markdown>
![Inside corner bracket and L-shaped plate connector for T-slot framing](images/a11-figure3-t-slot-connector.png){ width="420" }
<figcaption>Figure #3. Possible T-slot connector for frame components</figcaption>
</figure>

<figure markdown>
![Grainger listing for a heavy 40 Series double T-slot framing profile](images/a11-figure4-frame-components.png){ width="700" }
<figcaption>Figure #4. Frame components</figcaption>
</figure>

<figure markdown>
![Rectangular block with a center bore and four mounting holes](images/a11-figure5-floating-bearing-mount.png){ width="380" }
<figcaption>Figure #5. Concept of a floating bearing mount</figcaption>
</figure>

</div>
