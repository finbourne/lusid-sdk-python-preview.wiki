We have provided a set of examples within the [repository](https://github.com/finbourne/lusid-sdk-python-preview/tree/master/sdk/tests/tutorials) that demonstrate how to call the LUSID API. The full tutorial series can be found at https://www.lusid.com/app/resources/tutorials.

## API Credentials

In order to make calls to the LUSID API you will need:
* Your LUSID API url
* A valid username and password (this can be either a LUSID personal or service account)
* A valid OpenID Connect bearer token
* Your LUSID OpenID Connect Client ID

All authenticated calls to the LUSID API require an OpenID Connect ID token which is issued from a your token issuer url. The details of these can be found on your LUSID portal under "Applications" within the "Identity and Access Management" section. 

[[iam-app.png]]

Once you have the required details, they can be supplied to the SDK as environment variables or via a file. The SDK will first check for the existence of the environment variables and if not found, will then check for `secrets.json` file.

### Environment Variables

The SDK configuration can be supplied by setting the following environment variables:

| Name |  Value |
| --- | --- |
| `FBN_LUSID_API_URL` | Your LUSID API url, this is the value for 'API Url' in your portal |
| `FBN_TOKEN_URL` | Okta endpoint to generate the authentication token, this is the value for 'Token Url' in your portal |
| `FBN_CLIENT_ID` | OpenID Connect Client ID, this is the value for 'Client Id' in your portal |
| `FBN_CLIENT_SECRET` | OpenID Connect Client Secret, this is the value for 'Secret' in your portal |
| `FBN_USERNAME` | The username of the account being used for accessing the API |
| `FBN_PASSWORD` | The password of the account being used for accessing the API |
| `FBN_APP_NAME` | An optional identifier for your application |

### Configuration File

To supply the SDK configuration via a file, create a `secrets.json` in the `tests` folder with the structure below and populated with the appropriate values.

``` json
{
  "api" : {
    "apiUrl": "",
    "tokenUrl": "",
    "clientId": "",
    "clientSecret": "",
    "username": "",
    "password": "",
    "applicationName": ""    
  }
}
```

| Key | Description |
| --- | --- |
| `apiUrl` | Your LUSID API url, this is the value for 'API Url' in your portal |
| `tokenUrl` | Okta endpoint to generate the authentication token, this is the value for 'Token Url' in your portal |
| `clientId` | OpenID Connect Client ID, this is the value for 'Client Id' in your portal |
| `clientSecret` | OpenID Connect Client Secret, this is the value for 'Secret' in your portal |
| `username` | The username of the account being used for accessing the API |
| `password` | The password of the account being used for accessing the API |
| `applicationName` | An optional identifier for your application |

## Running the Tutorials

Run the tutorials with the following command from within the [`sdk`](https://github.com/finbourne/lusid-sdk-csharp-preview/tree/master/sdk) folder :

```bash
$ python -m unittest discover -v
```

### Docker
The tutorials can also be run using `docker`. Build and run the container using `docker-compose`

```
$ docker-compose up --build && docker-compose rm -f
```

Alernatively run using `docker` commands

Build the container
```
$ docker build -t finbourne/lusid-sdk-python-preview-test .
```

Run the tests
```
$ docker run --rm -it --name lusid-sdk-python-preview-test -v `pwd`:/usr/src finbourne/lusid-sdk-python-preview-test
```

