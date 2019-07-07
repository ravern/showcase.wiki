Documentation for the API.

## `POST /live`

Configures the current set of projects being displayed.

### Request

```json
{
	"title": "<project title contains given string>",
	"description": "<project description contains given string>",
	"tags": [
		"<project tags is a superset of given array>"
	],
	"course": [
		"<project course is within the given array>"
	]
}
```

_Note: If `all` is passed as a `tag`, the rest of the `tags` will be ignored, and all the projects will be fetched._

### Response

```json
{
	"message": "Success!"
}
```