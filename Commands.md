# Commands

## General
* **help** - shows help

* **clear** - clears screen

* **clearacc** - clears accumulator

* **showlast** - shows result of the latest command 

* **showacc** - show accumulator

* **showfile(filename)** - shows contents of file

   Example: **showfile(text.txt)** - shows contents of file 'text.txt'

* **savefile(filename,string)** - saves desired string to file
   
   Example: **savefile(text.txt,123)** - saves string '123' to file 'text.txt' 

## Manipulation
* **multiplychar(string,int)** - multiplies string given amount of times

   Example: **multiplychar(hello,3)** -> hellohellohello
* **reverse(string)** - reverses string

   Example: **reverse(helloworld)** -> dlrowolleh
* **remove(string,string)** - removes second string from first

   Example: **remove(hello,ll)** -> heo
* **replace(string,string,string)** - replaces second string in first string with third string

   Example: **replace(hello,hel,ha)** -> halo
* **to_upper(string)** - changes characters to upper

   Example: **to_upper(heLLo)** -> HELLO
* **to_lower(string)** - changes characters to lower

   Example: **to_lower(HELLo)** -> hello
* **len(string)** - returns length of a string

   Example: **len(bcad)** -> 4 
## Number systems
* **to_bin(int)** - changes decimal number to binary

   Example: **to_bin(341)** -> 101000100
* **to_hex(int)** - changes decimal number to hexadecimal

   Example: **to_hex(42)** -> 66
* **bin_to_hex(int)** - changes binary number to hexadecimal

   Example: **bin_to_hex(11011)** -> 39
* **bin_to_dec(int)** - changes binary number to decimal

   Example: **bin_to_dec(1110110)** -> 118
* **hex_to_dec(int)** - changes hexadecimal number to decimal

   Example: **hex_to_dec(16)** -> 22
* **hex_to_bin(int)** - changes hexadecimal number to binary

   Example: **hex_to_bin(16)** -> 10110 
## Calculations
* **add(int,int)** - adds numbers

   Example: **add(10,5)** -> 15
* **add(int)** - adds number to the accumulator
* **sub(int,int)** - subtracts numbers

   Example: **sub(10,5)** -> 5
* **sub(int)** - subtracts number from the accumulator
* **div(int,int)** - divides the first number through second

   Example: **div(10,5)** -> 2
* **div(int)** - divides the accumulator through the first number
* **multi(int,int)** - multiplies the first number through second

   Example: **multi(10,5)** -> 50
* **multi(int)** - multiplies the accumulator through the first number