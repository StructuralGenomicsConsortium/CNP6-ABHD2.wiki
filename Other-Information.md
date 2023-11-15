## Is the literature mechanism correct?

As is described in [ABHD2 Background](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/wiki/ABHD2-Background), ABHD2 is thought to be  activated in the presence of progesterone, allowing it to catalyse the degradation of 2AG. This leads to sperm hyperactivation.

However, when DSF (described [here](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/wiki/Current-Assays#differential-scanning-fluorimetry-dsf)) was used to investigate interactions between ABHD2 (L33-E425) and progesterone, no significant shift in melting temperature was observed.  This indicates that there was no stabilization and thereby interaction between progesterone and ABHD2 (L33-E425). 

<img width="572" alt="image" src="https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/484afc02-34c1-4dfe-8f93-f86c34ac5450">

In the p-nitrophenyl octanoate (p-NPO) assay (described [here](https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/wiki/Current-Assays#activity-assays)), no effect on the enzymatic activity of ABHD2 was observed with progesterone present. This was trialled at two different concentrations of protein.

<img width="423" alt="image" src="https://github.com/StructuralGenomicsConsortium/CNP6-ABHD2/assets/112560282/a07b2343-5bdd-4820-9e45-c18ba70aa242">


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