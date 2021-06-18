We have provided a set of examples within the [repository](https://github.com/finbourne/lusid-sdk-python-preview/tree/master/sdk/tests/tutorials) that demonstrate how to call the LUSID API. The full tutorial series can be found at https://www.lusid.com/app/resources/tutorials.

## Running the Tutorials

The tutorials can be run as tests from within the [`sdk`](https://github.com/finbourne/lusid-sdk-csharp-preview/tree/master/sdk) folder. First set up your [API credentials](https://github.com/finbourne/lusid-sdk-python-preview/wiki/API-Credentials) (if using a `secrets.json` file place this in the `/sdk/tests` folder) and install the required dependencies via `pip`:

```
$ pip install -r requirements.txt
```


Run the tests with the following command:

Windows:

```
$ set PYTHONPATH=%PYTHONPATH%;%cd%;%cd%\tests
$ python -m unittest discover -v
```

macOS/linux:

```
$ PYTHONPATH=$(pwd):$(pwd)/tests:${PYTHONPATH} python -m unittest discover -v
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