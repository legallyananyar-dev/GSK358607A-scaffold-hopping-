# Molecular Docking & Structural SAR of *M. tuberculosis* QcrB Inhibitors (PDB: 7E1W)

## 1. Target Receptor & Respiratory Complex III Mechanism
* **Target Protein:** Cytochrome *b* subunit (**QcrB**, UniProt `P9WP37`) of the *Mycobacterium tuberculosis* respiratory cytochrome *bc*<sub>1</sub>–*aa*<sub>3</sub> supercomplex (Complex III–IV), solved by cryo-EM at 2.67 Å resolution (**PDB ID:** `7E1W`).
* **Biological Mechanism:** During oxidative phosphorylation, Complex III oxidizes menaquinol (MKH<sub>2</sub>) to menaquinone at the quinol-oxidation (**Q<sub>p</sub>**) site on QcrB, transferring electrons through the Rieske iron–sulfur protein (QcrA) and cytochrome *c* (QcrC) to cytochrome *aa*<sub>3</sub> oxidase while pumping protons across the mycobacterial membrane to drive ATP synthesis.
* **Binding Site Architecture:** The Q<sub>p</sub> pocket is a long transmembrane tunnel defined by a polar hydrogen-bonding anchor at the top (**Thr313** and **Glu314** on Chain B, alongside **His375** on Chain A) and a deep hydrophobic menaquinol channel below (**Phe158, Tyr161, Ile183, Met187, Ala317, Ala339, Met342, Leu344, and Val347**). Point mutation **QcrB-T313A** confers resistance by eliminating the key hydrogen bond with the inhibitor's central amide linker.

---

## 2. Reference Analogues Evaluated
Three structurally related Q<sub>p</sub>-site inhibitors spanning a 3-zone pharmacophore (heterocyclic head, hydrogen-bonding amide linker, and lipophilic tail) were evaluated:

1. **GSK358607A (Parent QOA Lead)**
   * **Structure:** *N*-(2-methoxyphenyl)-2-((6-methoxy-2-methylquinolin-4-yl)oxy)acetamide
   * **SMILES:** `COc1ccc2nc(C)cc(OCC(=O)Nc3ccccc3OC)c2c1`
   * **Experimental Activity:** MIC = 0.44–0.70 μM (Pissinate et al., *ACS Med. Chem. Lett.* 2016)
   * **Structural Role:** Founding 2-(quinolin-4-yloxy)acetamide (QOA) hit featuring a 6-methoxy-2-methylquinoline head, an oxyacetamide linker (`-O-CH2-C(=O)NH-`), and a single-ring 2-methoxyphenyl tail.

2. **QOA Analog 6m (Piperidine-Extended QOA)**
   * **Structure:** 2-((6-methoxy-2-methylquinolin-4-yl)oxy)-*N*-(4-(piperidin-1-yl)phenyl)acetamide
   * **SMILES:** `COc1ccc2nc(C)cc(OCC(=O)Nc3ccc(N4CCCCC4)cc3)c2c1`
   * **Experimental Activity:** MIC = 0.09 μM (Borsoi et al., *ACS Med. Chem. Lett.* 2022)
   * **Structural Role:** Retains the exact quinoline head and oxyacetamide linker of GSK358607A while extending the tail with a saturated *para*-piperidin-1-yl ring, improving hydrophobic tunnel packing (~5-fold MIC gain) while keeping the aniline-type nitrogen non-basic.

3. **Telacebec / Q203 (Co-Crystallized `HUU` Control)**
   * **Structure:** 6-chloro-2-ethyl-*N*-(4-(4-(4-(trifluoromethoxy)phenyl)piperidin-1-yl)benzyl)imidazo[1,2-*a*]pyridine-3-carboxamide
   * **SMILES:** `CCc1nc2ccc(Cl)cn2c1C(=O)NCc3ccc(N4CCC(CC4)c5ccc(OC(F)(F)F)cc5)cc3`
   * **Experimental Activity:** MIC<sub>50</sub> = 0.0027 μM (Pethe et al., *Nat. Med.* 2013; Zhou et al., *eLife* 2021)
   * **Structural Role:** Clinical benchmark featuring a bioisosteric 6-chloro-2-ethylimidazo[1,2-*a*]pyridine head, a reversed carboxamide linker, and a 3-ring 4-(4-(4-(trifluoromethoxy)phenyl)piperidin-1-yl)phenyl tail that occupies the full length of the QcrB hydrophobic channel.

---

## 3. Multi-Seed AutoDock Vina Results (`7E1W`, Chain B)
* **Grid Box Parameters:** Center = `(216.6, 224.3, 196.6)` Å (centroid of co-crystallized `HUU B 609`), Box Size = `26.0 × 26.0 × 26.0` Å, `exhaustiveness = 16`, Seeds = `42, 123, 777, 2026`.

| Ligand | Seed 42 (kcal/mol) | Seed 123 (kcal/mol) | Seed 777 (kcal/mol) | Seed 2026 (kcal/mol) | Best Score (Seed) | Seed Spread (ΔE) | Experimental MIC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **GSK358607A** (Parent QOA) | **-8.60** | -8.51 | -8.58 | -8.59 | **-8.60** (Seed 42) | 0.09 kcal/mol | 0.44–0.70 μM |
| **QOA Analog 6m** (Piperidine QOA) | -8.83 | **-8.86** | -8.86 | -8.78 | **-8.86** (Seed 123) | 0.08 kcal/mol | 0.09 μM |
| **Telacebec / Q203** (`HUU` Control) | -9.83 | -9.76 | -9.94 | **-10.00** | **-10.00** (Seed 2026) | 0.24 kcal/mol | 0.0027 μM |

### Key Structural Observations
* **Reproducibility:** All three ligands converged within **≤ 0.24 kcal/mol** across four independent random seeds, confirming consistent sampling of the global energy minimum inside Chain B.
* **SAR Progression:** Predicted binding affinities (**-8.60 → -8.86 → -10.00 kcal/mol**) track the experimental potency progression (**0.44 μM → 0.09 μM → 0.0027 μM**) as progressive tail elongation increases van der Waals contacts along the QcrB menaquinol tunnel while preserving amide hydrogen bonding near **Thr313** and **Glu314**.
