## Theory

### Rectangular Microstrip Patch Antenna

A microstrip patch antenna consists of a thin metallic patch on one face of a dielectric substrate and a conducting ground plane on the opposite face. In this experiment, the patch is rectangular and is excited using a coaxial probe. The inner conductor of the probe connects to the patch, while the outer conductor connects to the ground plane.

The patch supports standing electromagnetic waves. Electric fields extend beyond its open edges due to fringing. Radiation from the two principal radiating edges combines to form a predominantly broadside radiation pattern.

The important geometric and material parameters are:

- Patch length, $L$, and width, $W$.
- Substrate thickness, $h$, relative permittivity, $\varepsilon_r$, and loss tangent, $\tan\delta$.
- Coaxial probe diameter, $d_p$, and feed position, $x_f$.
- Operating or evaluation frequency, $f$, and reference impedance, $Z_0$.

The coordinate system uses $0\le x\le L$ along the length, $-W/2\le y\le W/2$ along the width and $0\le z\le h$ through the substrate. The feed position is measured from the radiating edge at $x=0$ along the width centreline ($y=0$). The broadside direction is $+z$.

### 1. Operating Principle and Resonant Frequency

The dominant mode of the rectangular patch is the $\mathrm{TM}_{10}$ mode in the coordinate convention of this experiment. The electric field varies approximately over half a wavelength along the patch length. The patch behaves like a half-wavelength resonant cavity bounded by approximately conducting top and bottom surfaces and open side edges.

The free-space wavelength is

$$
\lambda_0=\frac{c}{f},
$$

where $c$ is the speed of light in free space.

Because some of the fringing field extends into air, the effective permittivity is generally smaller than the substrate relative permittivity. The conventional transmission-line design equations provide a preliminary width and length:

$$
W=\frac{c}{2f_0}\sqrt{\frac{2}{\varepsilon_r+1}},
$$

$$
\varepsilon_{\mathrm{eff}}=\frac{\varepsilon_r+1}{2}
+\frac{\varepsilon_r-1}{2}\left(1+\frac{12h}{W}\right)^{-1/2},
$$

$$
\Delta L=0.412h\frac{(\varepsilon_{\mathrm{eff}}+0.3)(W/h+0.264)}
{(\varepsilon_{\mathrm{eff}}-0.258)(W/h+0.8)},
$$

$$
L_{\mathrm{seed}}=\frac{c}{2f_0\sqrt{\varepsilon_{\mathrm{eff}}}}-2\Delta L.
$$

Here $f_0$ is the desired operating frequency, and $\Delta L$ is an approximate fringing extension at each radiating edge. These equations are initial design estimates, not the final matching solution of the simulator.

The simulator uses a hybrid single-mode cavity and equivalent-circuit model for the final calculation. It employs a dynamic effective permittivity $\varepsilon_{\mathrm{dyn}}=C_{\mathrm{dyn}}/C_{\mathrm{air}}$, where the capacitances include approximate edge corrections with dielectric and air, respectively, and an effective cavity length $L_e$. Its modal resonant frequency is

$$
f_r=\frac{c}{2L_e\sqrt{\varepsilon_{\mathrm{dyn}}}}.
$$

The effective cavity length and dynamic permittivity used here are distinct from the transmission-line seed quantities. In Design Mode the final physical length and feed location are solved together to approach the target real impedance at the specified operating frequency. For a fixed geometry in Analysis Mode, increasing the physical length generally lowers the fundamental modal frequency.

### 2. Input Impedance and Feed Position

The two radiating edges can be represented by equivalent slots. In the implemented approximation, the radiation conductance is

$$
G_{\mathrm{rad}}=2(G_1+G_{12}),
$$

where $G_1$ is the self-conductance of one slot and $G_{12}$ represents mutual conductance between the slots. Both are evaluated using the physical slot separation $L$ at modal resonance.

The model represents radiation and approximate losses by conductances in a resonant parallel circuit:

$$
G_{\mathrm{tot}}=G_{\mathrm{rad}}+G_c+G_d,\qquad
R_{\mathrm{edge}}=\frac{1}{G_{\mathrm{tot}}}.
$$

The effective parallel resistance seen by a probe at $x_f$ varies with the modal excitation:

$$
R_p=R_{\mathrm{edge}}\cos^2\left(\frac{\pi x_f}{L}\right).
$$

Thus, moving the feed from a radiating edge toward the centre generally reduces its coupling to the dominant mode. At the exact centre, this ideal mode has zero electric-field amplitude; the simulator reports the mode as uncoupled rather than assigning a valid driven response.

A narrowband equivalent-circuit approximation near the modal resonance uses

$$
u=Q_T\left(\frac{f}{f_r}-\frac{f_r}{f}\right),
$$

$$
Z_{\mathrm{in}}(f)=\frac{R_p}{1+ju}+jX_p(f)=R(f)+jX(f).
$$

Consequently,

$$
R(f)=\frac{R_p}{1+u^2},\qquad
X(f)=X_p(f)-\frac{R_pu}{1+u^2}.
$$

Here $X_p(f)$ is the approximate inductive reactance of the coaxial probe, and $Q_T$ is the total model quality factor. The implemented probe term is

$$
X_p(f)=377\frac{fh}{c}\ln\left(\frac{c}{\pi f d_p\sqrt{\varepsilon_r}}\right).
$$

It uses the probe diameter, not the radius, and is an approximation rather than a complete connector or launch model.

A desirable match to a real reference impedance of 50 Ω occurs when $R=50\,\Omega$ and $X=0$. Target resistance and reference impedance are separate inputs. An exact match in this mathematical model does not guarantee an exact match in a manufactured antenna. The modal frequency, frequency of minimum reflection and frequency of zero input reactance need not coincide.

### 3. Reflection Coefficient, S11 and VSWR

For this one-port antenna with real positive reference impedance $Z_0$,

$$
\Gamma=S_{11}=\frac{Z_{\mathrm{in}}-Z_0}{Z_{\mathrm{in}}+Z_0}.
$$

The logarithmic reflection magnitude and voltage standing-wave ratio are

$$
S_{11,\mathrm{dB}}=20\log_{10}|\Gamma|,
$$

$$
\mathrm{VSWR}=\frac{1+|\Gamma|}{1-|\Gamma|}.
$$

Return loss is $-20\log_{10}|\Gamma|$, the negative of the S11 value in dB. A smaller reflection magnitude indicates better matching; at an ideal match, $|\Gamma|=0$ and VSWR = 1.

The commonly used matching criterion of S11 at or below −10 dB corresponds to reflected power of at most 10% of the incident power:

$$
\frac{P_{\mathrm{reflected}}}{P_{\mathrm{incident}}}=|\Gamma|^2.
$$

The remaining accepted power is not necessarily all radiated: some may be dissipated or coupled into other channels. The simulator displays S11 no lower than −50 dB for readability, while retaining the original calculated reflection value internally.

### 4. Impedance Bandwidth and Loss

If the matched interval around a reflection minimum has two −10 dB crossings at $f_L$ and $f_H$, the model impedance bandwidth is

$$
\mathrm{BW}_{-10\,\mathrm{dB}}=f_H-f_L.
$$

The interval is not the half-power radiation beamwidth or the 3 dB bandwidth of a transmission resonator. If a complete matched interval cannot be identified within the allowed sweep, the simulator does not invent its bandwidth.

The cavity approximation uses an equivalent capacitance

$$
C_{\mathrm{eq}}=\frac{\varepsilon_0\varepsilon_{\mathrm{dyn}}LW}{2h}
$$

and the following quality-factor relationship:

$$
Q_T=\frac{2\pi f_r C_{\mathrm{eq}}}{G_{\mathrm{tot}}},
\qquad
\frac{1}{Q_T}=\frac{1}{Q_{\mathrm{rad}}}+\frac{1}{Q_c}+\frac{1}{Q_d}.
$$

The conductor and dielectric approximations are $Q_c=h/\delta_s$ for smooth thick copper, where $\delta_s$ is skin depth, and $Q_d\approx 1/\tan\delta$. A perfect electric conductor (PEC) omits the conductor loss term. Dielectric and conductor losses can affect resistance, quality factor and matching bandwidth; a larger impedance bandwidth caused by losses does not imply improved radiation efficiency.

### 5. Radiation Pattern and Directivity

Radiation from the two principal slots interferes to form the approximate broadside pattern. The implemented far-field normalized power for the upper hemisphere is

$$
P_n(\theta,\phi)=
(1-v^2)
\left[\frac{\sin(\pi fWv/c)}{\pi fWv/c}
\cos(\pi fLu/c)\right]^2,
$$

where $u=\sin\theta\cos\phi$ and $v=\sin\theta\sin\phi$. The sinc factor has value 1 when its argument is zero. Here $\theta$ is measured from $+z$, and $\phi$ is measured from $+x$ toward $+y$. The ideal infinite ground assumption suppresses radiation into the lower hemisphere.

The principal cuts are the E-plane (xz, $\phi=0$) and H-plane (yz, $\phi=90^\circ$). The half-power beamwidth (HPBW) is the angle between the two directions on either side of the main beam where normalized power is 0.5 (approximately −3 dB).

For a pattern normalized to unity at its maximum,

$$
D=\frac{4\pi}{\int_{4\pi}P_n(\theta,\phi)\,d\Omega},
\qquad
D_{\mathrm{dBi}}=10\log_{10}D.
$$

Directivity describes angular concentration of radiation; it is not gain or realized gain. The simulator displays normalized power patterns and model directivity/HPBW at the selected evaluation frequency, not the absolute radiated power.

### 6. Ideal Modal Field Distribution

For an ideal $\mathrm{TM}_{10}$ cavity, the normalized instantaneous field profiles follow

$$
E_z=\cos\left(\frac{\pi x}{L}\right)\cos\psi,
$$

$$
H_y=-\sin\left(\frac{\pi x}{L}\right)\sin\psi.
$$

Here $\psi$ is the displayed RF phase. Each component is normalized to its own maximum over the RF cycle. The signs show direction in the chosen coordinate convention, not dimensional field strength.

- Electric-field magnitude has spatial maxima at the radiating edges and a node at the centre.
- Magnetic-field and surface-current magnitude have a maximum at the centre and nodes at the radiating edges.
- The signs of the longitudinal surface currents on patch and ground are opposite in this ideal mode.
- Electric and magnetic components are in temporal quadrature. The RF phase control displays the ideal spatial standing wave over a cycle.

These plots represent normalized ideal cavity fields; they do not calculate driven field amplitude, external fringing vectors, or connector fields.

### 7. Model Scope and Limitations

The simulation is a hybrid analytical teaching prototype, not a full-wave solver. It assumes a rectangular, centreline probe-fed patch, a dominant single mode, an ideal infinite ground plane, constant nominal dielectric properties and narrowband operation. Real finite ground dimensions, manufacturing tolerances, surface roughness, connector parasitics, higher modes and surface waves can affect measured results.

The numerical surface-wave filter screens the maximum of twelve prescribed-current spectral estimates at the modal frequency and ±10%, using alternative current profiles and lengths without credit for conductor or dielectric loss. The screen rejects configurations above its 3% criterion or with unresolved numerical classification near the limit. Passing the filter does not establish a physical driven-power bound or accuracy over a continuous frequency band. The model omits surface-wave power from the equivalent circuit. Inputs outside supported geometric, material and frequency checks are rejected or marked research only.

The calculated impedance, bandwidth, absolute directivity and HPBW are provisional model estimates. Independent physical validation and faculty approval of their educational use are pending. Numerical agreement alone does not establish agreement with measurements. This document and the accompanying simulator are review candidates and must not be described as physically validated.



The sources support the underlying antenna and microwave principles. The simulator-specific hybrid combination and numerical screening should not be attributed wholesale to any one reference or treated as validated by its publication.
