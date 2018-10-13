# General
On this page a concept to integrate the security classes into the language defined in the paper "A Sound Type System for Secure Flow Analysis" is shown.

# Concept
At the first assignment to a variable a security class for the variable is defined. This is archieved by putting the security class in front of the variable name seperated by a space. This is only nessecary for the first assignment of variable, as a change of security class is not allowed.

# Example
In this example two security class (H = high, L = low) are used:
```
L a := 2;
L b := 4;
while 0 < b
do a := a + 4;
H c := a - 1
```