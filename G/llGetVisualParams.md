# [Function](functions): [[list]] llGetVisualParams( [[key]] agentid, [[list]] params );
Returns a list containing the values of the visual parameters requested in params for the agent specified by agentid.

   * [[key]] **agentid** – UUID of the avatar in the same region.
   * [[list]] **params** – A list of visual parameter IDs or names to retrieve values for.

**agentid Parameter**

**agentid** holds the [UUID](https://wiki.secondlife.com/wiki/UUID) of the avatar this function will get the visual parameters for.

**params Parameter**

The **params** list is used to indicate the visual parameters of interest. The order they are supplied in determines the order of the corresponding return values in the return list.

* *If **params** contains unsupported or unknown parameters, an empty string is placed in the output list.

An empty list if **agentid** is not found.
An empty string, "", is returned in the place of any invalid or unknown visual parameter.
