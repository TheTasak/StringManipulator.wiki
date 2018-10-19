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
* **to_base(int,currentbase,desiredbase)** - changes number from one base to another

   Example: to_base(10,10,2) -> 1010

Note: currently available bases from 2 to 10

## Calculations
* **operation(int,int,char)** - operates on two numbers with char(+,-,*,/)

   Example: **operation(16,2,*)** -> 32
* **accoperation(int)** - operates on accumulator and given number with char(+,-,*,/)

   Example: acc = 10 **accoperation(16,+)** -> 26 