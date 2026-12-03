# Single-Atom (Single-Atom-Site) Catalysis

- Date: 2026-12-03 23:08 (Asia/Shanghai)
- Field: Chemistry (catalysis, at the boundary of homogeneous and heterogeneous catalysis)
- Status: Open — formal statement, NOT proved

## Background

Single-atom catalysis (SAC; also called single-atom-site catalysis) disperses catalytic active centers onto isolated individual metal atoms, each acting as an independent active site. Such catalysts combine high atom utilization, well-defined active sites and good selectivity with the ease of separation and recovery of a heterogeneous catalyst, and are regarded as a bridge between homogeneous and heterogeneous catalysis.

Concept and milestones (based on public sources):

- Early origins: in the 1970s high-resolution transmission electron microscopy began to make individual atoms visible; in the 1990s studies synthesized highly dispersed metal/oxide species on mesoporous supports for catalysis; around 1992 the notion of a "single-atom site" was explicitly proposed.
- In 2011, the team of academician Zhang Tao proposed the concept of "single-atom catalysis" (see Nat. Chem. 2011; Acc. Chem. Res. 2013 reviews). Using a co-precipitation method they prepared a single-platinum-atom catalyst on iron oxide, Pt1/FeOx, and characterized its structure with atomic-resolution HAADF-STEM, X-ray absorption spectroscopy and DFT calculations, explaining its high activity and stability in CO oxidation.
- The team of academician Li Yadong further addressed controlled atomic-level dispersion, established the main synthetic-method toolkit for single-atom-site catalysts (public reports cite about 20 synthesis methods), and advanced applications in electrocatalysis, photocatalysis, thermal catalysis, enzyme-like catalysis and organic catalysis; he proposed the standardized term "single-atom-site catalysis."
- Recognition: according to public reports, Zhang Tao and Li Yadong received the 2024 Future Science Prize for work related to single-atom catalysis. As of this repository's creation, the direction has not yet received the Nobel Prize in Chemistry.
- Applications: public reports indicate related single-atom catalysts have entered pilot or industrial validation in automotive three-way catalysis, lubricant catalysis, alkene hydroformylation, methane reforming, Fischer-Tropsch synthesis, mercury-free PVC catalysis and waste-plastic depolymerization; electrocatalytic water splitting, oxygen reduction and selective oxidation are current research hotspots.

This direction is regarded as a high-impact candidate because it redefines catalytic active sites at the atomic scale, may substantially reduce noble-metal use, and offers a controllable "site toolkit" for rationally designing catalysts for specific reactions.

## Open Problem

Central question: can one rationally design a catalyst built from isolated, atomically dispersed metal active sites that simultaneously achieves the high atom utilization, well-defined active sites and selectivity of a single-site catalyst, together with the stability and separability of a heterogeneous catalyst, for a target reaction?

The formal open target is stated in Topic.lean:

    site(SA-Catalyst)  ->  activity + selectivity + stability + separability

Here SA-Catalyst is the single-atom catalyst; the left side is the isolated metal active site, and the right side lists the performance indicators expected to hold together. In this repository the proposition is only a sorry placeholder; no proof is given, and it has not been compiled or verified in the cloud runtime.

## Expected Contribution

- Elucidate at the atomic scale how metal-support interaction, coordination environment and electronic structure regulate catalytic activity and selectivity (structure-activity relationships).
- Reduce noble-metal consumption and provide more economical catalytic routes for energy saving, green chemistry and renewable-energy conversion.
- Offer high-selectivity catalyst design ideas for electrocatalysis (water splitting, oxygen reduction, CO2 reduction, etc.) and fine-chemical synthesis.
- Advance the methodology and characterization framework from nanoparticle catalysis toward atomically precise catalysis.

## Limitations and Risks

- Isolated metal atoms tend to migrate, aggregate or leach under high temperature, strong reducing or harsh reaction conditions; long-term stability and scalable preparation remain difficult.
- Contributions from single-atom sites versus nanoparticles and cluster sites in the same reaction are often hard to separate completely; quantitative interpretation of structure-activity relationships still relies on in situ characterization and theory.
- In some systems there is a trade-off among loading, active-site density and catalytic efficiency; high loading and high stability are hard to achieve together.
- This repository reviews a Nobel-track candidate; it does not predict a prize. The field involves multiple teams inside and outside China, and any eventual attribution and number of laureates cannot be judged here.
- Boundaries: the 2025 Nobel Prize in Chemistry was awarded for metal-organic frameworks (MOFs; Kitagawa, Robson, Yaghi); this topic focuses on single-atom active-site design and does not duplicate the MOF direction. The 2023 chemistry prize went to quantum dots and the 2024 prize to protein design and prediction; neither is covered here.

## References

1. Dalian Institute of Chemical Physics, CAS: Review article on single-atom catalysis for biomass conversion (including the 2011 origin of the single-atom catalysis concept attributed to Zhang Tao), 2026-11-26. http://www.dicp.ac.cn/xwdt/kyjz/202611/t20261125_8316494.html
2. National Party Media Public Platform: Academician Li Yadong on single-atom-site catalysis (concept origins, synthesis-method toolkit, 2024 Future Science Prize), 2026-11-20. https://www.hubpd.com/detail/index.html?contentId=5736313
3. University of Chinese Academy of Sciences: Zhang Tianran and Liu Xiangfeng team, catalytic-crystallization-confinement synthesis of oxide-nanocrystal-confined single-atom catalysts for efficient water oxidation, 2026-11-23. https://news.ucas.ac.cn/kydt/d16a26e306f848a0bdcfc23d163d26ad.htm
4. CAS: Three scientists awarded the 2025 Nobel Prize in Chemistry for metal-organic frameworks (boundary reference), 2025-10-08. https://www.cas.cn/kj/202510/t20251008_5084620.shtml

## Repository Structure

    doubao-nobel-single-atom-catalysis-skill/
    ├── README.md          # Chinese abstract (this file's Chinese counterpart)
    ├── README.en.md       # English abstract, aligned section by section with the Chinese
    ├── Topic.lean         # Lean 4 open-problem stub (sorry, not proved)
    ├── lakefile.toml      # Lake project config; lean_lib named NobelDaily
    ├── lean-toolchain     # Lean 4 toolchain version
    ├── .gitignore         # Ignore build artifacts
    └── CHANGELOG.md       # Changelog (bilingual)

## Honesty Boundary

- A likely prize is a topic-selection judgment based on public research heat, impact and existing milestones. It is **not a prize prediction**, and this repository does not claim original research conclusions or catalytic performance data.
- The cloud runtime does not install the Lean toolchain or Mathlib cache; **lake build is not guaranteed to pass**. The sorry in Topic.lean only marks an open goal and **does not represent a completed proof**.
- This repository does not write or store any access credentials; tokens and passwords must not appear in files or commit messages.

## License

The code and documentation in this repository are released under the Apache-2.0 license. See Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
