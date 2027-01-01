# Week 9: Finite Element Analysis

<div class="section-box" markdown>

## Agenda

**Midterm:**

- TAs are grading your midterm and will be completed by this week.

This week students will learn more about the theory and application of Finite Element Analysis (FEA).

- Students will be briefed on the comparison between exact solutions and FEA.
- Students will use Finite Element analysis to drive decision making process throughout a design.

**Class**

- Questions
- Lecture
- Assignment

> *"You can do engineering now, but it takes a lifetime to master."*

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 9 slides: Finite Element Analysis" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

**Links and videos from the slides**

- [Slide 5: CFD example](https://www.flowgy.com/blog/why-is-cfd-technology-important-in-ent-practice){ target="_blank" }
- [Slide 5: crash simulation example](https://www.mdpi.com/2411-9660/2/4/43){ target="_blank" }
- [Slide 8 video: Understanding the Finite Element Method](https://www.youtube.com/watch?v=GHjopp47vvQ){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A7: Bracket FEA

#### Instructions

In this assignment you will have the opportunity to use finite element analysis to develop a deeper understanding of how FEM can be used in the design process. You are modifying your previous bracket design from Assignments #5 and #6 using FEA. Turn in the assignment through your portfolio, including CAD files, pictures of sketches, drawings, writings etc., in the Design Assignments tab. **Submit a pdf through canvas.** Make sure your assignment is legible and laid out in a structured manner.

#### Readings

The Efficient Engineer

- [“Understanding the Finite Element Method”](https://www.youtube.com/watch?v=GHjopp47vvQ)

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. Document each step in the process, no step is too small.

- Document the process which includes many pictures with overviews of images
- Detailed lessons learned throughout the process
- Detail any mistakes throughout the process
- Actual time it took from start to finish

**Failure to put a *link* for downloading your CAD file will result in a 15% deduction to your final grade.**

**Failure to input *headers* in your assignment will result in a 100% deduction to your final grade.**

#### Objectives

- Use Finite Element Analysis (FEA) to improve the bracket design from previous assignments.
- Ensure high stiffness, strength, and lightweight optimization through iterative design.
- Conduct multiple FEA simulations, refining geometry based on results.
- Perform static stress analysis, including constraints, loading, and meshing selection.
- Interpret data by identifying max stress, displacement, and safety factors.
- Optimize the design by modifying geometry to enhance performance.
- Document the entire process with images, calculations, and insights.
- Reflect on key engineering lessons learned and time spent.

**Tabulate each outer loop iteration after convergence using the table below.**

| | Design I | Design II | Design III |
|---|---|---|---|
| **Max stress and location** | | | |
| **Max deflection and location** | | | |
| **Mass** | | | |
| **Safety factor** | | | |
| **Number of elements** | | | |

#### Description

Your task is simply to create a high stiffness, high strength, and lightweight component. Use Finite Element Analysis to drive your decision making process throughout your design. At each step of the analysis, and before you make geometric changes, make sure the component’s results (stress/displacement/safety factor) converge within a 7% difference. Achieve this by modifying the number of elements. If the results have not converged after **three** attempts, use the stiffness and stress from the finest mesh size and proceed through the process.

<figure markdown>
![CAD view of the bracket: a block with a T-shaped slot, an arm below it and a horizontal cylinder](images/a7-figure1-concept-design.png){ width="440" }
<figcaption>Figure #1. Concept design of the bracket.</figcaption>
</figure>

#### Outline

**Assume the bracket already has a material assigned to it. (Do not change the material.)** The workflow for the component design has an outer loop and an inner loop. The **inner loop’s function** is to validate the results. The **outer loop’s function** is geometry design optimization.

##### Outer Loop: Based on Design Optimization

(30% total: each time through the outer loop is 10%)

##### Inner Loop: Based on Validation

(60% total: each time through the inner loop is 20%)

1. **Preprocessing:** Perform a static stress analysis
    1. Select proper constraints
    2. Select appropriate loading
    3. Select a mesh
2. **Computation:** Solve
3. **Data Interpretation:** Review the results by tabulating the
    1. safety factor
    2. maximum stress and its location
    3. maximum displacement and its location
4. **Error Estimation:** Validate the model by repeating until either the results converge within 7% **or** it is the third attempt to converge. *(End Inner Loop)*
5. **Design Optimization:** Review results to make geometric changes, adding and removing material where needed in an attempt to modify the component to be stronger, stiffer, and more lightweight than the prior solutions.
    1. Repeat #1 through #5 a minimum of **three** times. *(End Outer Loop)*

##### Reflections

1. (10%) Detail engineering lessons learned from the assignment and be specific. Eliminate words like good and bad from this section. Be more articulate. Document time spent.
    1. For example, I learned how different size and shape meshes affect the results and the time to solve. The greater the number of meshes increases the computational time to solve.

#### 2157 Students Only

**(30%) Topic:** Finite Element Method

Complete the same process above for the link.

#### Resources

SolidWorks

1. [SOLIDWORKS FEA Static Simulation in 10 Mins! - TforDesign](https://www.youtube.com/watch?v=HQUXZJd6Fww)

Creo (you may use the VPN or come to campus and use the Mosaic computers in order to adjust meshing)

1. [Creo Simulate for Beginners | Introduction to PTC Creo Simulate - 4K Side - Creo Tutorials](https://www.youtube.com/watch?v=LLrzGuTwL4k)
2. [Creo Simulate For Beginners | Static Structural Part 1 - Nothing But Engineering](https://www.youtube.com/watch?v=4qd_otNb4FM&list=PL1hAVEYdSAEC1oQJXhtbtsIWPVPIK3UtB&index=1)

#### Appendix A: Workflow

<figure markdown>
![FEA workflow: preprocessing (geometry, material, finite element mesh, boundary conditions), computation, then post processing (data interpretation, error estimation, design optimization) with arrows looping back to earlier steps](images/a7-appendixA-fea-workflow.png){ width="560" }
<figcaption>FEA workflow.</figcaption>
</figure>

#### Appendix B: Flow Chart

<figure markdown>
![Flow chart: start with your part from A6, FEA preprocessing, run FEA with coarse, medium and fine meshes collecting data each time, check convergence, make an informed design change, repeat until two design changes are made and a more senior engineer would approve, then finish](images/a7-appendixB-flow-chart.png){ width="440" }
<figcaption>FEA design flow chart.</figcaption>
</figure>

</div>
