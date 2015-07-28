# IsCleanSpectraRule
 

### class: curation.rules.spectra.IsCleanSpectraRule

This rule, is utilized to compute if a spectra is considered clean or dirty.

The basic approach is to calculate peaks, which are smaller than N% and ensure that we have not more than X% of total spectra.

Example:

if we have a total of 3 peaks, the max intensity it 1.0 and 2 peaks, have an intensity of 0.01, this spectra would be considered noisy. Based on the default value of 2% for N and 50% for X. 