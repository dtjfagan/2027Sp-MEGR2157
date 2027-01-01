# Week 10: Gears

<div class="section-box" markdown>

## Agenda

**House Keeping:**

- [ASME x PIT Welding Codes & Overview Seminar_Promotional Flyer.pdf](https://instructure.charlotte.edu/courses/272052/files/34939724?wrap=1) ([Download](https://instructure.charlotte.edu/courses/272052/files/34939724/download?download_frd=1))
- Midterm Analytics

This week we will be discussing how to do a preliminary design of a gearbox and its components. We are covering the conceptual design of a shaft using torsion stress and material strength, calculating speeds and torques of involute spur gears, and learning to design journal bearings under loading.

- Learning Objectives:
    - Design shafts for strength.
    - Calculate the input and outputs speeds and torques of involute spur gear boxes.
    - Design a journal bearing using the forces from the gear train.
    - Become familiar with the gear nomenclature.
- Assignment
- Lecture
- Exam Prep Assessment

**Gears in places you would not think!**

- [Natures Gears](https://www.youtube.com/watch?v=gRXHKPGq_HQ)

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 10 slides: Gears" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

**Links and videos from the slides**

- [Slide 7 video: Fellows Gear Shaper, The Art of Generating Gears](https://www.youtube.com/watch?v=A3X8cuJKyns){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A8: Gear Box

#### Instructions

In this assignment you have the opportunity to design parts of a gear box. Your work includes the design of a shaft for strength, journal bearings, and a gearbox housing. Turn in the assignment through your portfolio, including CAD files, pictures of sketches, drawings, writings etc., under your Design Assignments tab. Make sure the assignment is legible and laid out in a structured manner. Use headers. New procedure: along with posting your work on your portfolio, **submit a pdf through canvas.**

#### Objectives

- Design a gearbox that can be assembled and disassembled.
- Analyze and size input and output shafts for strength.
- Design journal bearings to support shafts.
- Create a gearbox housing with proper clearance and fastening.
- Use parametric CAD modeling to generate a final design.
- Document calculations, sketches, and lessons learned.

#### Readings

D. J. Dunn, freestudy.co.uk

- [“Mechanical Power Transmission Systems: Tutorial Gears”](https://drive.google.com/file/d/0B_9_QFV-DZ-yeS1wdE1jTXZ0RDQ/view?usp=sharing&resourcekey=0-yk9DIEwAd5PoV_KUHUflqg)

*Machinery’s Handbook*

- Shafts, pg. 295 to 297
- Gears and Gearing, pg. 2204 to 2211
- Plain Bearings Materials, pg. 2435 to 2443

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. Document each step in the process, no step is too small.

- Document the process which includes many pictures with overviews of images
- Detailed lessons learned throughout the process
- Detail any mistakes throughout the process
- Actual time it took from start to finish

**Failure to put a *link* for downloading your CAD file will result in a 15% deduction to your final grade.**

**Failure to input *headers* in your assignment will result in a 15% deduction to your final grade.**

#### Description

Design a gearbox which can be assembled and disassembled. The spur gears have a gear ratio of 24:9 and are listed in the Resources section. The output gear torque and speed are to be 1.25 in-lbf and 1100 rpm relative. The input (pinion, power-transmission) and output (gear, short shaft) shaft diameters are .125 and .25 inches respectively and each has a length of 1 inch. Use the appropriate equations in the Machinery’s Handbook for empirical units. The critical features of the gearbox include the shafts and the journal bearings.

*Assumptions:*

- Assume appropriate strength of shafts; use the Machinery’s Handbook.
- The gear train is ideal.
- The moment of the radial force from the gear train is small enough to be ignored.

*Note:*

- The shafts are press fit through the hubs of the gears.
- Make sure there is enough clearance between the gears and the gearbox.
- Use a running sliding fit for the size of the hole for the shafts.

<figure markdown>
![CAD view of a large spur gear labeled Gear meshed with a small spur gear labeled Pinion](images/a8-figure1-meshed-gears.png){ width="440" }
<figcaption>Figure #1. Shows two meshed gears that need housing around them.</figcaption>
</figure>

#### Outline

1. (15%) *Design of the shafts:* Use the equations for stress outlined in lecture and the Machinery’s Handbook to determine if the input and output shafts’ diameters are sufficient.
    1. Input Shaft (power-transmission)
        1. (.5%) List all the knowns and unknowns.
        2. (1.5%) Detail an FBD of the shafts.
        3. (4%) Model the equations and solve algebraically.
        4. (1%) Numerically solve for the stress.
        5. (.5%) Answer if sufficient or not. If not, recommend a new diameter.
    2. Output Shaft (Short Shaft)
        1. (.5%) List all the knowns and unknowns.
        2. (1.5%) Detail an FBD of the shafts.
        3. (4%) Model the equations and solve algebraically.
        4. (1%) Numerically solve for the stress.
        5. (.5%) Answer if sufficient or not. If not, recommend a new diameter.
2. (30%) Design journal bearings:
    1. (10%) Choose an appropriate size and length of the journal bearing; determine the pressure, velocity and PV rating.
        1. (1%) List all the knowns and unknowns.
        2. (2%) Detail an FBD of the journal bearing.
        3. (4%) Model the equations and solve algebraically.
        4. (1%) Numerically solve for the pressure, velocity, and PV.
        5. (2%) Select the material using the table outlined in the lecture.
    2. (10%) Design the thickness of the journal bearing.
        1. (1%) List all the knowns and unknowns.
        2. (3%) Detail an FBD of the stresses around the journal bearing.
        3. (5%) Model the equations and solve algebraically.
        4. (1%) Numerically solve for the thickness.
    3. (10%) Select the journal bearings that suit the application on McMaster-Carr and list the component name in your portfolio.
3. (5%) Sketch a two-component gearbox housing fitted together. Determine how the two components fit together. For example, a snap fit or nuts and bolts are two different ways to affix the different parts of the gearbox together. [Gear Box Housing](https://www.google.com/search?q=gearbox+housing&udm=2)
4. (45%) Generate a CAD model of the two halves of the gearbox.
    1. **Where appropriate, parametrically** generate critical features of a solid model starting with the known parameters and finishing with the dimensions and material.
    2. Download the necessary items from McMaster-Carr.
    3. Generate the rest of the solid model.
5. (5%) Detail lessons learned throughout the assignment. **No lesson is too small.**

#### 2157 Students Only

**(30%) Topic:** Drawings (2 shafts, 2-part gear housing, 2 plain bearings, and an assembly)

- Produce six multi-view CAD drawings and one assembly drawing with complete dimensioning and proper tolerancing.
- Apply **ASME Y14.5 standards** for dimensioning and tolerancing.
- Include the following:
    - Third-angle projection layout.
    - Tolerance block consistent with course standards:
        - X.X ± .02
        - X.XX ± .01
        - X.XXX ± .005
    - When appropriate, apply other views for clarity.
    - At least **two callouts** for different tolerancing applied to critical features.

#### Resources

1. Pinion Gear: [McMaster-Carr 7880K19](https://www.mcmaster.com/catalog/129/1330/7880K19)
2. Gear: [McMaster-Carr 7880K24](https://www.mcmaster.com/catalog/129/1330/7880K24)
3. Journal Bearings (Sleeve): [McMaster-Carr sleeve bearings](https://www.mcmaster.com/products/journal-bearings/sleeve-bearings-3~/)

</div>
