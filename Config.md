This documents describes how to configure the Webpage using the config.json file located under `config/config.json`

- [1. General](#1-general)
- [2. Fields](#2-fields)
  - [2.1. apiUrl/sseUrl](#21-apiurlsseurl)
- [3. Example](#3-example)

## 1. General
The Config file is a json file containing an array of elements each describing a different data provider.

## 2. Fields
| name       | value    | description                               |
| ---------- | -------- | ----------------------------------------- |
| name       | `string` | name of the data provider                 |
| restUrl    | `string` | parametrized url to the rest api          |
| sseUrl     | `string` | parametrized url to the sse api           |
| apiVersion | `int`    | revision of the api the server implements |

Every data provider must contain all the above mentioned fields.

### 2.1. apiUrl/sseUrl
Both the `apiUrl` and the `sseUrl` element must meet the following requirements:
- They must contain a single placeholder `%s`, that gets replaced with the different keywords (e. g. competition) described in the Api documentation.
- They must end in way that allows appending of parameters (in form of a string) to the url, without any leading characters (e. g. ?, &), without voiding the urls validity. In other words, the `apiUrl` or `sseUrl` element must end with `?` (e. g. `http://localhost/%s?`) or `&` (e. g. `http://localhost/api?xyz=%s&`) so the parameter string (e. g. `y=1&z=3`) can be added directly to the string, with the result (e. g. `http://localhost/%s?b=1&c=3` or `http://localhost/api?xyz=%s&y=1&z=3`) still being a valid url.

The parameter `kwd` is reserved for passing keywords to the server, and therefore should be used whenever possible. If you're using `%s` in context of a parameter (not calling it `kwd`, strongly discouraged), be aware of not interfering with other Api parameter names.

## 3. Example
```json
[
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api/rest?kwd=%s&", // recommended
    "sseUrl": "http://Localhost/api/sse?kwd=%s&",
    "apiVersion": 1
  },
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api/rest?kcat=%s&", // works but is discouraged
    "sseUrl": "http://Localhost/api/sse?kcat=%s&",
    "apiVersion": 1
  },
  {
    "name": "Testing provider",
    "apiUrl": "http://Localhost/api/rest/%s?",
    "sseUrl": "http://Localhost/api/sse/%s?",
    "apiVersion": 1
  }
]
```