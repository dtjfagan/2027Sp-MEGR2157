# Week 5: Fits

<div class="section-box" markdown>

## Agenda

As you continue to become a mechanical engineer you will need to be able to design components which fit together in different fashions. This week you will learn about the different fits and fasteners commonly used. Furthermore, you will learn how and when to design them.

- [Design News](https://www.designnews.com/3d-printing/toyota-europe-deploys-world-s-largest-3d-printed-die-casting-insert-in-automotive-manufacturing)
- [Fastener and Welding Seminar Survey](https://docs.google.com/forms/d/e/1FAIpQLScLLXdXgX1tZ-U97WKjz7vTDpizA6Wey3pYuT6buC-XkXI84g/viewform)
- PDF (What is the thing you turn into Canvas?)
- Questions
- Notes from the TAs about work [HERE](https://docs.google.com/document/d/1sjDu-8vghzbiK5iQ99el8D7R_jMCd-F4bPpnZjdrnYI/edit?usp=sharing)
- Lecture
- Assignment
- Exam Prep Assessment
- For fun: [Inventions that Sparked the Industrial Revolution](https://youtu.be/WQgjurObM_s?si=91wnyzrT68cHoCfE)

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 5 slides: Fits" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

**Links from the slides**

- [Slide 25: elastic solutions notes, Brown University](https://www.brown.edu/Departments/Engineering/Courses/En1750/Notes/Elastic_Solutions/Elastic_Solutions.htm){ target="_blank" }
- [Slide 25: press fit guide](https://www.hlc-metalparts.com/news/press-fit-a-comprehensive-guide-80325696.html){ target="_blank" }
- [Slide 25: wheel hub example](https://www.indiamart.com/proddetail/customized-wheel-hub-19996817233.html){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A5: Bracket

#### Instructions

Your opportunity this week is to design a component by analyzing the normal stress, bending stress, and stiffness equations using strength of materials to determine dimensions. You are going to need your skills in statics and solids to complete the task of designing the features.

Remember, showcase your work in your portfolio/virtual notebook by inserting images of sketches, drawings, calculations, or other tools used during the design process. **Submit a pdf through canvas.** Make sure your portfolio/virtual notebook is structured and readable to your audience.

- *If applicable, scan your written work and **embed (not upload)** it in your assignment page in your portfolio.*

#### Readings

*Machinery’s Handbook*, 32nd Edition

- ANSI/ASME Standard Limits and Fits, pg. 646 to 660

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc.

- Document the process which includes many pictures with an overview of images.
- Detail any mistakes throughout the process.
- Actual time it took from start to finish.
- Have a Lessons Learned section

**Failure to input *headers* in your assignment will result in a 15% deduction to your final grade.**

#### Objectives

- Conduct stress analysis to determine appropriate dimensions for structural features.
- Generate free body diagrams (FBDs) to visualize forces and constraints for each feature.
- Identify and document known and unknown variables, assumptions, and algebraic models for stress calculations.
- Perform stiffness analysis to establish minimum required dimensions based on deflection constraints.
- Compare stress and stiffness analyses to ensure structural integrity and compliance with given constraints.
- Create detailed multiview sketches illustrating dimensions derived from both stress and stiffness analyses.
- Reflect on and document key engineering lessons learned throughout the process.

#### Description

Detail design a bracket, using the concept design in Appendix B, to hold a horizontal force applied symmetrically by the strap outlined in Resource #1. The bracket’s dimensions are designed with different fit classes. Each dimension of the T beam is part of the fit:

- “a” is intended for use where accuracy is not essential
- “b” is about the closest fit that can be expected to run freely
- “c” is where accurate location and minimum play is desired

Design using a safety factor of 4 and an applied load between 500 lbf &lt; F &lt; 800 lbf. Choose one of three metals: aluminum (6061 T6), steel (ASTM A36), or titanium (Ti-6Al-4V). Furthermore, state assumptions and approximations about the design in order to use fundamental strength of materials analysis. For example, use the proper stress analysis and deflection analysis where appropriate. **Assume no failure due to direct shear stress.**

**Note**: If the bracket is designed symmetrically a lot of work would be cut.

<figure markdown>
![Rigid T beam with dimensions a = .498 in (+0.000, -0.001), b = 0.9992 in (+0.000, -0.0005) and c = 1.499 in (+0.000, -0.001), and a polyester strap with a force F on each leg](images/a5-figure1-t-beam-and-strap.png){ width="560" }
<figcaption>Figure #1. Specification visual of the rigid body the bracket affixes to and the polyester strap the bracket needs to hold.</figcaption>
</figure>

#### Outline

##### (40%) Calculating Dimensions from Stress Analysis

For each dimension or feature an **FBD** is to be generated and stress analysis is to be completed. See Appendix A as an example of sizing the frame support for the strap. In order to design the correct dimensions, use the reaction forces from one dimension(s) as the applied loads of the next dimension(s) until a feature that connects to the T beam. (There are **five** different analyses to conduct.) For each dimension/area of a feature complete a strength analysis. The point system below is for each analysis completed on a feature.

1. (.4%) Determine and write the known values
2. (.4%) Determine and write the unknowns
3. (.8%) State the assumptions
4. (1.6%) Draw a Free Body Diagram of the feature
5. (4%) Model the algebraic solution
6. (.8%) Calculate the numerical solution

##### (40%) Calculating Dimensions from Stiffness Analysis

Now determine the minimum dimensions analyzing stiffness. Use a similar approach to trace the forces to determine the dimensions using a deflection of .005 in for each feature. Assume shear deflections are negligible. (There are **five** different analyses to conduct.)

1. (.4%) Determine and write the known values
2. (.4%) Determine and write the unknowns
3. (.8%) State the assumptions
4. (1.6%) Draw a Free Body Diagram of the feature
5. (4%) Model the algebraic solution
6. (.8%) Calculate the numerical solution

##### (10%) Generate Multiview Sketches

Generate **two** separate detailed multiview **sketches on paper**: one for stress analysis and another for stiffness analysis.

##### (10%) Lessons Learned

1. **Governing failure mode:** For at least one feature, state whether stress or stiffness governed the final dimension, and by how much (e.g., "stress required 0.25", stiffness required 0.31"). If they were close, say so — a near-tie is itself a lesson.
2. **Error propagation:** Identify one instance where a value from an earlier feature carried into a later one. Did an early error (or a late catch) change a downstream result? If nothing propagated incorrectly, state what check caught it before it could.
3. **Assumption sensitivity:** Name one assumption you made (material choice, shear negligibility, load distribution, etc.) and describe what would change in your final dimensions if that assumption were wrong or different.

#### 2157 Students Only

**(20%) Topic:** Fits

Design a link (Appendix E) that connects **feature A** to another cylindrical feature, such that the connection can hold using the same amount of force. The link is to be made from one of the three specified metals.

- The hole in the link that connects to **feature A** must be designed as a **running/sliding fit**.
- The hole in the link that connects to the **1-inch diameter shaft** must be designed with light assembly pressure.

**Tasks:**

1. (15%) Design the dimensions of the link.
    1. Use stress/strength equations to determine the required cross-sectional area of the linkage, focusing on the smallest cross-sectional area at the holes.
    2. Apply the axial deflection equation to verify both the cross-sectional area and the length of the linkage, again considering the smallest cross-sectional area at the holes.
2. (2.5%) Select the proper fit for feature A.
    1. Discuss the design process used, and cite resources (include page numbers) in your documentation.
    2. Select the proper manufacturing technique. Show the process including tables used.
3. (2.5%) Select the proper fit for the 1-inch shaft.
    1. Discuss the process used, and cite resources (include page numbers) in your documentation.
    2. Select the proper manufacturing technique. Show the process including tables used.

#### Resources

1. [Uline Strap](https://www.uline.com/Product/Detail/S-12925/Poly-Cord-Strapping/Heavy-Duty-Polyester-Cord-Strapping-3-4-x-2500?pricode=WA9239&gadtype=pla&id=S-12925)

#### Appendix A: How to Determine a Size of the Strap Frame Feature using Maximum Bending Stress

**Knowns:** F = 500, SF = 3.5, PET, length

**Unknowns:** Determine the minimum radius of the cylinder, *r*

**Assumptions:**

1. Feature **K** will not fail in shear.
2. The average shear stress is sufficient to hold the strap.
3. Feature **K** closely resembles a distributed load applied across a beam supported at both ends. Therefore, the model is used for this analysis.
4. A cylindrical shape will suffice as the geometry to hold the strap.
5. The deflection of the cylinder will suffice under load according to the design requirements for this analysis.
6. Aluminum will work for other parameters not given in the problem statement.

**Free Body Diagram**

<figure markdown>
![Cylinder with a distributed load totaling 2F along its length and one upward reaction at its right end](images/a5-appendixA-feature-k-fbd.png){ width="260" }
<figcaption>Feature K.</figcaption>
</figure>

<figure markdown>
![Cantilever beam with total load W spread over length l; the stress at the support is Wl/2Z](images/a5-appendixA-beam-model.png){ width="260" }
<figcaption>Model from Machinery’s Handbook.</figcaption>
</figure>

**Algebraic Solution**

Solve for Section Moduli, Z.

*Z* = (*SF* · *W* · *l*) / (2 · *S*<sub>y</sub>)

Determine the radius of the feature.

*r* = ∛(4*Z* / π)

#### Appendix B: Concept Design

<figure markdown>
![CAD view of the bracket: a block with a T-shaped slot, an arm below it and a horizontal cylinder](images/a5-appendixB-concept-design.png){ width="440" }
<figcaption>Concept design of the bracket.</figcaption>
</figure>

#### Appendix C: Separate the Bracket into Different Features

<figure markdown>
![The bracket with features labeled: A the cylinder, B the arm, C the bottom of the block, D the side wall and E the upper lip](images/a5-appendixC-features.png){ width="440" }
<figcaption>The bracket separated into features A through E.</figcaption>
</figure>

#### Appendix D: Helpful Hints

- Start with A which will drive the nominal dimensions of B and so forth
- Treat Feature A as a cantilever beam
- Treat Feature B as an axially loaded bar
- Treat Feature C as a simply supported beam with a concentrated load at the center

#### Appendix E: Linkage

<figure markdown>
![Flat link with rounded ends and two through holes](images/a5-appendixE-linkage.png){ width="260" }
<figcaption>Linkage concept.</figcaption>
</figure>

</div>
