## Procedure

1. Review **Concept** and **Why 50 Ω?** in the header, then select **Design and Simulation**. Open **Model notes** under **Design Parameters** to review the assumptions and limitations.

2. In **Design Parameters**, keep **Design Mode** selected and confirm the default design (operating frequency = 2.45 GHz, target resistance = 50 Ω, reference impedance = 50 Ω, probe diameter = 0.65 mm, substrate material = RT/duroid 5880, relative permittivity (εᵣ) = 2.2, loss tangent (tan δ) = 0.0009, substrate thickness = 0.787 mm and conductor = Copper).

3. Click **Run Simulation** in the left panel, then click **View results and plots**. In **Simulation results**, record the patch length, patch width, feed position, modal resonance, input impedance, S11, VSWR, minimum-S11 frequency, −10 dB bandwidth, directivity and E-plane/H-plane HPBW. Compare the calculated input impedance with the target resistance and distinguish modal resonance from the minimum-S11 frequency.

4. Scroll within the right panel to **Geometry preview**. Examine **3D View**, **Top View** and **Cross-section**. Identify the patch, substrate, ground plane, coaxial probe and feed position. Drag to rotate the 3D model and use the reset-view button to restore its orientation.

5. Open **S-Parameters & Impedance**. Select **S11** and observe the reflection minimum and −10 dB matched interval. Compare the corresponding **VSWR** and **Impedance** plots; identify the real and imaginary parts of input impedance and observe where the reactance becomes zero. Use **Focus on Resonance** for a narrower view. Select **Auto Sweep** and click **Run Sweep** to restore the automatic range.

6. In **Sweep settings**, select **Custom Sweep**, set **Start (GHz)** to 2.40, **Stop (GHz)** to 2.50 and **Frequency samples** to 501. Click **Run Sweep** and compare the results with the automatic sweep. Record the two −10 dB crossing frequencies when available and calculate their difference in MHz.

7. Open **Radiation Pattern** and select **Combined**, then examine **E-plane**, **H-plane** and **3D**. Compare the principal-plane shapes and half-power beamwidths. Switch between **Linear power** and **Normalized dB** in the polar plots. Rotate the 3D pattern and identify its broadside maximum.

8. Open **Field Distribution**. Select **Electric E_z**, examine **Top** and **Cross-section**, and compare the edge and centre field magnitudes at RF phase 0°. Select **Magnetic H_y** and **Current J_x** and move the RF phase to 90°. Observe the centre maxima, edge nodes and opposite patch/ground current directions. Switch between **Signed** and **Magnitude**, toggle **Direction vectors** and **Spatial nodes & maxima**, then use **Play** and **Pause** to observe the animation.

9. Click **Transfer to Analysis** in **Simulation results**. The calculated geometry is transferred at full precision. Click **Run Simulation** in **Analysis Mode** and verify that the default matching and geometry results agree with those obtained in Design Mode. Change only the patch length to 42 mm and run again. Record the modal resonance and minimum-S11 frequency and compare them with the default results.

10. Click **Reset**, run the default Design Mode and transfer to Analysis again. Change only the feed position to 10 mm and run the simulation. Record input impedance, S11 and VSWR. Then set the feed position to 16 mm and repeat. Compare the results with the default feed position. Press **L/2** to place the feed at the exact modal node and click **Run Simulation**. Observe the uncoupled-mode message.

11. Click **Reset**, change the operating frequency to 2.20 GHz in **Design Mode** and run the simulation. Compare the newly calculated patch dimensions with those for 2.45 GHz. Reset again, change the substrate thickness to 0.508 mm and probe diameter to 0.40 mm, and run the 2.45 GHz design. Compare the calculated −10 dB bandwidth and sampled surface-wave estimate with the default design.

12. Click **Reset**, set substrate thickness to 1.575 mm and probe diameter to 1.27 mm, and click **Run Simulation**. Observe the unsupported-input message associated with the surface-wave screen. Restore the default settings. Summarize how frequency, length, feed position and substrate thickness affect the analytical design, matching and radiation characteristics.

**Notes:**

- On desktop, the left parameter panel and the right visualization panel scroll independently. Use the step arrows or enter values directly. Record results before changing inputs and click **Run Simulation** after each parameter change. Use **Run Sweep** after changing sweep settings.
- All distances are in mm unless otherwise specified. Frequency inputs are in GHz. Keep inputs within the displayed model limits.
- The default design is expected to give model dimensions of approximately L = 40.59817 mm, W = 48.36872 mm and x_f = 13.42471 mm, modal resonance ≈ 2.446889 GHz, calculated input impedance ≈ 50 + j0 Ω and −10 dB bandwidth ≈ 23.16 MHz. These are calculated reference values, not laboratory measurements. The displayed S11 floor is −50 dB.
- If a complete −10 dB interval is not available, record the reported status rather than estimating a bandwidth. The surface-wave filter is a numerical screening criterion, not proof of physical accuracy.
- Radiation plots represent an ideal infinite-ground model, and field plots represent normalized ideal TM₁₀ cavity profiles. Independent physical validation and faculty approval of the quantitative outputs remain pending.
