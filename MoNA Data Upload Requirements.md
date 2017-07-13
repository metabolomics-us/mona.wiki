# MoNA Data Upload Requirements #

MoNA is a mass spectral library and strives to provide only high quality spectral records.  

In order to upload a spectral record to MoNA, the minimum requirements include a processed mass spectrum and a corresponding structure.  This structure can be represented as MOL data, an InChI code, a SMILES code, or an InChIKey.  MoNA uses this structure information to calculate useful compound properties as well as to validate the mass spectrum and provided metadata.

Although there are few minimum requirements, a record without any details of the instrumentation used, chromatography or acquisition methods cannot be queried or categorized.

We recommend including the following information whenever relevant:

* Instrument make/model
* Column information
* Source introduction/chromatography
* Polarity/ionization mode
* Ionization energy/collision energy
* MS level/type
* Precursor m/z and type
* Derivatization type
* Authors and contributors