# API Summary

## What is a REST API?
A REST API is a way for two programs to talk over HTTP. The client sends a request (like GET or POST) to a URL, and the server replies with data, usually in JSON format.

## HTTP Status Codes Observed
- **200 OK**: the request succeeded and the data was returned (seen for my GitHub profile).
- **404 Not Found**: the requested resource does not exist on the server (seen for a username that does not exist).

## jq Filter Used
`jq '{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}'`
- `{ ... }` builds a new JSON object from the input.
- `name:.name` takes the `name` field of the input and stores it under the key `name`.
- `repos:.public_repos`, `followers:.followers` and `joined:.created_at` do the same for the other three fields.
