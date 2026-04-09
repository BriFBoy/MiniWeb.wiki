The MiniWeb server is configured using a JSON configuration file named `config.json`.

## Configuration Options
| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `loglevel` | string | No | `"info"` | Logging verbosity level |
| `timeout` | number | No | `5` | Request timeout in seconds |
| `max_request_size` | number | No | `1048576` | Maximum request size in bytes |
| `port` | number | No | `8080` | TCP port to listen on |
| `root_file` | string | No | `"index.html"` | Default file to serve for directory requests |
| `thread_amount` | number | No | `20` | Number of worker threads |
| `content_path` | string | No | (current dir) | Root directory for serving files |
| `errors` | array | No | - | Custom error page mappings |
| `ignores` | array | No | `[]` | Files/directories to ignore |
## Example Configuration
```json
{
  "loglevel": "info",
  "timeout": 5,
  "max_request_size": 1048576,
  "port": 8080,
  "root_file": "index.html",
  "thread_amount": 20,
  "content_path": "./public",
  "errors": [
    {"404": "/.errors/404.html"},
    {"500": "/.errors/500.html"}
  ],
  "ignores": [
    ".env",
    "config.json",
    "*.bak"
  ]
}
```

### `loglevel`
Controls the verbosity of server logging. Valid values (in increasing order of verbosity):
- `fatal` - Only fatal errors that cause the server to crash
- `error` - Error conditions
- `warn` - Warnings and errors
- `info` - Informational messages, warnings, and errors
### `timeout`
Sets the maximum time (in seconds) the server will wait for a client to send data or accept data. If a request is not completed within this time, the connection is closed.
Default: `5` seconds
### `max_request_size`
Limits the size of incoming HTTP requests. This helps prevent denial-of-service attacks by rejecting excessively large requests.
Default: `1048576` bytes (1 MB)
### `port`
The TCP port number the server listens on for incoming connections.
Default: `8080`
### `root_file`
The default file to serve when a client requests a directory path (instead of a specific file). For example, if a client requests `/about/`, the server will serve `/about/index.html` if `root_file` is set to `"index.html"`.
Default: `"index.html"`
### `thread_amount`
The number of worker threads used to handle concurrent requests. More threads allow handling more simultaneous connections, but use more memory.
Default: `20`
### `content_path`
The root directory from which files are served. If not specified, the server uses the current working directory.
Example: `"content_path": "./public"`
### `errors`
An array of custom error pages. Each entry is an object where the key is the HTTP error code (e.g., `404`, `500`) and the value is the path to the HTML file to serve. The only error codes suported as of now is:
- `404` - File not found or ignored
- `405` - Unsupported HTTP method
- `413` - Request exceeds `max_request_size`
- `500` - Internal server error

Example:
```json
"errors": [
  {"404": "/errors/404.html"},
  {"500": "/errors/500.html"}
]
```
When these error codes occur, the server will serve the specified file instead of the default error response. The default response when no file is specified is to return a plain response without any body.
### `ignores`
An array of file patterns to ignore (not serve) when a client requests files. Useful when needing to hide sensitive files or preventing certain file types from being accessible.
```json
"ignores": [
  ".env",
  "config.json"
]
```
Files matching the corresponding path will be ignored. 
NOTE: you must use the hole path. It will not accept any wildcards like *.

