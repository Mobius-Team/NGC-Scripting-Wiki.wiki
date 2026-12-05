# [Constant](constants): [[integer]] CONTENT_TYPE_HTML = 1;
Sets the 'Content-Type' header of subsequent LSL HTTP server responses via [[llHTTPResponse]] to 'text/html'. Only valid for embedded browsers on content owned by the viewer; falls back to 'text/plain' otherwise.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `1` |
| Used with | [[llSetContentType]] |

## Caveats
* When using [[CONTENT_TYPE_HTML]], this setting will be ignored unless all of these conditions are met: 
   1. the web browser is the Second Life client
   1. the user (logged into the SL client viewing the page) is the owner of the object.
   1. the user (logged into the SL client viewing the page) is connected to the region the object is located in
  Obviously this is not compatible with group owned objects. One way around this limitation would be to [[temporarily attach|llAttachToAvatarTemp]] a repeated.

## See Also
### Functions
* [[llSetContentType]]
* [[llHTTPResponse]]
### Events
* [[http_request]]
* [[http_response]]
### Constants
* `CONTENT_TYPE_TEXT`
* `CONTENT_TYPE_XML`
* `CONTENT_TYPE_XHTML`
* `CONTENT_TYPE_ATOM`
* `CONTENT_TYPE_JSON`
* `CONTENT_TYPE_LLSD`
* `CONTENT_TYPE_FORM`
* `CONTENT_TYPE_RSS`
### Articles
* [LSL HTTP server](https://wiki.secondlife.com/wiki/LSL_HTTP_server)
* [HTML HUD Demo](https://wiki.secondlife.com/wiki/HTML_HUD_Demo)
