# [Function](functions): [[integer]] llGiveMoney( [[key]] destination, [[integer]] amount );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Transfers the specified amount of L$ from the script owner to the destination avatar. Silently fails if the PERMISSION_DEBIT permission has not been granted. Returns 0 (use [[llTransferLindenDollars]] to match transactions to transaction_result events).

   * [[key]] **destination** – UUID of the destination avatar.
   * [[integer]] **amount** – Number of L$ to transfer (must be greater than 0).

## Caveats
   * Requires the `PERMISSION_DEBIT` permission.
   * This function is deprecated; use [[llTransferLindenDollars]] instead.
* An object cannot pay another object.
* It is impossible for a script to tell if an llGiveMoney transaction succeeded or failed. Use [[llTransferLindenDollars]] instead.
* Objects deeded to groups cannot give money (the permission cannot be granted).
* Use is limited to 30 payments in a 30 second interval for all scripts owned by that resident on a region. Sustained overage will produce a script error and halt payments while the rate remains excessive. Historically, faster payments have failed intermittently.
* Once a script has the [PERMISSION_DEBIT](https://wiki.secondlife.com/wiki/PERMISSION_DEBIT) permission it can empty an account of L$.
   * Fraud & theft are both  violations and crimes. Misuse this function and you risk being banned and legal action. In addition LL may freeze the accounts of anyone the money is transferred to and restore it to it's rightful owners. This may involve retrieving it from third party exchanges and accounts on those exchanges being frozen. The system is not designed to be friendly towards fraud.

## Examples
### Example 1
```LSL
// Pay 100 L$ to Fred Bloggs when he touches this prim, then die
// Compare this example with that shown under llTransferLindenDollars

string  Recipient = "Fred Bloggs";      // Authorised recipient
integer Amount = 100;                   // Amount to pay Fred when he touches the prim
integer DebitPerms;

default
{
    state_entry()
    {
        // Ask the owner for permission to debit their account
        llRequestPermissions(llGetOwner(), PERMISSION_DEBIT);
    }

    run_time_permissions (integer perm)
    {
        if  (perm & PERMISSION_DEBIT)
            DebitPerms = TRUE;
    }

    touch_start(integer num_detected)
    {
        if (!DebitPerms)
            return;                     // Cannot proceed - debit permissions not granted
        if (llDetectedName(0) != Recipient)
            return;                     // unauthorised person is touching - ignore

        key id = llDetectedKey(0);      // Get toucher's (i.e. Fred's) UUID
        llGiveMoney(id, Amount);        // Give him the money
        llDie();                        // Die so Fred can't keep taking money
    }
}
```

## See Also
### Functions
* [[llTransferLindenDollars]]
   * [[llSetPayPrice]]
### Events
* [money](https://wiki.secondlife.com/wiki/money)
   * [transaction_result](https://wiki.secondlife.com/wiki/transaction_result)
