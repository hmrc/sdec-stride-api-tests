**This is the template README. Please update this with project specific content.**

# sdec-stride-api-tests

SDEC_STRIDE_API_TESTS

## Pre-requisites

### Services

Start Mongo Docker container as follows:

```bash
docker run --rm -d -p 27017:27017 --name mongo percona/percona-server-mongodb:6.0
```

Start `SDEC_STRIDE_API_TESTS` services as follows:

```bash
sm2 --start SDEC_STRIDE_API_TESTS
```

## Running the Bruno Collection Locally
Follow the steps below to import and execute the collection in your local environment:

* Check Out Branch: In your local Git repository, pull and switch to the branch where you intend to work or make updates.
* Launch Bruno: Open the Bruno desktop application.
* Open Collection: Click on Open Collection on the home screen.
* Select Directory: Navigate to your local repository directory and select the bruno folder.
* Select Environment: In the top-right corner, set the active environment to Local.
* Execute Requests: The collection is now loaded in your workspace and ready for execution.
* Syncing Updates: Any changes, additions, or updates made to requests within Bruno are automatically saved directly to the local repository files, ready to be committed to version control.

## License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
