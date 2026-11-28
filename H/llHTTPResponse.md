# [Function](functions): llHTTPResponse( [[key]] request_id, [[integer]] status, [[string]] body );
Responds to the incoming HTTP request identified by request_id with the HTTP status code status and the payload body.

   * [[key]] **request_id** – Unique key identifying the incoming HTTP request.
   * [[integer]] **status** – Integer HTTP status code (such as 200, 400, or 404) to respond with.
   * [[string]] **body** – String contents of the response body.

The response need not be made inside the [http_request](https://wiki.secondlife.com/wiki/http_request) event but if it does not happen in a timely fashion the request will time out (within 25 seconds).

## Caveats
* This call must be made by the script containing the [http_request](https://wiki.secondlife.com/wiki/http_request) event where the **request_id** was received.
* There is no limit, other than script size, to the amount of data that can be sent by this function.
   * [[llHTTPRequest]] can truncate the response length in *receiving* scripts. Be aware when using them together for prim-to-prim communications.
* The response by default has `[[string]]`. Use [[llSetContentType]] to optionally return a different type, like `[[string]]`.
* Besides [[llSetContentType]], there is no way to set any custom HTTP headers in the response.

## Examples
### Example 1
```LSL
string url;

default
{
    changed(integer change)
    {
        if (change & (CHANGED_REGION_START | CHANGED_REGION | CHANGED_TELEPORT))
            llResetScript();
    }

    state_entry()
    {
        llRequestURL();
    }

    touch_start(integer num_detected)
    {
    //  PUBLIC_CHANNEL has the integer value 0
        if (url != "")
            llSay(PUBLIC_CHANNEL, "URL: " + url);
    }

    http_request(key id, string method, string body)
    {
    //  http://en.wikipedia.org/wiki/Create,_read,_update_and_delete
        list CRUDmethods = ["GET", "POST", "PUT", "DELETE"];
    //  it's bit-wise NOT ( ~ ) !!!
        integer isAllowedMethod = ~llListFindList(CRUDmethods, [method]);

        if (isAllowedMethod)
        {
            llHTTPResponse(id, 200, "Body of request below:\n" + body);
        }
        else if (method == URL_REQUEST_GRANTED)
        {
        //  don't forget the trailing slash
            url = body + "/";

            llOwnerSay("URL: " + url);
        }
        else if (method == URL_REQUEST_DENIED)
        {
            llOwnerSay("Something went wrong, no URL.\n" + body);
        }
        else
        {
            llOwnerSay("Ummm... I have no idea what SL just did. Method=\""+method+"\"\n" + body);
        }
    }
}
```

## See Also
### Functions
* [[llGetFreeURLs]]
   * [[llRequestURL]]
   * [[llRequestSecureURL]]
   * [[llReleaseURL]]
   * [[llGetHTTPHeader]]
   * [[llSetContentType]]
### Events
* [http_request](https://wiki.secondlife.com/wiki/http_request)
   * [http_response](https://wiki.secondlife.com/wiki/http_response)
### Constants
* `CONTENT_TYPE_TEXT`
   * `CONTENT_TYPE_HTML`
   * `CONTENT_TYPE_XML`
   * `CONTENT_TYPE_XHTML`
   * `CONTENT_TYPE_ATOM`
   * `CONTENT_TYPE_JSON`
   * `CONTENT_TYPE_LLSD`
   * `CONTENT_TYPE_FORM`
   * `CONTENT_TYPE_RSS`
### Articles
* [LSL http server](https://wiki.secondlife.com/wiki/LSL_http_server)
