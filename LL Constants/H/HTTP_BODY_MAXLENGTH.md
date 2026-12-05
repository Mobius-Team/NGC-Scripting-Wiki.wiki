# [Constant](constants): [[integer]] HTTP_BODY_MAXLENGTH = 2;
Sets the maximum (UTF-8 encoded) byte length of the HTTP response body. The maximum limit depends on the VM being used (Mono Max: 16384 bytes, LSO Max: 4096 bytes).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `2` |
| Used with | [[llHTTPRequest]] |

## Caveats
* \* Only applies to the [Outgoing](https://wiki.secondlife.com/wiki/Category:LSL_HTTP#Understanding_LSL_HTTP_Communications) HTTP pipeline (HTTP calls invoked by [[llHTTPRequest]],and responses from [[http_response]]).

## See Also
### Functions
* [[llHTTPRequest]]
