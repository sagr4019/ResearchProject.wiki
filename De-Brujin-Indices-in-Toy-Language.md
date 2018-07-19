# General
This article shows a concept to implement De-Brujin Indices for the language from the paper "LEARNING A STATIC ANALYZER: A CASE STUDY ON A TOY LANGUAGE".

# De-Brujin Indices
De-Brujin Indices abstract variable names by replacing them with the relative distance to their declaration.

# Relative distance
To calculate the relative distance of variable to its declaration, one first has to determine the position of the declaration. Starting from zero all instructions are numbered in their order of occurence. These numbers are also their position. In the example below the position of each instruction is highlightet in a comment behind the instruction: 
```
v3 = 1 * 2; // 0
v1 = 5; // 1
v2 = 7; // 2
while( v3 > 1 ){ // 3
    v3 = v1; // 4
    v2 = 3 / 6; // 5
}
if( v3 < 8 ){ // 6
    v3 = 9 * 1; // 7
}
return true; // 8
```
The relative distance to a declaration is calculated by subtracting the position of the declaration from the position of the current instruction. For example `v1` in the instruction number 4 would be replaced by `3`, since the relative distance to its declaration in instruction number zero is `3` (`4-1=3`).
If a variable is used without beeing declared then its relative position is assumed to be zero.

# Concept
To avoid confusion between the use of variables and integers, all integers in the code will be replaced by the symbol `INT`. This is possible, since the actual integers are not needed to determine whether a variable is assigned or not. Any variable is replaced by its relative distance.

# Example
Original:
```
v3 = 1 * 2;
v1 = 5;
v2 = 7;
while( v3 > 1 ){
    v3 = v1;
    v2 = 3 / 6;
}
if( v3 < 8 ){
    v3 = 9 * 1;
}
return true;
```
De-Brujin Index:
```
0 = INT * INT;
0 = INT;
0 = INT;
while( 3 > INT ){
    4 = 3;
    3 = INT / INT;
}
if( 6 < INT ){
    7 = INT * INT;
}
return true;
```