# MoNA Authentication

MoNA uses REST endpoints for all interaction and communication.  While REST is language and platform independant, the following examples utilize [cURL](https://curl.haxx.se/) and [jq](https://stedolan.github.io/jq/).

## Obtaining an Authentication Token ##

Using Bash, begin by defining variables for your MoNA credentials:

```bash
export MONA_EMAIL_ADDRESS=""
export MONA_PASSWORD=""
```

The username and password must be submitted as a JSON object to the MoNA server, which responds with a JSON object containing an authentication token.  The following command performs the login procedure and isolates this token:

```bash
TOKEN=$(curl -X POST -H "Content-Type: application/json" -d '{"emailAddress": "'"$MONA_EMAIL_ADDRESS"'", "password": "'"$MONA_PASSWORD"'"}' http://mona.fiehnlab.ucdavis.edu/rest/auth/login | jq -r '.token')
```

To use this authentication token in requests, simply add an Authorization header with name.  For example, to validate a token:

```bash
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" -d '{"token": "'"$TOKEN"'"}' http://mona.fiehnlab.ucdavis.edu/rest/auth/info
```

## Uploading Data ##

Now that we have an authentication token, we can upload a MoNA JSON file `mona-example.json` using:

```bash
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" --data-binary @mona-example.json http://mona.fiehnlab.ucdavis.edu/rest/spectra
```