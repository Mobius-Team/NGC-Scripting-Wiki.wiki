
**Due to limitations of the Github Wiki at this time we had to break the functions into multiple pages sorted by Letter**
**Use the Nav Bar below to find the functions**

## Functions 
| [A](A-LL-functions) | [B](B-LL-Functions) | [C](C-LL-Functions) | [D](D-LL-Functions) |  [E](E-LL-Functions) |  [F](F-LL-Functions) |  [G](G-LL-Functions) |  [H](H-LL-Functions) |  [I](I-LL-Functions) |  [J](J-LL-Functions) |  [K](K-LL-Functions) |  [L](L-LL-Functions) |  [M](M-LL-Functions) |  [N](N-LL-Functions) |  [O](O-LL-Functions) |  [P](P-LL-Functions) |  [R](R-LL-Functions) |  [S](S-LL-Functions) |  [T](T-LL-Functions) |  [U](U-LL-Functions) |  [V](V-LL-Functions) |  [W](W-LL-Functions) |  [X](X-LL-Functions) |
| :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: | :-----------------: |

This category contains built-in LSL functions. 
# Mutability
All types in LSL are immutable (they can't be mutated by side effect), variables can only be changed by being overwritten. There is no way to modify a variable's value indirectly; the only way is through direct interaction with a storing operator (=, +=, -=, *=, /=, %=, ++, --).

* Built-in functions will never modify the variables used as parameters.
* User functions that change the values of parameters inside the function scope will not have those changes applied to the variables that supplied those parameters. 

| **Key** | **Description** |
| :------: | :---- |
| ![New](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/NEW.png) |The function was recently added. |
| ![Updated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Updated.png) |This function has been updated recently. |
| ![Exp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Exp.png) |This function requires an experience. |
| ![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png) |The function has been deprecated but still works. It is best to avoid functions marked as deprecated. |
| ![Removed](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Removed.png) |The function has not only been deprecated, it has been removed. Do not use functions marked as removed. |
| ![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png) |The function has not been implemented. Do not use functions marked as not implemented. |
| ![EXPERIMENTAL](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/EXPERIMENTAL.png) |This is an experimental function currently being tested on the dev branch. |
| ![Broken](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Broken.png) |This function is marked as broken and may not work. |
| ![God](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/God.png) |The function requires god-mode. Functions marked as such cannot be used |
| ![GridExp](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/GridExp.png) |This function requires a Grid Owned experience. |
| ![Requested](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Requested.png) |This function has been requested by several users and has not been implemented. Do not use functions marked as requested. |