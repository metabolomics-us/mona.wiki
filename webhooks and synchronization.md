# Webhooks #

MoNa supports the usage of custom webhooks, which are used for synchronization of it's content with other third party repositories or associated MoNa installations.

To register a webhook, you have to utilize the REST api at this point in time.

## Register ##

## Unregister ##

# Master/Slave synchronization #

MoNa allow to synchronize all it's slaves to the main master, utilizing it's web-hooks or alternatively utilizing the pull endpoint.

## Webhooks ##

please register your publicly reachable server on the main server as a web hooks. You will now receive all future updates automatically. 

Currently we support the following events:

* add - registers a new spectrum in your system
* delete - notifies you that this spectrum was deleted from the main system and deletes it from your system
* update - notifies you that a spectrum was update and updates it in your system

Since you most likely are synchronizing against an existing server, you might want to have all the initial data. You can easily get these, using the build in pull system from MoNa

## Pull endpoint ##

Using the pull endpoint, permits you to download all spectra, which are registered in your remote master. If you like, you can limit these data, with a query, if you only want to populate your database from a subset