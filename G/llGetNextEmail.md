# [Function](functions): llGetNextEmail( [[string]] address, [[string]] subject );
Requests the next queued email via the email event. Emails must
1. Be sent to `{ll.GetKey()}@lsl.secondlife.com`
2. Be sent from the specified sender Address (or any address if blank)
3. Have the specified subject Subject (or any subject if blank)

   * [[string]] **address** – Sender email address filter, or "" for any address.
   * [[string]] **subject** – Email subject filter, or "" for any subject.

The [email](https://wiki.secondlife.com/wiki/email) [event](https://wiki.secondlife.com/wiki/event) will be triggered only if **address** and **subject** match
* Neither parameter is case sensitive.
* If a parameter is an empty string, then that parameter will be treated as a wildcard, matches anything.
* If both parameters are empty strings then the first email in the queue will be matched.
* The email queue is FIFO.

If **address** or **subject** an empty string, then that parameter will be treated as a wildcard.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llOwnerSay("My email address is: " + (string)llGetKey() + "@lsl.secondlife.com");

        // check every half minute
        llSetTimerEvent(30.0);
    }
 
    timer()
    {
        //Check for emails
        llGetNextEmail("", "");
    }
 
    email(string time, string address, string subj, string message, integer num_left)
    {
          llOwnerSay("I got an email: " + subj + "\n" + message);
     }
}
```

## See Also
### Functions
* [[llEmail]]
### Events
* [email](https://wiki.secondlife.com/wiki/email)
