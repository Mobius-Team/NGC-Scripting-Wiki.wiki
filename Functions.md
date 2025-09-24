This category contains built-in LSL functions. 
# Mutability
All types in LSL are immutable (they can't be mutated by side effect), variables can only be changed by being overwritten. There is no way to modify a variable's value indirectly; the only way is through direct interaction with a storing operator (=, +=, -=, *=, /=, %=, ++, --).

* Built-in functions will never modify the variables used as parameters.
* User functions that change the values of parameters inside the function scope will not have those changes applied to the variables that supplied those parameters. 

We currently have two types of functions in LSL: the standard [Linden functions](LL-Functions) found in standard LSL, and [The OSSL Functions](OS-Functions), which is an extended set of features to LSL.

| | Description |
| :---: | :--- |
| [[LL Functions]] | Standard LSL Functions |
| [[OS Functions]] | Extented Functions via OSSL |
| [[IW Functions]] | Extented Functions from InWorldz/Halcyon. Not Supported at this time. |
| [[AA Functions]] | Extented Functions from AuroraSim & WhiteCore-Sim. Not Supported at this time. |
| [[Function Page Template]] | A template to show the basic layout for pages about functions |
