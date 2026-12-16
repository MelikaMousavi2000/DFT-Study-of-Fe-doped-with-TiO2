# Initial Anatase TiO2 Structure and Geometry Optimization

## 1. Electron Configuration of Titanium

The atomic number of titanium (Ti) is 22.

Its complete electron configuration is:

**Ti:**

1s² 2s² 2p⁶ 3s² 3p⁶ 4s² 3d²

The abbreviated electron configuration is:

**Ti: [Ar] 3d² 4s²**

Therefore, titanium has four valence electrons in its outermost electronic configuration (3d² 4s²).

### Oxidation State of Titanium in TiO2

In titanium dioxide (TiO2), titanium exhibits an oxidation state of +4.

The formation of the Ti4+ ion can be represented as:

Ti → Ti⁴⁺ + 4e⁻

During ion formation, the two 4s electrons are removed first, followed by the two 3d electrons.

The electron configuration of Ti4+ is:

**Ti4+: [Ar] 3d⁰**

The complete electron configuration becomes:

1s² 2s² 2p⁶ 3s² 3p⁶

Therefore, the Ti4+ ion has an empty 3d subshell.

### Oxidation State of Oxygen and TiO2 Stoichiometry

Oxygen commonly exhibits an oxidation state of −2 in metal oxides.

For an electrically neutral TiO2 formula unit, the sum of oxidation states must equal zero:

(+4) + 2(−2) = 0

Therefore, one titanium atom combines with two oxygen atoms to satisfy charge neutrality.

The resulting chemical formula is:

**TiO2**

The stoichiometric atomic ratio is:

**Ti : O = 1 : 2**

---

## 2. Construction of the Initial Anatase TiO2 Structure

First, The initial crystal structure of anatase TiO₂ was obtained from the AFLOW crystallographic database and imported into BIOVIA Materials Studio 2024.
<img width="1920" height="1080" alt="Screenshot (2046)" src="https://github.com/user-attachments/assets/340a7758-9278-4e6d-af49-17e32792713c" />

The display style was changed to Ball and Stick to better visualize the atomic arrangement.
<img width="1920" height="1080" alt="Screenshot (2047)" src="https://github.com/user-attachments/assets/bf6fd03b-9c55-44a7-850a-a5e523f0ea2f" />

---

## 3. The Crystal Symmetry in Anatase TiO₂ 
Symmetry means that a structure remains unchanged after a specific operation, such as rotation, reflection or translation. In anatase TiO₂, titanium (Ti) and oxygen (O) atoms are arranged in a regular and repeating pattern. Crystal symmetry helps us understand how this atomic arrangement repeats and which operations leave the structure unchanged.

<img width="1920" height="1080" alt="symmery" src="https://github.com/user-attachments/assets/ac2be1e8-7532-4cec-9ac5-aee0aa01607a" />

### 1️⃣ Periodicity: 3D (Crystal)
The unit cell shown in Materials Studio represents a small repeating part of the crystal. By repeating this unit cell along the three lattice vectors (a, b, and c), a larger crystal can be constructed.

<img width="1312" height="1199" alt="Repeating Anatase TiO₂ Crystal Lattice" src="https://github.com/user-attachments/assets/6745e635-0389-4140-8760-975e93f4583e" />

### 2️⃣ Crystal System: Tetragonal
Anatase TiO₂ belongs to the tetragonal crystal system and for a conventional tetragonal unit cell:

a = b ≠ c

α = β = γ = 90°

<img width="1448" height="1086" alt="Anatase TiO₂ Tetragonal Unit Cell" src="https://github.com/user-attachments/assets/6afe40c2-7590-493e-9d75-5ec2ccd7641b" />

### 3️⃣ Space Group: I4₁/amd
A space group tells us which symmetry operations can be applied to atoms or groups of atoms to generate equivalent positions in a crystal. Each letter and number represents a specific symmetry element or lattice-centering characteristic of the crystal.

The letter I (From the word Innenzentriert) indicates a body-centered lattice, meaning that in addition to the lattice points at the corners of the unit cell, there is an equivalent lattice point at its center.

<img width="585" height="341" alt="images" src="https://github.com/user-attachments/assets/34b13603-e039-4b73-a466-c0ec93be518e" />

### 4️⃣ International Tables Number: 141
In crystallography, there are 230 different three-dimensional space groups and each space group has a unique identification number. For anatase TiO₂, the space group is I4₁/amd, and its international number is 141.

### 5️⃣ Origin Choice: Origin-2
The starting point is called the origin. In crystallography, atomic positions are described relative to a chosen origin. Origin-2  means that the second standard origin convention is being used for the selected space group.

### 6️⃣ Crystal Class: 4/mmm

4: Fourfold rotational symmetry
m: Mirror symmetry
4/mmm: A tetragonal point group containing rotational and mirror symmetries

### 7️⃣ Long Name: I 4₁/a 2/m 2/d

I: Body-centered lattice

4₁: Fourfold screw axis

a: Glide plane involving a translation along the a direction

2: Twofold rotational symmetry

m: Mirror plane

d: Diamond-glide plane

### 8️⃣ Schoenflies Name: D₄h¹⁹
The symbol D₄h describes the point-group symmetry, while the superscript 19 identifies the corresponding space group within this Schoenflies family.

### 9️⃣ Body-Centered Lattice Translations
In anatase TiO₂, shifting the entire atomic arrangement by (½, ½, ½) of the conventional lattice vectors produces an equivalent crystal arrangement. This additional translational symmetry explains why the conventional cell contains 12 atoms (4 Ti + 8 O), while the smaller primitive cell contains only 6 atoms (2 Ti + 4 O). Both represent the same crystal structure.

### 🔟 Number of Symmetry Operators: 32
Anatase TiO₂ has 32 symmetry operations associated with its space group I4₁/amd, including rotations, reflections, and combinations with translations. These operations allow us to identify equivalent atomic positions without defining every atom independently.

---

## Verification of Lattice Parameters of Anatase TiO₂
The lattice parameters of the imported anatase TiO₂ structure were examined in BIOVIA Materials Studio using the Rebuild Crystal → Lattice Parameters window.

<img width="1419" height="722" alt="Screenshot (2061)" src="https://github.com/user-attachments/assets/c16bc7ea-3e31-4759-a906-c700340c4960" />

The results satisfy the geometrical conditions of a conventional tetragonal unit cell:

a = b ≠ c

α = β = γ = 90°

The equal values of a and b describe a square basal plane, while c represents the longer third lattice direction.
These values are consistent with the expected conventional-cell geometry of anatase TiO₂ and will be used as reference values when evaluating the geometry-optimized structure.

---

## 🔬 Atomic Composition Verification
Counting Ti and O atoms helps verify the correct Ti:O = 1:2 ratio in anatase TiO₂ and ensures that our initial crystal structure is suitable for DFT calculations. It also helps us compare our model with published studies, select an appropriate supercell, and determine the Fe doping concentration for future calculations.

<img width="1920" height="1080" alt="Screenshot (2062)" src="https://github.com/user-attachments/assets/1a49e66a-f9cb-45e2-add4-53e79e3bf63d" />

The conventional unit cell contains 4 Ti and 8 O atoms, corresponding to the correct stoichiometric ratio of Ti:O = 1:2. This confirms that the atomic composition is consistent with anatase TiO₂ and provides a suitable starting structure for subsequent DFT calculations.


## 3. Geometry Optimization Using CASTEP

After constructing the initial anatase TiO2 structure, geometry optimization was performed using the CASTEP module in Materials Studio.

The initial atomic positions do not necessarily represent the most stable configuration of the crystal. This is because atomic arrangements are influenced by:
1. electrostatic attraction between nuclei and electrons
2. nucleus–nucleus repulsion
3. electron–electron repulsion
4. chemical bonding interactions.

Therefore, geometry optimization was performed to minimize the total energy, reduce residual atomic forces, and obtain a more stable atomic arrangement.

### 3.1. CASTEP Geometry Optimization Parameters

The following computational settings were selected:

| Parameter | Selected Setting |
|:---|:---|
| Task | Geometry Optimization |
| Quality | Fine |
| Exchange-Correlation Functional | GGA-PBE |
| Spin Polarization | Non-polarized |
| Metal | Disabled |
| DFT+U | Disabled |
| Spin-Orbit Coupling | Disabled |
| Total Charge | 0 |

and also for the geometry optimization of pristine anatase TiO₂, Full Cell Optimization was selected in CASTEP. This option allows CASTEP to adjust both the atomic positions and the unit-cell parameters (a, b, and c) to find a more energetically stable structure. The goal is to obtain optimized lattice parameters and compare them with the initial values and published reference data.

<img width="1920" height="1080" alt="Screenshot (2071)" src="https://github.com/user-attachments/assets/91ce0e8b-b630-42a6-9312-766fd41ea456" />

### Geometry Optimization Algorithm Settings

<img width="1920" height="1080" alt="Screenshot (2072)" src="https://github.com/user-attachments/assets/77301eee-6bc1-4d8f-9632-b4a278cd8edc" />

### Geometry Optimization Algorithm Settings

**Algorithm: LBFGS**

The LBFGS algorithm was selected to help CASTEP find a lower-energy structure. It uses the calculated atomic forces and information from previous steps to determine how the atoms and lattice parameters should change during optimization.

**Use Line Search: Enabled**

Line Search was enabled to help CASTEP choose an appropriate step size. This prevents unnecessarily large movements and helps the optimization proceed more smoothly toward a stable structure.

**Use Delocalized Internals: Disabled**

This option was disabled because our anatase TiO₂ structure can be optimized using the standard atomic coordinate representation. Delocalized internal coordinates provide an alternative way to describe structural changes using combinations of bond lengths and angles, but they are not necessary for our initial optimization.

**Damped MD: Inactive**

Damped Molecular Dynamics is another method for optimizing structures by gradually reducing simulated atomic motion. Since we selected LBFGS as our optimization algorithm, Damped MD was not used.

### Job control

We selected 4 out of 8 available CPU cores to balance calculation speed and computer resource usage. Using all 8 cores does not always make a calculation twice as fast because parallel processing requires communication between cores and may use more memory. For our initial 12-atom TiO₂ calculation, 4 cores provide a reasonable starting point.

<img width="1920" height="1080" alt="Screenshot (2082)" src="https://github.com/user-attachments/assets/346be502-8207-472f-b3c6-a65de1555d52" />

### 3.2. Geometry Optimization Convergence

<img width="1900" height="1028" alt="Screenshot (2099)" src="https://github.com/user-attachments/assets/13bb9dd5-3ed5-4793-984c-f60484623160" />

The CASTEP geometry optimization of pristine anatase TiO₂ converged at step 7, with all four criteria below their tolerances.

| Criterion | Final value (approx.) | Tolerance | Status |
|:---|:---:|:---:|:---:|
| Energy change (eV/atom) | 4.5 × 10⁻⁶ | 1 × 10⁻⁵ | ✅ |
| Max. force (eV/Å) | 0.0013 | 0.03 | ✅ |
| Max. stress (GPa) | 0.021 | 0.05 | ✅ |
| Max. displacement (Å) | 2.9 × 10⁻⁴ | 1 × 10⁻³ | ✅ |

The optimized structure is therefore suitable for lattice parameter analysis and subsequent DFT calculations.

## References

1. P. Hohenberg and W. Kohn, *Phys. Rev.* **136**, B864 (1964).
2. W. Kohn and L. J. Sham, *Phys. Rev.* **140**, A1133 (1965).
3. J. P. Perdew, K. Burke and M. Ernzerhof, *Phys. Rev. Lett.* **77**, 3865 (1996).
4. S. J. Clark et al., *Z. Kristallogr.* **220**, 567 (2005).
5. B. G. Pfrommer et al., *J. Comput. Phys.* **131**, 233 (1997).
6. R. H. Byrd, J. Nocedal and R. B. Schnabel, *Math. Program.* **63**, 129 (1994).

### 3.3. Total Energy During Geometry Optimization

The total energy decreased from approximately −4956.675 eV at step 1 to −4956.699 eV at step 7, a reduction of about 0.024 eV.

### 3.4. Optimized Structure
<img width="1891" height="1026" alt="Screenshot (2104)" src="https://github.com/user-attachments/assets/b1a7978c-17c9-4dc2-a343-278a8b720689" />

Geometry optimization completed successfully. CASTEP used the 6-atom primitive cell (2 Ti + 4 O); the values below are converted to the 12-atom conventional cell.

| Parameter | Initial | Optimized | Change |
|:---|:---:|:---:|:---:|
| a = b (Å) | 3.785 | 3.799 | +0.4% |
| c (Å) | 9.514 | 9.713 | +2.1% |
| Volume (Å³) | 136.30 | 140.16 | +2.8% |

- Ti–O bond lengths: 1.946 Å (equatorial, ×4) and 2.003 Å (apical, ×2)
- Plane-wave cut-off: 571.4 eV; k-point grid: 4 × 4 × 5

The slight overestimation of c is typical of the GGA-PBE functional.

<img width="1917" height="1030" alt="Screenshot (2103)" src="https://github.com/user-attachments/assets/b976d30c-1dbb-4a0f-bafb-7fffb007df03" />

Most of the reduction occurred in the first optimization step. The energy remained nearly constant from step 5 onward, which is consistent with the convergence plot and indicates that a stable (minimum-energy) structure was reached.

### 3.5. Primitive and Conventional Unit Cell Comparison

After geometry optimization, CASTEP produced an optimized anatase TiO₂ structure containing 6 atoms (2 Ti + 4 O), corresponding to the primitive unit cell.

<img width="1920" height="1080" alt="Screenshot (2105)" src="https://github.com/user-attachments/assets/a375303d-9aee-40f4-a3db-f6337b1fbbd3" />

<img width="1920" height="1080" alt="Screenshot (2106)" src="https://github.com/user-attachments/assets/c2627443-dc0b-4638-9687-2b15993ffca5" />

The initial structure contained 12 atoms (4 Ti + 8 O) and represented the conventional body-centered tetragonal unit cell. Therefore, the two structures have different cell representations but can describe the same crystal structure.

The optimized primitive cell has a volume of 70.0784 Å³, which is approximately half the optimized conventional cell volume (140.16 Å³). This agreement confirms the consistency between the two cell representations.

The lattice parameters of the optimized primitive cell are:

a = b = c = 5.54973 Å

α = β = 139.973°

γ = 57.8946°

Unlike the conventional tetragonal cell, the primitive cell has a non-orthogonal geometry. This difference is due to the use of different lattice vectors and does not necessarily indicate a change in the crystal structure.
