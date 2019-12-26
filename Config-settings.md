This page outlines the various settings in the `config.json` file.

# global
## basePath
This is the base URL path appended to the hostname before each of the endpoints.

## pageSizes
These values determine how many items each request to the Banner server will return. Multiple requests are paralleled to provide faster data retrieval.

### instructors
The number of instructors to return per request.

### classSearch
The number of class sections to return per request. `25` is the current default as to align with the maximum number of items writable to AWS DynamoDB tables in a `batchWrite` call.

### catalog
The number of catalog entries to retrieve per request.

# school
## host
The hostname to which the requests are sent to. Since the URL path scheme is consistent for all schools, only the host needs to vary with each school.