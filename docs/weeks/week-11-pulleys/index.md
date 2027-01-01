# Week 11: Pulleys

<div class="section-box" markdown>

## Agenda

**Housekeeping:**

- [Fastener's Seminar](https://instructure.charlotte.edu/courses/272052/files/35300025?wrap=1) ([Download](https://instructure.charlotte.edu/courses/272052/files/35300025/download?download_frd=1))
- AI Use in the assignments:
    - "Use it to enhance you not to replace you"
    - Examples of what not to do and examples of what to do in this class.
        - If you use AI be sure to include prompt in your portfolio. [Gracie's use of AI](https://gracieanne14.github.io/design-projects-portfolio/assignments/A02/#a_1)
        - Don't use it with no thought. This already has caught up with some folks.
    - Ask if you don't know.
- Exams in my office

---

This week you will be learning how to start to design a pulley system. The first part we will be covering how to design a system to affix a sheave/pulley to a shaft. From there we will cover three governing equations which will guide the design of the pulley system.

- Questions from previous works
- Assignment
- Lecture
- Exam Prep Assessment

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 11 slides: Pulleys" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

**Links and videos from the slides**

- [Slides 3 and 27: AS568 O ring size chart](https://www.allorings.com/O-Ring-AS568-Standard-Size-Chart){ target="_blank" }
- [Slide 11: Bantam Tools](https://www.bantamtools.com/){ target="_blank" }
- [Slide 17: modulus of elasticity values](https://www.engineeringtoolbox.com/young-modulus-d_417.html){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A9: Pulley System

#### Instructions

This week you get to design a pulley system under a certain situation using a combination of different concepts and topics, which include but are not limited to friction, static analysis, and dynamic analysis. As usual there are many solutions to the challenge, so do your best to work the process. You will continue to turn in the assignment through your portfolio, including CAD files, pictures of sketches, drawings, writings etc. **Submit a pdf through canvas.** Make sure your assignment is legible and laid out in a structured manner. You may scan your written work and embed it in your assignment page in your portfolio.

#### Documentation

- Document the process which includes many pictures with an overview of images.
- Detail any mistakes throughout the process.
- Actual time it took from start to finish.
- Click [HERE](https://uncc.instructure.com/eportfolios/2995/Home/Design_a_Simple_Machine) for an example of very detailed documentation.

#### Readings

- “Solid Mechanics - Dynamics: Tutorial - Pulley Drive Systems,” D. J. Dunn

#### References

*Machinery’s Handbook*

- Simple Stresses, pg. 217, Table 2: Simple Stresses
- PV Diagrams, Journal Bearings, Porous Metals, pg. 2440

#### Description

Design a pulley system to transfer power between two parallel axes separated by a center distance of **4–6 inches**. The system must meet the following requirements:

- **Pulley Diameter:** Both pulleys shall have a diameter of **3 inches**.
- **Rotational Speed:** Select an operating speed between **1000–2000 rpm**.
- **Belt Tension (Static):** Select a belt tension between **4–6 lbf** under stationary conditions.
- **Material:** Pulleys may be made from **aluminum, ABS, or steel**, and may include a groove and shaft diameter of your choosing (within reasonable manufacturing limits).
- **Safety Factor:** The design must satisfy a **minimum safety factor of 3**.

Assume the belt is made from **polyurethane rubber**, with a yield strength of **3.25 MPa (471 psi)** at **20% strain**, based on: Wanga, Chena, Wua, Zhangb, Suna, *“Strain-induced Structural and Dynamic Changes in Segmented Polyurethane Elastomers.”*

<figure markdown>
![Two equal pulleys side by side connected by a belt](images/a9-figure1-pulley-system.png){ width="440" }
<figcaption>Figure #1. Shows the force and geometric constraints of the design problem.</figcaption>
</figure>

#### Outline

1. (25%) Use the following strategy to select a suitable belt from Resource #1. Calculate the forces on both the tight and loose side with no slippage. Calculate the diameter of the belt using the normal stress equation and yield strength. Calculate the belt’s outer circumference, then select a suitable belt.
    1. (2.5%) List all the knowns and unknowns.
    2. (5%) Detail an FBD of the belt/pulley system.
    3. (12.5%) Model the equations and solve them symbolically.
    4. (5%) Numerically solve for the cross-sectional area.
2. (25%) Determine the minimum diameter of the shaft by calculating the minimum area when torque is applied to a shaft of 1060 hardened steel.
    1. (2.5%) List all the knowns and unknowns.
    2. (5%) Detail an FBD of the shafts.
    3. (12.5%) Model the equations and solve them symbolically for minimum diameter.
    4. (5%) Numerically solve for the minimum diameter.
3. (30%) Using the following strategy, design the journal bearing out of sintered metal or non-metallic material using Table 4 on pg. 2440 in the Machinery’s Handbook. Determine the pressure, determine the linear velocity, determine the PV rating, and select a suitable material.
    1. (2.5%) List all the knowns and unknowns.
    2. (5%) Detail an FBD of the shafts.
    3. (12.5%) Model the equations and solve algebraically for the needed parameters.
    4. (2.5%) Numerically solve for the parameters.
    5. (2.5%) Select a suitable material.
4. (15%) Use engineering analysis to design a frame which supports the pulley system.
5. (5%) Detail engineering lessons learned and be specific. Eliminate words like good and bad from this section. Be more articulate.
    1. For example, I learned how friction between the rope and a non-rotating pulley can be exploited for mechanical advantage while designing a pulley system where one can suspend a load with little to no load on the other end of the rope.

#### Resources

1. [McMaster-Carr round belts](https://www.mcmaster.com/products/round-belts/round-belts-8/)

#### Appendix A

<figure markdown>
![Flat bar with rounded ends and a hole near each end](images/a9-figure2-frame-concept.png){ width="480" }
<figcaption>Figure #2. A-frame concept.</figcaption>
</figure>

</div>
