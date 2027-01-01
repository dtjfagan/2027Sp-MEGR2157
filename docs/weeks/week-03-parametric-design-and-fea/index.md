# Week 3: Parametric Design and FEA

<div class="section-box" markdown>

## Agenda

This week you learn about two major tools in engineering design, parametric design and finite element analysis (FEA.) Parametric Design allows one to more easily modify and fork a design using driver and driven factors making the design easier. FEA allows a design engineer to examine and evaluate how a design is affected by different criteria.

- Machinery's Handbook 29th ed or recent
- Be careful modifying the portfolio page
- [A conversation with AI](https://docs.google.com/document/d/1KKlLjF9YSgKPBkgcZxVDGuo5E_5ykQVYKDSgwX9-HtE/edit?usp=sharing)
- Questions
- Hooke's Law
- Parametric Design and FEA Lecture
- Assignment
- Exam Prep Assessment

</div>

<div class="section-box" markdown>

## Lecture

<iframe src="slides.html" title="Week 3 slides: Parametric Design and FEA" style="width: 100%; aspect-ratio: 960 / 588; border: 0; border-radius: 6px;" allow="fullscreen" allowfullscreen loading="lazy"></iframe>

[Open the slides in a new tab](slides.html){ target="_blank" }

### SolidWorks Videos

Watch these in order. They are screen recordings with no sound.

**1. Enter parameters into SolidWorks (3:36)**

<iframe src="https://www.youtube.com/embed/KiqGHTiaF5E" title="SolidWorks: entering parameters" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>

[Watch on YouTube](https://www.youtube.com/watch?v=KiqGHTiaF5E){ target="_blank" }

**2. Apply parameters to a design (1:48)**

<iframe src="https://www.youtube.com/embed/qO-1-ReRDak" title="SolidWorks: applying parameters" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>

[Watch on YouTube](https://www.youtube.com/watch?v=qO-1-ReRDak){ target="_blank" }

**3. Finite element analysis: bar in tension (3:02)**

<iframe src="https://www.youtube.com/embed/QRyZPY84dx4" title="SolidWorks: FEA bar in tension" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>

[Watch on YouTube](https://www.youtube.com/watch?v=QRyZPY84dx4){ target="_blank" }

**4. Change the units of an FEA plot (1:02)**

<iframe src="https://www.youtube.com/embed/8PFH7gkocZE" title="SolidWorks: change plot units" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>

[Watch on YouTube](https://www.youtube.com/watch?v=8PFH7gkocZE){ target="_blank" }

</div>

<div class="section-box" markdown>

## Assignment

### A3: Parametric and FEA

#### Instructions

This week you have the opportunity to design for stiffness by producing/designing a bar using two types of analysis: axial deflection in the form of parametric modeling and finite element analysis. This assignment will enhance your comprehension of relating different parameters with each other, which include loads (forces), geometry (length/area) and materials. Remember, showcase your work in your portfolio/virtual notebook linking CAD files, sketches, drawings, calculations, writings etc. **Submit a pdf through canvas.** Make sure your portfolio/virtual notebook is structured and readable to your audience.

- *If applicable, scan your written work and **embed (not upload)** it in your assignment page in your portfolio.*

#### Documentation

The documentation’s intent is to capture your work and learning process from the time you read through the assignment all the way until you turn in your work. Your work may include but is not limited to your thoughts, your insights, your mistakes, your drawings, your calculations etc. A thorough example of documentation can be found on Carlos Soriano’s e-Portfolio [HERE](https://uncc.instructure.com/eportfolios/3380/Assignment_3). Notice how he captured his learning by noting the differences in the Modulus of Elasticity for each analysis.

- Document each step in the process, no step is too small.
- Document the process which includes many pictures with overviews of images
- Detailed lessons learned throughout the process
- Detail any mistakes throughout the process
- Actual time it took from start to finish

**Failure to put a *link* for downloading your CAD file will result in a 15% deduction to your final grade.**

**Failure to input *headers* in your assignment will result in a 15% deduction to your final grade.**

#### Objectives

- Use axial deflection modeling to design its dimensions
- Use parametric design to determine a bar’s length
- Introduce you to FEA (Finite Element Analysis)
- Introduce you to linking dimensions to appropriate parameters in CAD
- Compare and contrast the different analyses

#### Readings

*Machinery’s Handbook*, 32nd Edition

- Deflections, pg. 218

Autodesk

- [“Why Engineers Design with Parametric 3D”](https://damassets.autodesk.net/content/dam/autodesk/docs/pdfs/fy21-dm-pdmc-why-engineers-design-parametric-3D-en-asean.pdf)

#### Description

You are to design a bar using the criteria given for the material, maximum deflection, and load. The cross section is your choice: circular or rectangular. Determine the bar’s minimum geometry (i.e. length, cross-section dimensions, and weight) through parametric design while under direct tension. Then verify the geometry through finite element analysis.

<figure markdown>
![Bar fixed to a wall on the left with a distributed load F pulling to the right](images/a3-figure1-bar-distributed-load.png){ width="560" }
<figcaption>Figure #1. Sketch of bar with a distributed load.</figcaption>
</figure>

#### Outline

1. (45%) **Parametrically design** a bar in CAD with an applied direct load between 300 lb<sub>f</sub> &lt; F &lt; 500 lb<sub>f</sub>. The max axial deflection of the bar is .009 inches. The bar is to be designed from Aluminum with a range of Young’s Modulus from (8.5 - 11.5) x 10<sup>6</sup> psi.
    1. (5%) Choose the values for the cross-sectional area of the bar (diameter for a circular bar, or width, height, and thickness for a rectangular bar).
    2. (5%) Use the direct tension elongation equation in the Machinery’s Handbook to parametrically determine the length of the bar.
    3. (35%) Generate the bar in CAD by assigning the parameters of Modulus of Elasticity, max deflection, load, and your cross-section dimensions (diameter, or width, height, and thickness) to parametric equations in order to determine the length of the bar.
2. (40%) Conduct an FEA on the bar using the same load used to generate the bar’s geometry.
    1. (20%) Generate a deflection map in the FEA.
    2. (20%) Generate a von Mises Stress map.
    3. (5%) Check the maximum stress is lower than the strength of Aluminum (**S<sub>y</sub> = 40 ksi**) and note the safety factor.
3. (10%) Design Reflection
    1. (5%) Report the axial deflection from your parametric hand-calculation and from your FEA. Calculate the percent difference between the two.
        1. If there is a meaningful discrepancy, identify at least one likely source (e.g., assumptions in the hand-calc, boundary conditions, mesh density, material property inputs).
        2. If the two values are essentially the same, explain why you’d expect them to agree for this geometry and loading (e.g., no stress concentrations, simple axial loading, coarse mesh still adequate for a uniform cross-section).
        3. Either way, state which result you’d trust more for this design and why.
    2. (5%) Now imagine a fairly substantial pin hole on the left side of the bar. Look up the stress concentration factor (K<sub>t</sub>) for a hole in a flat bar in tension, or in a round bar if you chose a circular cross section (Peterson’s charts or Machinery’s Handbook). Using your FEA’s nominal stress away from the hole, estimate the peak stress at the hole and state whether it would still pass your safety factor. (Don’t redo the FEA!)
4. (5%) Lessons Learned: document mistakes made and actual time spent from start to finish.

#### 2157 Students Only

**(20%) Topic:** Modify Design Parameters

Cycle through #2, changing each of the design parameters, which include load, thickness, height and width (or load and diameter for a circular bar). Keep the material and the fixture the same.

Before you calculate, take a guess if the length will increase, decrease, or stay the same. (You will not be penalized for guessing incorrectly.)

#### Resources

1. Video of parametric design in Fusion 360 [HERE](https://www.youtube.com/watch?v=3GQHaYdmULs)
2. Video of FEA in Fusion 360 [HERE](https://www.youtube.com/watch?v=t2i51fjud5Q)
3. Video for FEA in Creo [HERE](https://www.youtube.com/watch?v=vi81fDCiW_8&list=PLNHkWfMqgWnJY9cOxMOLLQXWeLrjv_mmf)
4. Video for how to choose a material in Creo [HERE](https://www.youtube.com/watch?v=VIff_J5C1NM)
5. Video of parametric design in SolidWorks [HERE](https://www.google.com/search?q=how+to+use+equations+parametrically+in+solidworks&rlz=1C1GCEA_enUS924US924&oq=how+to+use+equations+parametrically+in+solidworks&gs_lcrp=EgZjaHJvbWUyBggAEEUYOdIBCTE0ODIzajBqN6gCALACAA&sourceid=chrome&ie=UTF-8#fpstate=ive&vld=cid:c96e23fb,vid:YV5BSSArjjU,st:0)
6. FEA video in SolidWorks [HERE](https://www.youtube.com/watch?v=KOcI2eQ036M)
7. MatWeb Material Property Data [HERE](https://www.matweb.com/search/datasheet.aspx?MatGUID=afc003f4fb40465fa3df05129f0e88e6&ckck=1)

</div>
