# [Constant](constants): [[integer]] HTTP_EXTENDED_ERROR = 9;
If set to [[TRUE]], [[llHTTPRequest]] always returns a key. If an error occurs during the request, detailed error information (delivered in an RFC 7807 JSON block) is reported through the [[http_response]] event using that key.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `9` |
| Used with | [[llHTTPRequest]] |

## See Also
### Functions
* [[llHTTPRequest]]
