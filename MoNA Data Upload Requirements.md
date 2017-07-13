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

For example, a high quality spectral record such as [MassBank AU100601](http://mona.fiehnlab.ucdavis.edu/spectra/display/AU100601) in MSP format could look like:

```
Name: Sulfaclozine
Synonym: Sulfaclozine
Synonym: 4-amino-N-(6-chloropyrazin-2-yl)benzenesulfonamide
InChIKey: QKLPUVXBJHRFQZ-UHFFFAOYSA-N
MW: 284.01347420800005
Formula: C10H9ClN4O2S
PrecursorMZ: 285.0208
Accession: AU100601
Authors: Nikiforos Alygizakis, Anna Bletsou, Nikolaos Thomaidis, University of Athens
Exact Mass: 284.0135
Instrument: Bruker maXis Impact
Instrument Type: LC-ESI-QTOF
MS Level: MS2
Ionization: ESI
Fragmentation Mode: CID
Collision Energy: Ramp 21.1-31.6 eV
Resolution: 35000
Column: Acclaim RSLC C18 2.2um, 2.1x100mm, Thermo
Flow Gradient: 99/1 at 0-1 min, 61/39 at 3 min, 0.1/99.9 at 14-16 min, 99/1 at 16.1-20 min
Flow Rate: 200 uL/min at 0-3 min, 400 uL/min at 14 min, 480 uL/min at 16-19 min, 200 uL/min at 19.1-20 min
Retention Time: 4.6 min
Solvent a: water with 0.01% formic acid and 5mM ammonium formate
Solvent b: 90:10 methanol:water with 0.01% formic acid and 5mM ammonium formate
Precursor m/z: 285.0208
Precursor Type: [M+H]+
Ionization Mode: Positive
Num Peaks: 27
53.0389 0.594951
54.0333 0.566811
55.0178 0.522592
60.0552 0.542692
...
```

and as a [MassBank Record](http://www.massbank.jp/manuals/MassBankRecord_en.pdf):

```
ACCESSION: AU100601
RECORD_TITLE: Sulfaclozine; LC-ESI-QTOF; MS2; CE: 21.1-31.6 eV; R=35000; [M+H]+
DATE: 2015.07.05
AUTHORS: Nikiforos Alygizakis, Anna Bletsou, Nikolaos Thomaidis, University of Athens
LICENSE: CC BY
COPYRIGHT: Copyright (C) 2015 Department of Chemistry, University of Athens
PUBLICATION:
COMMENT: CONFIDENCE standard compound
COMMENT: INTERNAL_ID 1006
CH$NAME: Sulfaclozine
CH$NAME: 4-amino-N-(6-chloropyrazin-2-yl)benzenesulfonamide
CH$COMPOUND_CLASS: N/A; Environmental Standard
CH$FORMULA: C10H9ClN4O2S
CH$EXACT_MASS: 284.0135
CH$SMILES: c1cc(ccc1N)S(=O)(=O)Nc2cncc(n2)Cl
CH$IUPAC: InChI=1S/C10H9ClN4O2S/c11-9-5-13-6-10(14-9)15-18(16,17)8-3-1-7(12)2-4-8/h1-6H,12H2,(H,14,15)
CH$LINK: CAS 102-65-8
CH$LINK: PUBCHEM CID:66890
CH$LINK: INCHIKEY QKLPUVXBJHRFQZ-UHFFFAOYSA-N
CH$LINK: CHEMSPIDER 60252
AC$INSTRUMENT: Bruker maXis Impact
AC$INSTRUMENT_TYPE: LC-ESI-QTOF
AC$MASS_SPECTROMETRY: MS_TYPE MS2
AC$MASS_SPECTROMETRY: IONIZATION ESI
AC$MASS_SPECTROMETRY: ION_MODE POSITIVE
AC$MASS_SPECTROMETRY: FRAGMENTATION_MODE CID
AC$MASS_SPECTROMETRY: COLLISION_ENERGY Ramp 21.1-31.6 eV
AC$MASS_SPECTROMETRY: RESOLUTION 35000
AC$CHROMATOGRAPHY: COLUMN_NAME Acclaim RSLC C18 2.2um, 2.1x100mm, Thermo
AC$CHROMATOGRAPHY: FLOW_GRADIENT 99/1 at 0-1 min, 61/39 at 3 min, 0.1/99.9 at 14-16 min, 99/1 at 16.1-20 min
AC$CHROMATOGRAPHY: FLOW_RATE 200 uL/min at 0-3 min, 400 uL/min at 14 min, 480 uL/min at 16-19 min, 200 uL/min at 19.1-20 min
AC$CHROMATOGRAPHY: RETENTION_TIME 4.6 min
AC$CHROMATOGRAPHY: SOLVENT A water with 0.01% formic acid and 5mM ammonium formate
AC$CHROMATOGRAPHY: SOLVENT B 90:10 methanol:water with 0.01% formic acid and 5mM ammonium formate
MS$FOCUSED_ION: BASE_PEAK 285.0223
MS$FOCUSED_ION: PRECURSOR_M/Z 285.0208
MS$FOCUSED_ION: PRECURSOR_TYPE [M+H]+
MS$DATA_PROCESSING: RECALIBRATE identity on assigned fragments and MS1
MS$DATA_PROCESSING: REANALYZE Peaks with additional N2/O included
MS$DATA_PROCESSING: WHOLE RMassBank 1.8.1
PK$SPLASH: splash10-0a4i-1900000000-d2bc1c887f6f99ed0f74
PK$NUM_PEAK: 27
PK$PEAK: m/z int. rel.int.
  53.0389 592 5
  54.0333 564 5
  55.0178 520 5
  60.0552 540 5
  65.0382 3804 38
  ...
//
```