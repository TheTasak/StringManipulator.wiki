# Commands

## General
* **help** - shows help

* **clear** - clears screen

* **clearacc** - clears accumulator

* **clearlast** - clears last result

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
* **range(min, max, n)** - returns every nth number in range min, max

   Example: **range(0,10,2)** -> 0,2,4,6,8,10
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
* **operation(int,int,char)** - operates on two numbers with char(+,-,*,/)

   Example: **operation(16,2,*)** -> 32
* **accoperation(int)** - operates on accumulator and given number with char(+,-,*,/)

   Example: acc = 10 **accoperation(16,+)** -> 26 