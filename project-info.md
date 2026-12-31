# Wind Turbine Blade Redesign

Context: undergraduate research for Prof. A. Ahmed. Improve the physical design of a 35 m blade from a past student's research report. CAD and FEA study, in progress.

Problem: a review of the original report found its FEA unreliable: deflection units were off by a factor of 1,000, the stress and strain results implied the wrong material stiffness, and no gravity load was included. The blade itself was a near-solid, untwisted paddle shape.

Approach: rebuilt the original blade as a baseline. Redesigned it as a hollow, twisted blade with glass spar caps (69 mm at 10 m span), two shear webs and foam-cored glass skins (5 mm glass each side of a 30 mm foam core). Ran a blade element momentum (BEM) analysis for power and a section model for strength, stiffness and buckling under a gust. A safety review showed the first redesign would buckle in gusts, so foam-cored skins, a lightning conductor path and a hollow tip were added. Checked the final design with a composite shell FEA.

Result:
- Estimated power coefficient rose from 0.41 to 0.48 (about 17% more power).
- Final blade mass 10.4 t.
- Gust tip deflection 4.10 m (FEA) against a 4.5 m limit; 4.47 m in the section model.
- Peak spanwise stress about 121 MPa: pressure skin in tension, suction skin in compression.
- Buckling factor 1.67 from the section model; not yet confirmed by FEA.
- Next step: ANSYS composite and buckling validation.

## Images (in order)
- 01-main.jpg: caption "Original blade (blue) vs redesign (white): a solid, untwisted paddle replaced by a slender, twisted, hollow blade."
- 02-section.jpg: caption "Redesigned cross-section 10 m from the root: glass spar caps, two shear webs and foam-cored skins."
- 03-fea.jpg: caption "Composite shell FEA under gust load: tension in the pressure skin, compression in the suction skin, and 4.10 m tip deflection against a 4.5 m limit."
- 04-original-fea.jpg: caption "Original blade under a 415 kN wind load: peak 15 MPa near the root. Low stress because the section is nearly solid, carrying far more material than needed."

Note: confirm with Prof. Ahmed before publishing, since this builds on another student's report.
