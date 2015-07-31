# CalculateMassAccuracyRule
 

### class: curation.rules.spectra.ExactMassIsCorrectRule

This rule, is utilized to compute if the provided exact mass is actually correct or not.

The required argument is:

* requiredPrecessionInPPM

which defines that the exact mass + the adduct, need to be in the range of +/- the required position in ppm.

This rule need's to be run after the CalculateMassAccuracy Rule and will affect the scoring of your spectra.