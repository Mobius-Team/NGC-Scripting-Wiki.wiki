# [Function](functions): llSetContentType( [[key]] request_id, [[integer]] content_type );
Sets the 'Content-Type' header of subsequent HTTP server responses (via [[llHTTPResponse]]) for request_id using the specified content_type (a CONTENT_TYPE_* constant).

   * [[key]] **request_id** – Unique key identifying the incoming HTTP request.
   * [[integer]] **content_type** – CONTENT_TYPE_* constant representing the Internet media type to use.

## Caveats
* When using [CONTENT_TYPE_HTML](https://wiki.secondlife.com/wiki/CONTENT_TYPE_HTML), this setting will be ignored unless all of these conditions are met: 
   1. the web browser is the Second Life client
   1. the user (logged into the SL client viewing the page) is the owner of the object.
   1. the user (logged into the SL client viewing the page) is connected to the region the object is located in
  Obviously this is not compatible with group owned objects. One way around this limitation would be to [[temporarily attach|llAttachToAvatarTemp]] a repeater.

## Examples
### Example 1
```LSL
key url_request;

string HTML_BODY =
"<!DOCTYPE html>
<html>
<body>

<h1>My First Heading</h1>

<p>My first paragraph.</p>

</body>
</html>";

default
{
    state_entry()
    {
        url_request = llRequestURL();
    }

    http_request(key id, string method, string body)
    {
        key owner = llGetOwner();
        vector ownerSize = llGetAgentSize(owner);

        if (url_request == id)
        {
        //  if you're usually not resetting the query ID
        //  now is a good time to start!
            url_request = "";

            if (method == URL_REQUEST_GRANTED)
            {
                llOwnerSay("URL: " + body);

            //  if owner in sim
                if (ownerSize)//  != ZERO_VECTOR
                    llLoadURL(owner, "I got a new URL!", body);
            }

            else if (method == URL_REQUEST_DENIED)
                llOwnerSay("Something went wrong, no url:\n" + body);
        }

        else
        {
            llOwnerSay("request body:\n" + body);

        //  if owner in sim
            if (ownerSize)//  != ZERO_VECTOR
            {
                llSetContentType(id, CONTENT_TYPE_HTML);
                llHTTPResponse(id, 200, HTML_BODY);
            }
            else
            {
                llSetContentType(id, CONTENT_TYPE_TEXT);
                llHTTPResponse(id, 200, "OK");
            }
        }
    }
}
```

## Notes
* There is no way to set any other headers in an HTTP response.
* A workaround for displaying HTML to non-owners inworld can be found [here](https://wiki.secondlife.com/wiki/Teacup).

## See Also
### Functions
* [[llHTTPResponse]]
### Events
* [http_request](https://wiki.secondlife.com/wiki/http_request)
   * [http_response](https://wiki.secondlife.com/wiki/http_response)
### Articles
* [LSL HTTP server](https://wiki.secondlife.com/wiki/LSL_HTTP_server)
   * [HTML HUD Demo](https://wiki.secondlife.com/wiki/HTML_HUD_Demo)
