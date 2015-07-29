# CalculateMassAccuracyRule
 

### class: curation.rules.spectra.CalculateMassAccuracyRule

This rule, is utilized to compute the mass accuracy of a spectra in ppm. And it's based on the following formula

accuracy = abs(observedExactMassOfAdduct - theoreticalMassOfAdduct)/observedExactMassOfAdduct * 1000000

this rule will add a new meta data field to your spectra, with the observed accuracy and requires the following metadata in your spectrum:

* mz exact
* precursortype

It will also utilize the theoretical mass, of your provided biological compound.
