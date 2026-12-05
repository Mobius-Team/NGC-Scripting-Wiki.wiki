# [Constant](constants): [[string]] EOF = \n\n\n;
Value returned by [[llGetNotecardLine]] (through the dataserver event) and [[llGetNotecardLineSync]] when the requested line is past the end of the notecard. Equal to three newline characters ("\n\n\n").

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\n\n\n"` |
| Used with | [[llGetNotecardLine]], [[llGetNotecardLineSync]] |

## Examples
### Example 1
```LSL
integer iLine;
string card = "~config";
key myquery;

default{
    state_entry() {
        if(llGetInventoryType(card) != INVENTORY_NONE)
            myquery = llGetNotecardLine(card, iLine = 0);
        else
            llSay(0,"The \"" + card + "\" notecard is missing! Cannot proceed!");
    }
     
    dataserver(key request, string sdata){
        if(request == myquery){
            if(sdata == EOF){ // no more text in the notecard
                state ready; //move to the next state
            }
            else {
                //here you would process the data
                //llOwnerSay(sdata);
                myquery = llGetNotecardLine(card, ++iLine); // now read in next line, and start the dataserver process all over again
            }
        }
    }
}

state ready{
    state_entry(){
        llOwnerSay("I'm ready for action!");
    }
}
```

## Notes
EOF is an acronym that stands for "End Of File".

## See Also
### Functions
* [[llGetNotecardLine]]
### Events
* [[dataserver]]
