# API Credentials

All authenticated calls to the LUSID API require an OpenID Connect ID token which is issued from a your token issuer url. The details of these can be found on your LUSID portal under "Applications" within the "Identity and Access Management" section. 

[[iam-app.png]]

The API details can be supplied to the SDK as environment variables or via a file. If provided, the SDK will first check for a `secrets.json` file filling in any gaps via environment variables.

## Configuration File

To supply the SDK configuration via a file, create a `secrets.json` with the structure below and populated with the appropriate values.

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

The path to the `secrets.json` file is passed to an instance of [`ApiClientFactory()`](https://github.com/finbourne/lusid-sdk-python-preview/blob/master/sdk/lusid/utilities/api_client_factory.py) which returns a configured LUSID API factory. For examples on how to do this refer to the [tutorials](https://github.com/finbourne/lusid-sdk-python-preview/tree/master/sdk/tests/tutorials).

## Environment Variables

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


# Using a Proxy

If you use a proxy you can supply the proxy details. These are optional and only needed if you use a proxy. You can also specify a certificate to use to verify the SSL connection, this is required if your proxy re-signs traffic. Let us imagine in this case that we have the following proxy details:

- Proxy Address "https://www.myproxy.com:8888"
- Proxy Username "proxy_example_user"
- Proxy Password "proxy_example_pass"
- Certificate File "/path/to/your/certificate.pem"

You can supply these details via:

## Configuration File

``` json
{
  "api" : {
    "apiUrl": "",
    "tokenUrl": "",
    "clientId": "",
    "clientSecret": "",
    "username": "",
    "password": "",
    "applicationName": "",
    "clientCertificate": "/path/to/your/certificate.pem"    
  },
  "proxy": {
    "address": "https://www.myproxy.com:8888",
    "username": "proxy_example_user",
    "password": "proxy_example_pass"
  }
}
```

## Environment Variables

| Name |  Value |
| --- | --- |
| `FBN_PROXY_ADDRESS` | e.g. https://www.myproxy.com:8888 |
| `FBN_PROXY_USERNAME` | e.g. proxy_example_user |
| `FBN_PROXY_PASSWORD` | e.g. proxy_example_pass |
| `FBN_CLIENT_CERTIFICATE` | e.g. /path/to/your/certificate.pem |

## Directly to the ApiClientFactory

```python
from lusid.utilities import ApiClientFactory

api_factory = ApiClientFactory(
  certificate_filename="/path/to/your/certificate.pem",
  proxy_url="https://www.myproxy.com:8888",
  proxy_username="proxy_example_user",
  proxy_password="proxy_example_pass",
)
```

The proxy and certificate details will be used in all LUSID requests as well as authentication requests to Okta to generate an access token for LUSID.