# Repository View
 #
Currently MoNa is providing you with 2 different interfaces to access it's content. The main interface, is the REST API utilizing the query language.

If you rather just have a complete mirror of the database content, you can instead utilize the repository view. This view is automatically updated, every time a spectra get's scored, validated or imported. But otherwise it's a static view of the data and has so no query time associated with it.

## Accessing the view ##

Currently you can access this view at http://mona.fiehnlab.ucdavis.edu/repository/ and the easiest way to get the content, would be to utilize the *nix tool wget.

## Keeping up to date ##

After you initially synchronized the repository view, the next step is to stay synchronized with it. This can be done utilizing webhooks.

These webhooks basically notifiy you everytime, a spectra has been:

1. imported
2. curated
3. scored

