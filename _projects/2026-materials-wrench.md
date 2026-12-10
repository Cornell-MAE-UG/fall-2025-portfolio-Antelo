---
layout: project
title: Torque Wrench Design
description: Mechanics of Materials (MAE 3270) Design Project
technologies: Fusion 360, Ansys Mechanical, Granta
image: assets/images/Cheap-Torque-Wrench.jpg
subcollection: false
---

For my Mechanics of Materials course, I was tasked with designing a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf. The design was to satisfy the following requirements:

<br>

- Sustain 600 in-lbf torque for 10^5 cycles.
- Attain at least a deflection of 1 inch at the rated torque of 600 in-lbf.
- Safety factor of Xo = 2 for yield or brittle failure
- Safety factor of XK = 2 for crack growth from an assumed crack of depth 0.04 inches
- Fatigue stress safety factor of XS = 1.5.
- Considerations for cost, weight, and environmental concerns were also made.

To design this component, I worked with fellow student Keira He to iterate from a baseline design with hand calculations, applying beam bending theory, fracture mechanics, and fatigue topics taught in MAE 3270. Then, the design was validate with FEM analysis in Ansys Static Structural.

# Baseline Design

### Hand Calculations
A spreadsheet calculator was used to compute calculations for our baseline design. Starting with the dimensions and material provided in HW 11, the parameters and resulting comparisons to the requirements are below. The assumptions made were:

- Material properties values were the average of the ranges extracted from Ansys Granta EduPack.
- Assume the wrench handle to be a rectangular beam with dimensions L x b x h, and exclude the drive component from the analysis.
- For fracture factor of safety, assume a crack notched into the thinnest side of the beam. 

Below is the spreadsheet calculator for the baseline design, including computed factors of safety and comparison to requirements. This design did not meet load point deflection or crack growth requirements. The maximum normal stress was 45000 psi, and the total load point deflection was 
0.33 in.

![Baseline design spreadsheet]({{ "assets/images/baseline-design-spreadsheet.png" | relative_url }}){: .full-width-image}

### FEM Analysis

A CAD model of the baseline design was produced in Fusion 360 including the ⅜ x ⅜ inch drive. Then, the clamped boundary condition and load point force (600 lbf/12 in = 50 lbf) were added to an Ansys Static Structural model, and the simulation results can be seen below. The maximum normal stresses were -1.1268e5 psi in the drive-handle interface. In the handle body, the largest normal stress was 44849 psi. The maximum point load deflection was 0.34957 in.

![Baseline design deformation]({{ "assets/images/baseline-design-deform.png" | relative_url }}){: .full-width-image}
<p style="font-style: italic;">Baseline deformation results</p>

![Baseline design stress]({{ "assets/images/baseline-design-stress.png" | relative_url }}){: .full-width-image}
<p style="font-style: italic;">Baseline stress results</p>

![Baseline design stress closeup]({{ "assets/images/baseline-design-stress-closeup.png" | relative_url }}){: .full-width-image}
<p style="font-style: italic;">Baseline stress results in drive-handle interface</p>

### FEM and Hand Calculation Comparison
A summary of the calculations from both methods is provided in the table here:


<style>
  .bom-scroll-wrapper {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    border: 1px solid #444;
    border-radius: 6px;
    margin-bottom: 2rem;
    box-shadow: inset -6px 0 10px -6px rgba(0,0,0,0.3);
  }
  .bom-scroll-wrapper table {
    min-width: 900px;
    border-collapse: collapse;
    font-size: 0.85rem;
    width: 100%;
    background-color: #2a2a2a;
    color: #fff;
  }
  .bom-scroll-wrapper th {
    background-color: #111;
    color: #fff;
    padding: 8px 12px;
    text-align: left;
    white-space: nowrap;
    border-bottom: 2px solid #555;
  }
  .bom-scroll-wrapper td {
    padding: 7px 12px;
    border-bottom: 1px solid #444;
    vertical-align: top;
    background-color: #2a2a2a;
    color: #fff;
  }
  .bom-scroll-wrapper tr.total-row td {
    background-color: #111;
    color: #fff;
    font-weight: bold;
    border-top: 2px solid #555;
  }
  .bom-label {
    font-size: 0.78rem;
    color: #888;
    margin-bottom: 4px;
    font-style: italic;
  }
  .grand-total-table {
    border-collapse: collapse;
    font-size: 0.9rem;
    margin-top: 0.5rem;
    width: 100%;
    max-width: 400px;
    background-color: #2a2a2a;
    color: #fff;
  }
  .grand-total-table th {
    background-color: #111;
    color: #fff;
    padding: 8px 14px;
    text-align: left;
    border-bottom: 2px solid #555;
  }
  .grand-total-table td {
    padding: 7px 14px;
    border-bottom: 1px solid #444;
    background-color: #2a2a2a;
    color: #fff;
  }
  .grand-total-table tr.total-row td {
    background-color: #111;
    color: #fff;
    font-weight: bold;
    border-top: 2px solid #555;
  }
</style>

<table>
    <thead>
        <tr>
        <th scope="col">Analysis Method</th>
        <th scope="col">Hand Calculations</th>
        <th scope="col">FEM Analysis</th>
        </tr>
    </thead>
  <tbody>
    <tr>
      <th scope="row">Total Deformation (in)</th>
      <td>0.33</td>
      <td>0.35</td>
    </tr>
    <tr>
      <th scope="row">Maximum Normal Stress (psi)</th>
      <td>4.5e4</td>
      <td>On drive-handle interface: 1.1268e5
        On wrench body: 4.49e4</td>
    </tr>
  </tbody>
</table>


<table class="grand-total-table">
  <thead>
    <tr>
      <th>Analysis Method</th>
      <th>Hand Calculations</th>
      <th>FEM Analysis</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>>Total Deformation (in)</td>
      <td>0.33</td>
      <td>0.35</td>
    </tr>
    <tr>
      <td>Maximum Normal Stress</td>
      <td>45e4</td>
      <td>On drive-handle interface: 1.1268e5
        On wrench body: 4.49e4</td>
    </tr>
  </tbody>
</table>


<br>

The absolute maximum stress for the FEM was an order of magnitude larger than the hand calculated maximum normal stress. However, the maximum FEM stress appears at the drive-handle interface where there is a coarse mesh, and the stress drops in value quickly over the adjacent meshes. Thus, this value appears to be an artifact stress concentration. In the handle, the maximum stress (4.49e4 psi) is much closer, aligning with the calculation only considering the rectangular handle.

The FEM displacement and hand calculated displacement were similar, with a 14% difference. 

Therefore, we expect the FEM for the improved design to be a good approximation of the maximum deflection and normal stress, but have varying numbers in specific spots due to stress concentration and approximations of boundary and loading conditions.

# Final Design

### Hand Calculations, CAD Model, and Material Choice
The spreadsheet calculator was used to compute calculations to iterate on the baseline design by updating material properties and geometric dimensions. 

![Final design spreadsheet]({{ "assets/images/final-design-spreadsheet.png" | relative_url }}){: .full-width-image}

Below are images of the CAD of our improved design to meet the requirements, with its key dimensions shown. 

![Final design L]({{ "assets/images/final-design-L.png" | relative_url }}){: .full-width-image}
<p style="font-style: italic;">L=19.5 in</p>

![Final design b]({{ "assets/images/final-design-b.png" | relative_url }}){: .full-width-image}
<p style="font-style: italic;">b=0.25 in</p>

![Final design h]({{ "assets/images/final-design-h.png" | relative_url }}){: .full-width-image}
<p style="font-style: italic;">h=0.6 in</p>

![Final design drive width]({{ "assets/images/final-design-drive-width.png" | relative_url }}){: .full-width-image}<p style="font-style: italic;">Drive width=0.375 in</p>

![Final design drive height]({{ "assets/images/final-design-drive-height.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Drive height=0.375 in</p>

The material used is Ti-4V. The relevant mechanical properties are the Young’s Modulus (E) of 16.65 MPa and the Poisson’s ratio of .34.

### FEM Analysis

The loads and boundary conditions applied to the model are represented in the diagram below. The shaded green faces of the top drive were clamped by applying a deflection of 0 inches in the x, y, and z directions. A force in the -z-direction was applied to the face at the end of the handle.

![Final design loads diagram]({{ "assets/images/final-design-loads-diagram.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Diagram of how loads and boundary conditions were applied to the model. </p>

Ansys Static Structural was used to observe the wrench’s behavior under a 600 lbf-in/19.5 in = 30.77 lbf lateral force on the drive. The contour plots of the maximum normal stress are shown.

![Final design stress]({{ "assets/images/final-design-stress.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Normal stress results. </p>

The normal stress results show a much higher maximum stress than our hand calculations predicted due to stress concentrations at the interface between the drive and handle.

![Final design stress closeup drive]({{ "assets/images/final-design-stress-closeup-drive.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Normal stress results at the drive-handle interface </p>

At the interface between the drive and handle, the minimum and maximum stresses are at the boundary conditions where there are high nodal differences and do not necessarily represent what the part sees in reality. Using the probe in Ansys on the handle, we see that the maximum stresses we can reasonably expect on the part in reality are closer to 36,000-39,000 psi, which is closer to the hand-calculated maximum stress of 40,000 psi. On the opposite side of the handle in compression, we see a similar magnitude, but a negative value, compared to the maximum tensile stresses.

![Final design stress closeup probe one]({{ "assets/images/final-design-stress-closeup-probeone.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Side of handle in compression </p>

![Final design stress closeup probe two]({{ "assets/images/final-design-closeup-probetwo.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Side of handle in tension </p>

The deformation results show a minimum deflection of 0 inches where the drive is clamped, and a maximum deflection of 1.066 inches at the end of the handle.

![Final design deform]({{ "assets/images/final-design-deform.png" | relative_url }}){: .full-width-image} <p style="font-style: italic;">Deformation results</p>

### Other Design Considerations

A summary of the cost, weight, and environmental considerations of the design are:

- Material Cost: $5.59 in USD
- Weight: 0.48 lb
- Recyclability: Yes
- Machinability: Difficult. Titanium alloys require special toolings to combat adverse effects of the material’s low heat conductivity.
- Corrosion resistance: Excellent

# Reflection

Other considerations for this design, if it were to be manufactured and sold, are:
- Availability of the alloy material, and other supply-chain logistics for the tools required to produce the geometry. 
- Labor cost, especially considering the ‘difficult’ rating of machinability for titanium, 
- The production scale should also be appropriate to meet profit margin and ensure enough wrenches are made and distributed to get return on investment. 
- Features designed for user comfort, such as handle grips or rounding of sharp corners

Additional requirements to fully design, price, and manufacture this torque wrench would be manufacturing tools at our disposal, a study of the current wrench market to understand how the product improves upon its competitors, and material procurement.

The requisite knowledge for producing this wrench could be found from peers experienced in manufacturing operations (internal or external to your company), machinists who have expertise in making such devices or working with such materials, or contractors who specialize in this type of production for a quote.

Lifelong learning is essential for engineers because there are always new tools, software, and discoveries being made that can streamline work and help solve hard problems. Additionally, for those who may switch from one workplace to another, the knowledge and work can look very different and would require engineers to pick up information quickly on the job. I envision myself approaching continuous learning throughout my career as I do now – by asking as many questions as possible. Additionally, I’ll look to stay engaged with certifications and take advantage of any tuition assistance or classes my workplace may provide to enhance my academic education.












