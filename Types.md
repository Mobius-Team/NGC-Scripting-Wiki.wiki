# Introduction

A data type is a definition of the type or format of data.

An integer for example, defines that the variable which will hold this kind (or 'type') of data shall contain only integers, which for 32-bit are whole number values in the range of 0x00000000 to 0xFFFFFFFF.

| type | example |
|:-------------:|:-------------:|
| [[integer]] | 42 |
| [[float]] | 3.14159 |
| [[string]] | "Hello, world!" |
| [[key]] | "1fc26194-b2c1-e5e3-20e5-45cb3ae7f73e" |
| [[vector]] | <1.0, 2.0, 3.0> |
| [[rotation]] | <0.0, 0.0, 0.0, 1.0> |
| [[list]] | [42, 3.14159, "value"] |
# Example
```LSL
integer myVar = 123;
```

# Pass-by-value
[LSL](Linden-Scripting-Language) as a language uses pass‑by‑value for all types. When a value (it can be the value in a variable) is passed as a parameter to a function, that function is provided with it's own unique copy of the value. So if in the course of executing the function, the function modifies the parameter, that modification only changes the functions copy of the value, it does not effect or change the original (or other copies).

  * [Built in functions](Functions) will never modify the variables used as parameters.
  * User functions that change the values of parameters inside the function scope will not have those changes applied to the variables that supplied those parameters.

## Example
```LSL
//This demonstrates that LSL (as a language) is pass‑by‑value, if it were pass‑by‑reference,
// the lines said would be different. swap(string a, string b){

   string t = a;
   a = b;
   b = t;

}

default {

   state_entry(){
       string a = "1";
       string b = "2";
       llOwnerSay(llList2CSV([a, b]));
       swap(a, b);//fails to mutate a or b.
       llOwnerSay(llList2CSV([a, b]));
   }

}
```
## Footnotes