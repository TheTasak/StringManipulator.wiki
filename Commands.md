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
* **showcon** - shows container
* **setcon(string)** - sets container to a given string
* **clearcon** - clears container
* **quit** - quits program

## Manipulation
* **multichar(string,int)** - multiplies string given amount of times

   Example: **multiplychar(hello,3)** -> hellohellohello
* **is_digit(string)** - checks if all character in string are numerals

   Example: **is_digit(7928ha)** -> False
* **reverse(string)** - reverses string

   Example: **reverse(helloworld)** -> dlrowolleh
* **rmchar(string,string)** - removes second string from first

   Example: **remove(hello,ll)** -> heo
* **rmnth(string,int)** - removes every nth char in string
* **rmnum(string)** - removes numbers in string
* **rmtext(string)** - removes text in string
* **rmrange(string,min,max)** - removes characters in range <min,max> in string
* **replace(string,string,string)** - replaces second strings in first string with third string

   Example: **replace(hello,hel,ha)** -> halo
* **to_upper(string)** - changes characters to upper

   Example: **to_upper(heLLo)** -> HELLO
* **to_lower(string)** - changes characters to lower

   Example: **to_lower(HELLo)** -> hello
* **to_opposite(string)** - changes characters to opposite height

   Example: **to_opposite(HELLo)** -> hellO
* **len(string)** - returns length of a string

   Example: **len(bcad)** -> 4 
* **range(min, max, n)** - returns every nth number in range <min, max>

   Example: **range(0,10,2)** -> 0,2,4,6,8,10
* **wordcount(string)** - return word count of given string(spaces and newlines)
* **to_ascii(string)** - translates string characters to ascii
* **to_text(string)** - translates ascii to string characters
* **count(string, string)** - returns apperances of second string in first
* **split(string, string)** - inserts newline in first string at apperances of second string

   Example: **split(hello world,o)** -> hell/no w/norld
* **rotate(string,string)** - rotates string left(l) or right(r)

   Example: **rotate(hello,l)** -> elloh
* **add_char(string,string,int)** - adds second string to first string every nth char

## Math
* **to_base(int,currentbase,desiredbase)** - changes number from one base to another(bases from 2 to 16)

   Example: to_base(10,10,2) -> 1010
* **fac(int)** - returns factorial of int
* **is_prime(int)** - checks if number is prime
* **list_prime(min,max)** - lists prime numbers in range <min, max>
* **root(a,b)** - returns root b of a

## Files
* **showfile(filename)** - shows content of file with given filename
* **savefile(filename,string)** - saves string to given file

## Generator
* **passgen(int)** - generates password given lenght
* **textgen(int)** - generates illegible text with int sentences
* **random(min,max)** - generates random number in range <min, max>

## Programming
* **run(string)** - runs a program with a given filename(for more info check out other pages on wiki)