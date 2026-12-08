# Full-Wave Electromagnetic, Waveguide & Antenna Design in Ansys HFSS

**Author:** Abolfazl Alizadeh (*Department of Electrical Engineering, Ferdowsi University of Mashhad*)  
**Simulation Environment:** Ansys HFSS (3D Full-Wave Finite Element Method - FEM)

---

## 1. X-Band Septated T-Junction Waveguide Power Divider (`8–10 GHz`)
**Folder:** [`01_XBand_Waveguide_TJunction_Power_Divider/`](01_XBand_Waveguide_TJunction_Power_Divider/)

- **Parametric Geometry & Excitation:** PEC rectangular waveguide T-junction ($a = 0.4\text{ in}$, $b = 0.9\text{ in}$, arm length $L = 1.55\text{ in}$) with an internal inductive septum ($w = 0.1\text{ in}$, depth $0.45\text{ in}$), excited by three `Wave Ports` across $8\text{--}10\text{ GHz}$ ($f_0 = 10\text{ GHz}$).
- **Symmetric Divider Results:** Equal $-3\text{ dB}$ power division ($|S_{12}| = |S_{13}| \approx -3.5\text{ dB}$) with input return loss $|S_{11}|$ ranging from $-17\text{ dB}$ ($8\text{ GHz}$) to $-14\text{ dB}$ ($10\text{ GHz}$) and symmetric standing-wave electric field magnitude up to $3.77\times 10^3\text{ V/m}$.
- **Asymmetric Septum Offset ($+0.2\text{ in}$ toward Port 2):** Shifting the septum steers power predominantly into Port 3 while creating a deep resonant impedance match of $|S_{11}| = -32.0\text{ dB}$ at $8.95\text{ GHz}$.

![Waveguide Geometry](01_XBand_Waveguide_TJunction_Power_Divider/01_t_junction_3d_and_top_geometry.png)
![Symmetric E-Field](01_XBand_Waveguide_TJunction_Power_Divider/03_e_field_symmetric_3d.jpg)
![Asymmetric S-Parameters](01_XBand_Waveguide_TJunction_Power_Divider/04_asymmetric_septum_s_parameters_s11_32dB.png)
![Asymmetric E-Field](01_XBand_Waveguide_TJunction_Power_Divider/05_e_field_asymmetric_septum_offset.jpg)

---

## 2. Small Torus Loop Antenna & Parallel Anti-Resonance Analysis (`1–3 GHz`)
**Folder:** [`02_Small_Torus_Loop_Antenna_1_3GHz/`](02_Small_Torus_Loop_Antenna_1_3GHz/)

- **Structure:** Circular torus loop in the $XZ$-plane (major radius $R = 7.5\text{ mm} \approx \lambda/20$, wire radius $r = 0.15\text{ mm} \approx 0.002\lambda$) fed via a 2D `Lumped Port` across a $0.001\lambda$ gap.
- **Impedance Characterization ($Z_{11} = R_{\text{in}} + jX_{\text{in}}$):**
  - *Small-Loop Inductive Regime ($1.0\text{--}2.5\text{ GHz}$):* Input reactance increases linearly ($X_{\text{in}} = \omega L > 0$) while radiation resistance remains near $0\ \Omega$.
  - *Parallel Anti-Resonance ($2.78\text{ GHz}$):* Distributed loop capacitance resonates with loop inductance, producing a sharp real resistance peak of $\text{Re}(Z_{11}) \approx 17,000\ \Omega$ simultaneously with the inductive-to-capacitive zero-crossing of $\text{Im}(Z_{11})$.
- **Magnetic Dipole Far-Field Pattern:** Exhibits deep axial nulls along the loop normal ($\theta = 0^\circ, 180^\circ$) and omnidirectional toroidal radiation peaks ($\theta = \pm 90^\circ$) in the plane of the loop.

![Loop Geometry](02_Small_Torus_Loop_Antenna_1_3GHz/01_torus_loop_geometry.png)
![Real Impedance Peak](02_Small_Torus_Loop_Antenna_1_3GHz/02_input_impedance_real_peak_17kOhm.png)
![Imaginary Impedance Zero Crossing](02_Small_Torus_Loop_Antenna_1_3GHz/03_input_impedance_imag_reactance_zero_crossing.png)
![3D Toroidal Pattern](02_Small_Torus_Loop_Antenna_1_3GHz/08_3d_polar_radiation_pattern_side_toroid.png)

---

## 3. X-Band Conical Horn Antenna (`8–10 GHz`)
**Folder:** [`03_XBand_Conical_Horn_Antenna/`](03_XBand_Conical_Horn_Antenna/)

- **Design & Matching:** Cylindrical waveguide feed coupled to a flared PEC conical horn radiator inside an air radiation box.
- **Performance:** Broadband impedance match with return loss $|S_{11}|$ improving from $-21.2\text{ dB}$ at $8.0\text{ GHz}$ to $-34.0\text{ dB}$ at $10.0\text{ GHz}$, producing a directive single-lobe beam with a peak linear gain of $10.22$ ($\approx 10.1\text{ dBi}$).

![Conical Horn CAD](03_XBand_Conical_Horn_Antenna/01_conical_horn_3d_cad_model.png)
![Conical Horn S11](03_XBand_Conical_Horn_Antenna/02_conical_horn_s11_return_loss_8_10GHz.png)
![Conical Horn 3D Gain and Polar Pattern](03_XBand_Conical_Horn_Antenna/03_3d_gain_10dBi_and_polar_radiation_pattern.png)

---

## Summary of Simulated RF / Microwave Benchmarks

| Structure | Band | Key Impedance Result | Key Field / Radiation Result |
| :--- | :--- | :--- | :--- |
| **Septated T-Junction Waveguide Divider** | $8\text{--}10\text{ GHz}$ (X-band) | $|S_{11}| = -17\text{ to }-14\text{ dB}$ (sym.); $-32.0\text{ dB}$ at $8.95\text{ GHz}$ (offset) | Equal $-3.5\text{ dB}$ split (sym.); steered to Port 3 (asym.), $|E|_{\max} = 3.77\times 10^3\text{ V/m}$ |
| **Small Torus Loop Antenna** | $1\text{--}3\text{ GHz}$ | Parallel anti-resonance at $2.78\text{ GHz}$ ($\text{Re}(Z_{11}) \approx 17\text{ k}\Omega$) | Magnetic-dipole nulls at $\theta = 0^\circ, 180^\circ$; toroidal peaks at $\theta = \pm 90^\circ$ |
| **Conical Horn Antenna** | $8\text{--}10\text{ GHz}$ (X-band) | Broadband $|S_{11}|$ from $-21.2\text{ dB}$ ($8\text{ GHz}$) to $-34.0\text{ dB}$ ($10\text{ GHz}$) | Single-lobe directive beam, peak linear gain $10.22$ ($\approx 10.1\text{ dBi}$) |
