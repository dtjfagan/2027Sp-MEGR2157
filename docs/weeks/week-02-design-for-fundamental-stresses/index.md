# Week 2: Design for Fundamental Stresses

<div class="section-box" markdown>

## Agenda

This week you learn how to design bars in tension or compression (cross-sectional area and length) given the yield strength under a static load. Additionally, you learn to design a pin under shear stress. The 2157 students learn about different failure modes of the different components of a truss.

### Updates

- Questions
- Assignment
- Lecture
    - Normal stress (tension/compression)
    - Shear stress
    - Yield strength

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 2 slides: Design for Fundamental Stresses" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A2: Truss Stress

#### Instructions

This week you have the opportunity to produce/design your own truss geometry using your creativity and deepening your understanding of strength vs stress. Remember, showcase your work in your portfolio/virtual notebook by inserting images of sketches, drawings, calculations, or other tools used during the design process. **You must link your finished product (CAD files) for your TA to download.** **Submit a pdf through canvas.** Make sure your portfolio/virtual notebook is structured and readable to your audience.

- *If applicable, scan your written work and **embed (not upload)** them in your assignment page in your portfolio.*

#### Objectives

- Design a lightweight planar truss using A500 steel or an alternative material.
- Create free body diagrams (FBDs) for joints and critical pins.
- Calculate the required cross-sectional area of truss elements with a safety factor.
- Determine pin sizes based on shear forces with a safety factor.
- Solve equations *symbolically* and *numerically* for both truss and pin design.
- Estimate the total weight of the truss and pins.
- Create a CAD model with accurate dimensions and connections.
- Compare CAD weight predictions with hand calculations.
- Document key engineering lessons learned from the process.

#### Documentation

The intent is to capture the entire process from start to finish. Your work may include but not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. A thorough example of documentation can be found on Hunter Boik’s e-Portfolio [HERE](https://uncc.instructure.com/eportfolios/3420/Assignment_2).

- Document each step in the process, no step is too small.
- Document the process which includes many clear pictures with overviews of clean images
- Detailed lessons learned throughout the process
- Detail any mistakes throughout the process
- Actual time it took from start to finish

**Failure to put a *link* for downloading your CAD file will result in a 15% deduction to your final grade.**

**Failure to input *headers* in your assignment will result in a 15% deduction to your final grade.**

#### Readings

*Machinery’s Handbook*

- Stress and Strain/Working Stress, pg. 212
- Simple Stresses, pg. 216 to 218

#### Description

Design a light weight planar truss using A500 structural steel (Some software will not have this material, use another type of steel). There are four steps outlined below. Steps 1 through 2 require FBDs as well as calculations to determine the design. The third step requires a CAD model and verification of the analytical calculations in the previous steps.

- Design constraints are shown in Figure #1. (See Appendix for deeper explanation.)
- The cross sectional area of each element is to be identical.
- The pins are to be identical to each other and each element is to have the same cross-sectional geometry.

<figure markdown>
![Truss design constraints: points A, B, C and D with dimensions a and b and loads P](images/a2-figure1-truss-constraints.png){ width="420" }
<figcaption>Figure #1. The force and geometric constraints of the truss design problem. Choose a P between 20 and 30 kN. a = 0.4 m, b = 0.3 m. Point <strong>A</strong> is a pin and point <strong>B</strong> is a roller.</figcaption>
</figure>

1. (10pt) Documentation quality: portfolio structure, clear headers, images embedded (not uploaded) at point of use, readability for an outside audience. At minimum write 3 sentences for each major section answering why, how, and what was done.
2. (45pt) Design the overall truss geometry. (make it simple)
    1. (20pt) Design the truss structure using the parameters in Figure #1.
        1. Sketch a truss structure by generating the lengths of each element based to support the loads at point C and D.
        2. Sketch and label a FBD of each joint on the truss.
        3. Symbolically solve for all internal forces.
        4. Numerically solve for all internal forces.
    2. (25pt) Use the largest internal force to calculate the required cross-sectional area of the elements using a safety factor of 3.5, and the yield strength.
        1. (2pt) List all the knowns and unknowns.
        2. (18pt) Symbolically solve for minimum cross-sectional area **(without numbers).**
        3. (3pt) Numerically solve for the cross-sectional area.
        4. (2pt) Determine the approximate weight of the truss.
3. (20pt) Determine the cross-sectional area of the connecting pins which are made of hardened tool steel with a yield shear strength of 170 ksi and a density of 0.278 lb/in<sup>3</sup>. Assume that elements that are in compression won’t fail in buckling.
    1. Calculate the required cross-sectional area of the pins to withstand the expected shear forces. Design a single **shear connection**. Use a safety factor of 4.
        1. (1pt) List all the knowns and quantities and unknowns.
        2. (2pt) Generate a FBD of the pin with the largest reaction load.
        3. (14pt) Symbolically solve for minimum cross-sectional area.
        4. (2pt) Numerically solve for the cross-sectional area.
        5. (1pt) Determine the approximate combined weight of the pins.
4. (20pt) Utilize CAD software to generate a 3D model of the truss. Model the pins as cylinders with the appropriate cross-sectional areas and lengths.
    1. Represent the truss minus the pins as one part in CAD.
    2. Maintain the cross-sectional area of each element at the intersection of the pin joint.
    3. Ensure that the truss design satisfies the safety factor, weight optimization goal, and geometric constraints while maintaining structural integrity and stability.
    4. Implement mass properties in the CAD model and determine the predicted weight, accordingly.
5. (5pt) Detail engineering lessons learned and be specific. Eliminate words like good and bad from this section. Be more articulate.
    1. For example, I learned how to design a truss using the yield strength of the material by comparing it with the external stress of the load.

#### 2157 Students Only

**(20pt) Topic:** Likelihood of Failure Modes in Truss Components

Research the likelihood of different failure modes in the components of a truss. **Cite all sources used.** If you use AI, include the **exact prompts and responses**, and make sure AI is used only as a tool to support, **not replace**, your own critical thinking.

##### (10pt) Part 1: Truss Members

Each truss member is under either tension or compression and may fail due to the applied loading. For each member:

1. **Identify** the expected failure mode (*yielding, fracture, or buckling*).
2. **State** whether the material is ductile or brittle.
3. **Support** your choice using stress comparisons and simple reasoning.
4. **Propose** a design modification that could reduce the likelihood of this failure.

##### (10pt) Part 2: Pin Connections

1. **Identify** the expected failure mode of the pin.
2. **Support** your answer with data from credible, known sources.
3. **Propose** a design modification to reduce the likelihood of this failure.

#### Appendix A

Workflow for 1.b.

- Static Analysis (Solve for Forces of all elements)
- Choose the element with the largest force
- Normal Stress Analysis
- Strength of Materials analysis to solve for the minimum cross sectional area
- Add the lengths of the elements and multiply the cross sectional area and the density.

Workflow for 2.a.

- Determine the largest force on the pin
- Shear Stress Analysis
- Strength of Material Analysis to solve for minimum cross sectional area of pin

#### Appendix B (Updated)

<figure markdown>
![2D truss modeled as a single SolidWorks part with pin bosses at each joint](images/a2-appendixB-solidworks-truss.png){ width="520" }
<figcaption>2D truss SolidWorks image. Notice there is no need to assemble the elements in 3D. You do need to model the length of the pins correctly.</figcaption>
</figure>

</div>
