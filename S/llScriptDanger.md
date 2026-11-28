# [Function](functions): [[integer]] llScriptDanger( [[vector]] pos );
Returns TRUE if the vector position pos is over public land, sandbox land, land restricting edit/build permissions, or land that disables outside scripts.

   * [[vector]] **pos** – Position vector in region coordinates to check.

The usefulness of this function is limited as it does not give the reason why the script would be in danger. [[llGetParcelFlags]] on the other hand can be used in much the same way and gives more detailed information.
