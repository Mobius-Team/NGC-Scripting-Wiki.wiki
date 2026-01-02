This category contains built-in LSL functions. 
# Mutability
All types in LSL are immutable (they can't be mutated by side effect), variables can only be changed by being overwritten. There is no way to modify a variable's value indirectly; the only way is through direct interaction with a storing operator (=, +=, -=, *=, /=, %=, ++, --).

* Built-in functions will never modify the variables used as parameters.
* User functions that change the values of parameters inside the function scope will not have those changes applied to the variables that supplied those parameters. 


| **Key** | **Description** |
| :------: | :---- |
|  |The function was recently added. |
|  |This function has been updated recently. |
|  |This function is Exclusive to Tranquility |
|  |This function requires an experience. |
|  |The function has been deprecated but still works. It is best to avoid functions marked as deprecated. |
|  |The function has not only been deprecated, it has been removed. Do not use functions marked as removed. |
|  |The function has not been implemented. Do not use functions marked as not implemented. |
|  |This is an experimental function currently being tested on the dev branch. |
|  |This function is marked as broken and may not work. |
|  |The function requires god-mode. Functions marked as such cannot be used |
|  |This function requires a Grid Owned experience. |
|  |This function has been requested by several users and has not been implemented. Do not use functions marked as requested. |

We currently have two types of functions in LSL: the standard [Linden functions](LL-Functions) found in standard LSL, and [The OSSL Functions](OS-Functions), which is an extended set of features to LSL.

| | Description |
| :---: | :--- |
| [[LL Functions]] | Standard LSL Functions |
| [[OS Functions]] | Extented Functions via OSSL |
| [[IW Functions]] | Extented Functions from InWorldz/Halcyon. Not Supported at this time. |
| [[AA Functions]] | Extented Functions from AuroraSim & WhiteCore-Sim. Not Supported at this time. |
| [[Function Page Template]] | A template to show the basic layout for pages about functions |
