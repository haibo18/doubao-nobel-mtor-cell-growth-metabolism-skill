# mTOR (mechanistic target of rapamycin): a central signal integrator of cell growth and metabolism

- Date: 2026-12-07 14:08 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

mTOR (mechanistic/mammalian target of rapamycin) is a serine/threonine protein kinase of the PIKK family that acts as a central signal integrator of cell growth, proliferation and anabolism.

- Discovery in yeast: Michael N. Hall (Biozentrum, University of Basel) ran a genetic screen for rapamycin-resistant mutants in Saccharomyces cerevisiae and cloned two related genes, TOR1 and TOR2, in 1991 (Science 253:905–909, 1991); he later characterized the two multisubunit complexes TORC1 and TORC2.
- Mammalian orthologue: in 1994 three groups independently identified a large kinase homologous to yeast TOR by affinity purification of the FKBP12–rapamycin complex — Stuart Schreiber (Nature 369:756–758, 1994), David M. Sabatini and Solomon H. Snyder (Cell 78:35–43, 1994, named RAFT1), and Robert Abraham (J. Biol. Chem., 1994); Vivian Berthia and colleagues reported an independent account (PNAS 91:12574, 1994).
- Two complexes: mTOR is the catalytic subunit of mTORC1 and mTORC2. mTORC1 core components are mTOR, Raptor and mLST8 (Raptor was identified by Sabatini and colleagues in 2002); mTORC2 contains mTOR, mLST8 and Rictor and is insensitive to acute rapamycin treatment.
- Signal integration and downstream: upstream pathways include PI3K–AKT, TSC1/TSC2, AMPK and p53, sensing amino acids, glucose, growth factors/hormones, oxygen and energy status; downstream, S6K1 and 4E-BP1/eIF4E control protein synthesis, while the pathway also participates in lipid and nucleotide synthesis, mitochondrial metabolism and biogenesis, and autophagy; mTORC2 contributes to cell survival and AKT Ser473 phosphorylation.
- Disease and translation: pathway dysregulation is linked to cancer, obesity/type 2 diabetes, cardiovascular disease and aging; rapamycin (sirolimus/Rapamune) is used as an immunosuppressant to prevent rejection after organ transplantation; among rapamycin analogues (rapalogs), temsirolimus was approved by the FDA in 2007 for advanced renal cell carcinoma, and everolimus is used in breast cancer, pancreatic neuroendocrine tumors, lung cancer and subependymal giant cell astrocytoma.
- Existing recognition: Hall received the 2014 Breakthrough Prize in Life Sciences, the 2015 Canada Gairdner International Award, the 2017 Albert Lasker Basic Medical Research Award, the 2024 Balzan Prize for Biological Mechanisms of Aging, and the 2009 Louis-Jeantet Prize for Medicine. As of this repository, Hall and the related researchers have not yet received a Nobel Prize.

## Proposition

The core open problem is how, at the molecular and systems level, mTORC1/mTORC2 integrate multiple upstream nutrient, energy and growth signals into a coherent anabolic/catabolic output, and how selective, controllable intervention on the two complexes can be achieved in disease.

In plain language: given the intracellular amino-acid, energy, oxygen and growth-factor state, how should mTOR pathway activation strength be quantified and mapped to downstream protein/lipid/nucleotide synthesis rates, autophagy level and cell proliferation outcome? The field has many qualitative and semi-quantitative models, but a complete, predictive quantitative regulatory network has not yet been established.

## Expected Contribution

- Basic science: clarify how cells convert environmental and internal nutrient status into growth decisions, and understand the balance between anabolism and catabolism.
- Translation: provide more precise targets and combination-therapy ideas for cancer, metabolic disease, cardiovascular protection and aging-related intervention; help separate the functional contributions of mTORC1 and mTORC2, and guide next-generation selective inhibitor design.

## Limits and Risks

- This repository selects the topic based on public research heat, milestone evidence and existing authoritative awards; it is a candidate-direction survey, not a prediction of any prize, and does not represent original research results.
- The pathway was assembled over a long period by many teams and institutions: yeast TOR, mammalian mTOR cloning and complex-component identification were carried out by different groups, so attribution involves multiple authors and teams.
- Clinical translation remains limited: current rapalogs mostly stabilize disease rather than produce regression, and resistance and feedback reactivation occur; human evidence for mTOR inhibition in cardiovascular protection and anti-aging is still insufficient.
- There is a downstream link to the 2016 Nobel Prize topic of autophagy (mTORC1 inhibition up-regulates autophagy), but this topic focuses on growth and metabolic control and does not claim joint recognition with the autophagy mechanism.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; a passing lake build is not guaranteed. The sorry in Topic.lean marks an open goal only and does not represent a completed proof.

## References

- Lasker Foundation, 2017 Albert Lasker Basic Medical Research Award: Nutrient-activated TOR proteins that regulate cell growth. https://laskerfoundation.org/winners/nutrient-activated-tor-proteins-that-regulate-cell-growth/
- National Academy of Sciences, Michael N. Hall biosketch (2014 Breakthrough Prize, 2015 Gairdner, 2017 Lasker, awards list). https://www.nasonline.org/directory-entry/michael-n-hall-bqtqff/
- PNAS, Profile of Michael N. Hall, 2017 Lasker Awardee: Target of rapamycin, cell growth, and translational control. https://www.pnas.org/doi/10.1073/pnas.1716203114
- Cell, mTOR Signaling in Growth, Metabolism, and Disease (2017). https://www.cell.com/cell/fulltext/S0092-8674(17)30182-4
- Nature Reviews Molecular Cell Biology, mTOR at the nexus of nutrition, growth, ageing and disease (2019). https://www.nature.com/articles/s41580-019-0199-y.pdf
- PNAS, Profile of David M. Sabatini: discovery of mTOR and the mTORC1/mTORC2 complexes. https://www.pnas.org/doi/10.1073/pnas.1721196115
- Oncogene / PMC, mTORC1 and mTORC2 in cancer and the tumor microenvironment (clinical rapalogs and approvals). https://pmc.ncbi.nlm.nih.gov/articles/PMC5393956/

## Repository Structure

- README.md: Chinese summary (this repository's Chinese file)
- README.en.md: English version aligned section by section with the Chinese file
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily)
- lakefile.toml: Lean project configuration; default target and library name NobelDaily
- lean-toolchain: Lean 4 toolchain version
- .gitignore: ignores build artifacts and manifest files
- CHANGELOG.md: version changelog (bilingual)

## License

The content of this repository is licensed under Apache-2.0; cited external literature and copyright remain with their original authors/publishers.
