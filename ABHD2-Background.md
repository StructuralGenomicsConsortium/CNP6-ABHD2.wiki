## Background

The α/β Hydrolase Domain 2 – ABHD2 – is part of the a/b Hydrolase Domain (ABHD) family, an in most parts poorly characterized group of hydrolases suggested to be involved in lipid metabolism, regulation, and signaling.[1](https://doi.org/10.1016/j.bbalip.2013.01.002) Most of the 23 family members are predicted to have an active site consisting of a catalytic triad Ser-Asp-His. ABHD2 is a 48 kDa extracellular protein anchored to the plasma membrane via a single transmembrane helix.

Although found in multiple tissues, ABHD2 has been shown to play an essential part in sperm hyperactivation – the process that kicks the motility of a sperm into overdrive. The sperm faces several obstacles on its way to the oocyte, some of which can be overcome by this increase in motility, including viscoelastic luminal fluids, invasion of a cluster of cells around the oocyte – the cumulus oophorus – and eventually the zona pellucida, a layer of glycoproteins surrounding the oocyte.[2](https://doi.org/10.1007/s10815-019-01679-4) This hyperactivation is initiated by an influx of Ca2+ ions through the sperm-specific Ca2+-channel CatSper, located at the flagellum of the sperm. CatSper is inhibited by 2-arachidonoyl glycerol (2AG), an endocannabinoid of which substantial amounts are present in the sperm membrane. The degradation of 2AG necessary for hyperactivation is catalyzed by ABHD2, which is also located in the sperm flagellum. However, ABHD2 is in turn only activated in the presence of progesterone, which is secreted by cumulus cells.[2](https://doi.org/10.1007/s10815-019-01679-4)[3](https://doi.org/10.1126/science.aad6887) Inhibition of ABHD2’s hydrolase activity would therefore prevent opening of CatSper and subsequently hyperactivation of the sperm. In this context, testosterone, and the plant triterpenoids pristimerin and lupeol have been shown to avert sperm hyperactivation in the presence of progesterone, which might be promising starting points to identify chemical probes as well as drug candidates that inhibit ABHD2.[4](https://doi.org/10.1073/pnas.1700367114)

![image](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/681bc40d-6588-4ce8-926c-97d8a7628fb8)

## Subcellular Localisation

Based on results from Genscript, which showed no secretion of the protein but only high molecular-weight aggregates under oxidative conditions, as well as the lack of disulfide bonds in the structure prediction by AlphaFold and behavior of the protein in buffer (stable in the presence of reducing agent), the extracellular localization of ABHD2 was put into question.

At SGC Frankfurt and SGC Toronto, this was investigated by transient transfection of HEK293T and U2OS cells with different full-length constructs of ABHD2, one carrying either a C-terminal MYC- or FLAG-tag, that was subsequently detected by immunofluorescence, after permeabilizing the cells. The second construct carried a C-terminal eGFP for detection of eGFP-fluorescence without immunostaining.

Both immune- and eGFP-fluorescence were only detected in the cytosol, while no fluorescence was observed at the membrane, indicating no membrane-localization of ABHD2 for the transfected cells.

![image](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/48dcf0ff-fffb-45dc-a6ce-dad1270077fa)

## Structure

For a complete TEP as well as SAR to develop a more potent and specific inhibitor for ABHD2, a structure of the protein bound or unbound to a small compound is needed. For this, several buffer screens were tested for a construct carrying an N-terminal His-FLAG tag for ABHD2(L33-E425) with or without CBK600192. Several conditions yielded cubic crystals that contained protein according to UV imaging, however none of these crystals diffracted.

![FIGURE_8-1024x888](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/d8f6b1bf-8454-40ee-8c9d-d612a99b85a8)


Because crystallization of ABHD2 turned out to be challenging, hydrogen-deuterium exchange mass spectrometry (HDXMS) was done in Derek Wilson’s lab at York university to get an initial idea of compound interaction. For this, the protein is incubated with an excess of compound before placed in D2O, proteolytic digestion, and analysis of the peptides by MS, which is then compared to a control without compound. Interaction with a small molecule and/or accompanying structural rearrangements will lead to changes in exchange between amide protons or other polar protons and deuterons of the solvent because of the formation of new hydrogen bonds. These changes in exchange and subsequently mass can be detected and localized by proteolytic digestion and following MS.

For CBK600192 (described in [Urea Compounds](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/wiki/Urea-Compounds)), changes in exchange were observed for helices X and Y, which are directly next to the active site, suggesting binding of the inhibitory compound to that region. Still, for effective SAR, a better resolution of the binding site (i.e., crystal structure) is needed.

![image](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/f660b97b-a728-42a3-a85c-838fbce0f1f2)

## Antibodies

At SGC-Montreal currently commercially available antibodies against ABHD2 were tested with lysates from RKO, U-87, and OCUM-1 cell. ABHD2 expression was verified before via RNA sequencing. From these antibodies, none resulted to be specific, producing multiple bands on Western blots, while the most dominant band detected by 14039-1-AP from proteintech correlates to the molecular weight of ABHD2.

In the meantime, ThermoFisher Scientific was contracted to produce specific antibody against ABHD2, based on the recombinantly purified ABHD2 (L33-E425) construct, which is still ongoing.

![image](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/8736edf1-60f5-4306-a5c1-41dc6fe74aae)

References:
1. Biochimica et Biophysica Acta – Molecular and Cell Biology of Lipids, 2013, 1831, 792–802, [doi: 10.1016/j.bbalip.2013.01.002](https://doi.org/10.1016/j.bbalip.2013.01.002)
2. Journal of Assisted Reproduction and Genetics, 2020, 37, 243–256 [doi: 10.1007/s10815-019-01679-4](https://doi.org/10.1007/s10815-019-01679-4)
3. Science, 2016, 352, 555–559 [doi: 10.1126/science.aad688](https://doi.org/10.1126/science.aad6887)
4. Proc Natl Acad Sci USA, 2017, 114, 5743–5748 [doi: 10.1073/pnas.170036711](https://doi.org/10.1073/pnas.1700367114)
5. Protein Expression and Purification, 2008, 58, 210–221 [doi: 10.1016/j.pep.2007.11.008](https://doi.org/10.1016/j.pep.2007.11.008)
6. Nature Methods, 2008, 5, 135-146 [doi: 10.1038/nmeth.f.202](https://doi.org/10.1038/nmeth.f.202)
7. Structural Genomics. Methods in Molecular Biology, vol 1091, 55–72 [doi:10.1007/978-1-62703-691-7_4](https://doi.org/10.1007/978-1-62703-691-7_4)
8. Biochemistry, 2020, 59, 183–196 [doi: 10.1021/acs.biochem.9b00703](https://doi.org/10.1021/acs.biochem.9b00703)
9. Nature Communications, 2020, 11, 4046 [doi: 10.1038/s41467-020-17862-6](https://doi.org/10.1038/s41467-020-17862-6)
10. Biosci Rep, 2016, 36, e00358. [doi: 10.1042/BSR20160033](https://doi.org/10.1042/bsr20160033)
11. Nature Chemical Biology, 2015, 11, 536–541 [doi: 10.1038/nchembio.1867](https://doi.org/10.1038/nchembio.1867)