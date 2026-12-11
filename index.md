---
layout: single
title: Nanjing University - Cheminformatics and Modelling (19003220 / 083100D01) - Fall 2026
classes: wide
no_toc: true
show_title: false
header:
  overlay_image: /assets/banner.png
  overlay_filter: 0.15
  caption: "Nanjing University - Cheminformatics and Modelling - Fall 2026"
  alt: "Cheminformatics and Modelling"
---

This is a crash course in the computational tools of structure-based drug design: conformational analysis, protein-ligand docking, molecular dynamics, free energy methods, and electronic structure calculation. In an era where machine learning can predict almost any property you ask it to, understanding requires physics-based tools to validate predictions.

This is not a criticism of AI, but rather a necessity to shape your contribution as a researcher, as well as an understanding of the failure modes of both techniques. Machine learning and atomistic models fail in **different and uncorrelated ways**, and that is exactly what makes them useful together. A machine-learned model fails when a query falls outside its training distribution, and it fails silently — the prediction comes back with the same confidence either way. A force field fails when its parameters do not cover your chemistry. A docking score fails because it discards entropy and solvation. A tight-binding method fails where its approximations are known to break down. Those failures are things you can anticipate, and they are not the same failures the ML model is making.

So when a model hands you a ranked list of a thousand compounds, you do not have to choose between believing it and ignoring it. You can take the top of the list, put it through a method whose assumptions you understand, and see whether the ranking survives. Where the two agree, you have something worth spending money on. Where they disagree, you have learned something about at least one of them. Every method in this course is cheap compared to synthesis and assay, and that is the point: **the purpose of these tools is to tell you what is worth committing real resources to.**

Each week asks the same two questions of a new method: **what does it actually compute, and what did it throw away in order to be fast enough to run?**

## Levels of Theory

| Method | What it discards | What it buys you |
|---|---|---|
| Conformer generation | Everything but sterics and torsional strain | The geometry every other method assumes |
| Docking | Entropy, solvation, protein flexibility | Enrichment — not binding affinity |
| Molecular dynamics | Electrons; bond making and breaking | Dynamics, flexibility, explicit solvent |
| Free energy methods | Still no electrons | An actual ΔG, at real computational cost |
| Tight binding / DFT | Scale | Reactivity, covalent chemistry, metals |

---

# Turn in Your Homework
- [Upload Here](https://box.nju.edu.cn/u/d/c976fcfdddb84109a2b1/)
- **Format**: Student Number - Name - HW# .pdf / .ipynb
- **Example**: 12345678-Prof.Chris-HW1.pdf

---
## Course Schedule

### Class 1 - (Sep 18): Levels of Theory and the Minimum Toolkit
Molecular representations, RDKit, and chemical file formats — SMILES, SDF, PDB, protonation states, and what a "structure" actually is. Framing for the semester.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/aa8feb518b0a4572afc0/)
- **Homework**: [Assignment 1 - Working with Chemical Descriptors](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-1)
- **Required Reading**: Krenn et al. (Aspuru-Guzik group) "On Scientific Understanding with Artificial Intelligence"  
  [Nature.com link](https://www.nature.com/articles/s42254-022-00518-3)   
  [NJU Download](https://box.nju.edu.cn/f/4c4d5196ff014c36af15/)  

- **Suggested Reading**: Messeri and Crockett "Artificial intelligence and illusions of understanding in scientific research" 
  [Nature.com link](https://www.nature.com/articles/s41586-024-07146-0)   
  [NJU Download](https://box.nju.edu.cn/f/71f763a7a08046338a00/)  

### Class 2 - (Oct 9): Conformers and Force Fields
Where molecular geometry comes from. Conformer generation, torsional sampling, force field functional forms, and how many conformers is enough.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/c6dfe18f581141aaab9a/)
- **Homework**: [Assignment 2 - Generating and Evaluating Molecular Conformers](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-2)
- **Required Reading**: McNutt, Koes et al., “Conformer Generation for Structure-Based Drug Design: How Many and How Good?”
  [ACS link](https://pubs.acs.org/jcisd8/article/63/21/6598/987873/Conformer-Generation-for-Structure-Based-Drug)   
  [NJU Download](https://box.nju.edu.cn/f/aa1b7d57d4b64a8682a3/)  

### Class 3 - (Oct 16): Docking I — Scoring Functions
What a docking score is made of, term by term, and why it is not a binding affinity.
- **Slides**: [View Slides](https://box.nju.edu.cn/f/2303c3ac0ee946f99adf/)
- **Homework**: [Assignment 3 - Running a Docking Calculation and Validating Against the Crystal Structure](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-3)
- **Required Reading**: Lyu et al., “Ultra-large library docking for discovering new chemotypes”
  [Nature.com link](https://www.nature.com/articles/s41586-019-0917-9)   
  [NJU Download](https://box.nju.edu.cn/f/ef18d58eb863480aba0f/)  


### Class 4  - (Oct 23): Molecular Dynamics I — Fundamentals
Integrators, thermostats, periodic boundaries, and explicit solvation. 
- **Slides**: [View Slides](https://box.nju.edu.cn/f/9204d28a4337485ba2e5/)
- **Homework**: [Assignment 4 - Getting Started with Open MM](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-4)
- **Required Reading**: Braun et al., “Best Practices for Foundations in Molecular Simulations”
  [Journal link](https://livecomsjournal.org/index.php/livecoms/article/view/v1i1e5957)   
  [NJU Download](https://box.nju.edu.cn/f/f1396a371fcd4ea38a17/)  

- **Suggested Reading**: Lindorff-Larsen et al., "Systematic Validation of Protein Force Fields against Experimental Data" 
  [Journal link](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0032131)   
  [NJU Download](https://box.nju.edu.cn/f/981d27cec0824c85b1ca/)  

### Class 5 - (Oct 30): Docking II — Screening at Scale and Predicted Structures
Enrichment, library preparation, pose validation, and fragment-based approaches. Docking into predicted structures, and why a static prediction may not give you the right conformer.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/2058543065e642938408/)
- **Homework**: [Assignment 5 - Docking Screening](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-5)
- **Required Reading**: Bender et al., “A practical guide to large-scale docking” (pages 4799-4809, Introduction through “Next steps: selecting analogs”)
  [Nature.com link](https://www.nature.com/articles/s41596-021-00597-z)   
  [NJU Download](https://box.nju.edu.cn/f/680008e7c5954bbfba73/)  

### Class 6 - (Nov 13): Molecular Dynamics II — Running and Analyzing a System
Trajectory analysis, convergence, and what you can and cannot conclude from a simulation of a given length.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/0337933a55ce4409974f/)
- **Homework**: [Assignment 6 - Trajectory Analysis](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-6)
- **Required Reading**: Hollingsworth and Dror, “Molecular Dynamics Simulation for All”
  [Journal link](https://doi.org/10.1016/j.neuron.2018.08.011)   
  [NJU Download](https://box.nju.edu.cn/f/0720b1d2a32d469e84dd/)  

- **Suggested Reading**: Grossfield et al., “Best Practices for Quantification of Uncertainty and Sampling Quality in Molecular Simulations”
  [Journal link](https://livecomsjournal.org/index.php/livecoms/article/view/v1i1e5067)   
  [NJU Download](https://box.nju.edu.cn/f/a0b9bcd2f4d247eba888/)  

### Class 7 - (Nov 20): Free Energy Methods
MM/GBSA through FEP. Going from enrichment to ΔG.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/74f67c0e2e49451183c2/)
- **Homework**: [Assignment 7 - End-State MM/GBSA and Alchemical RBFE with OpenFE](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-7)
- **Required Reading**: Mey et al., “Best Practices for Alchemical Free Energy Calculations”
  [Journal link](https://livecomsjournal.org/index.php/livecoms/article/view/v2i1e18378)   
  [NJU Download](https://box.nju.edu.cn/f/ff82d2e591ba400195d2/)  

- **Suggested Reading**: York, “Modern Alchemical Free Energy Methods for Drug Discovery Explained”
  [ACS link](https://pubs.acs.org/doi/10.1021/acsphyschemau.3c00033)   
  [NJU Download](https://box.nju.edu.cn/f/d02c839a26594d68840c/)  

### Class 8 - (Nov 27): Electronic Structure, Tight Binding, and ML Potentials
GFN2-xTB and semi-empirical methods. When you need electrons, and how to model them.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/06bc2cc646684cbab98a/)
- **Homework**: [Assignment 8 - Basic Electronic Calculations](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-8)
- **Suggested Reading**: Dalton et al., “A Medicinal Chemistry Perspective on FDA-Approved Small Molecule Drugs with a Covalent Mechanism of Action”
  [ACS link](https://pubs.acs.org/doi/10.1021/acs.jmedchem.4c02661)   
  [NJU Download](https://box.nju.edu.cn/f/5750eb032ad94ef5bd24/)  

### Class 9 - (Dec 4): Reaction Paths and Transition States
Where classical methods structurally cannot go — bond making and breaking, warhead reactivity, reaction path scouting. Nudged elastic band and climbing-image NEB, confirming a saddle point by its single imaginary frequency, and cluster models and QM/MM for a reaction inside a protein.

- **Slides**: [View Slides](https://box.nju.edu.cn/f/46153e1c6f5e4783b74e/)
- **Homework**: [Assignment 9 - NEB Path for a Covalent Inhibitor](https://www.kaggle.com/code/chrisbutch/nju-cheminformatics-and-modelling-class-9)
- **Suggested Reading**: Dos Santos et al., “Assessment of Reversibility for Covalent Cysteine Protease Inhibitors Using Quantum Mechanics/Molecular Mechanics Free Energy Surfaces”
  [ACS link](https://pubs.acs.org/doi/10.1021/acs.jcim.2c00466)   
  [NJU Download](https://box.nju.edu.cn/f/5a33576289504d40b126/)

### Class 10 - (Dec 11): **Exam**
In class.

### Class 11 - (Dec 18): Project Work
Supervised development time.

### Class 12 - (Dec 25): **Project Presentations**

---

## Additional Resources:
- [Course Syllabus](https://box.nju.edu.cn/f/f136a0eaa23d45a79c10/)
- [Project Guidelines](https://box.nju.edu.cn/f/141c396eb52a4a19b10e/)
- [FAQ]({{ '/faq/' | relative_url }})
