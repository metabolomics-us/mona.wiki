# Submitting data to MoNA utilizing the command line #

If you would like to submit data to the system, and your data is already in the official MoNa Record format, this is a quick tutorial how todo this.


## Using bash, to generate an authentification token ##


Using Bash, begin by defining variables for your MoNA credentials:

```bash
export MONA_USERNAME=""
export MONA_PASSWORD=""
```

The username and password must be submitted as a JSON string to the server, which responds with a JSON string containing user information and an authentication token.  The following line performs the login procedure and isolates this token:

```bash
export ACCESS_TOKEN=$(curl -s -X POST -H "Content-Type: application/json" -d '{"email": "'"$MONA_USERNAME"'", "password": "'"$MONA_PASSWORD"'"}' http://mona.fiehnlab.ucdavis.edu/rest/login | grep -Eow "[a-z0-9]*([a-z]+[0-9]+|[0-9]+[a-z]+)")
```

To use the authentication token, simply add an HTTP header field with name X-Auth-Token.  For instance, to log out:

```bash
curl -v -X POST -H "Content-Type: application/json" -H "X-Auth-Token: $ACCESS_TOKEN" http://mona.fiehnlab.ucdavis.edu/rest/logout
```

Note that there is no returned data from the server, but it returns a response code 200.

## Uploading the data ##

Now that you received your access token, you can submit your MoNA JSON file `mona-example.json` using:

```bash
curl -X POST -H 'Content-Type:application/json' -H 'Accept:application/json' -H "X-Auth-Token: $ACCESS_TOKEN" --data-binary @mona-example.json http://mona.fiehnlab.ucdavis.edu/rest/spectra/batch/save
```