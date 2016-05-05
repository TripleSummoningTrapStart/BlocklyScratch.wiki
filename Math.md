#Math
The code to generate and call functions for math blocks can be found at [blocks/math.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/blocks/math.js) and [generators/jvascript/blocks/math.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/generators/javascript/math.js).
##Values
###Number
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/numbers.png)

The number block is used to represent any user entered numerical value, and defaults to 0 if user doesn't manually enter another value.
###Special Values
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Special_Values.png)

In addition to numerical values provided by the Number Block, this block allows for users to do work with the special values: pi, e, psi, sqrt(2), sqrt(1/2), and infinity.
##Operators
###Arithmetic Operators
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Arithmetic_Operators.png)

The arithmetic operators blocks allows for the user to take 2 numbers and either, add (+), subtract (-), multiply (*) or divide (/) them.  With the arithmetic operator block you can also take a number to the power of another number.
###Special Arithmetic Operators
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Special_Arithmetic_Operations.png)

The special arithmetic values take one numeric value as input (right side connection) and can caclulate the square root, absolute (value), ln (natural log), log10 (log base 10), e^, or 10^ number and outputs the result(the left side connection).
###Trigonometry
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Trigonometry.png)

The Trigonometry block calculates the given trig function (sin, cos, tan, asin, acos, atan), using a value added on to the right side of the block.  The units on the value block attached to right of trig function is assumed to be in degrees and calculations of the trig function are done with the assumption that the value block is degrees.
##Variable and List Operators
###Change Variable By
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Change_item_by.png)

The change variable by block allows for the user to change the value of any variable by a certian amount.  Within the block the user can also rename the variable, or add a new variable to manipulate.
###List Operators
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/list_operators.png)

The list operators block takes a list(provided on the right of the block), and can then find the sum, min, max, average, median, modes, standard deviation, or find a random value from the given list.  The picture above first creates a new list titled "list_test" that repeats the "item" variable 30 times and then sets the "sum" variable to a list operator (default sum) on "list_test".
##Random Values
###Random Fraction
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/random_fraction.png)

The random fraction block creates a random fraction using a random number generator and returns the value (left-side).
###Random Integer
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Random_integer.png)

The random integer blocks uses a random number generator to generate a random integer value between the 2 numbers provided by user (inserted into blank spaces of random integer block).
##Special Math
###Remainder
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Remainder.png)

The remainder block takes in 2 numbers, and divides left number by right number, and returns the remainder portion of the division.  I.e. (32/6 = 5 and 2/6 so the remainder block - 32/6 returns 2).
###Constrain
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/Constrain.png)

The constrain limits block limits a certain value (a variable) to only be allowed to be within in a set range that is determined by low and high values on block.
###Round
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/round.png)

The round block takes a given number and rounds it to the closest whole value, or the user can have the option to make it round up or down.
###Check Value Type
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/check_value_type1.png)

The generic Check Value Type Block (shown above) checks if the value (inside connection) is either even, odd, a prime number, a whole number, a positive number, or a negative number and returns whether it is "True" or "False"(left side connection).

![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Math/check_value_type2.png)

A special case of check value type is the divisible by check.  In this case the user enters 2 numbers, and the program checks if the first number is divisible by the second number.  If it is the block outputs True, otherwise the block outputs False.