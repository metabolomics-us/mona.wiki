# CalculateMassAccuracyRule
 

### class: curation.rules.spectra.CalculateMassAccuracyRule

This rule, is utilized to compute the mass accuracy of a spectra in ppm. And it's based on the following formula

accuracy = abs(observedExactMassOfAdduct - theoreticalMassOfAdduct)/observedExactMassOfAdduct * 1000000

this rule will add a the following metadata fields to your spectrum:

* mass error in milli Dalton
* mass accuracy in ppm

It requires the following metadata in your spectrum:

* mz exact
* precursortype

as well as the biological compound.

Utilizing the biological compound, we will calculate the theoretical mass of the provided adduct.