System Fundamentals: Week 01 - Journal 01

Number Systems - Decimal, Binary, Octal and Hexadecimal
	by: Rukshani Athapathu

There are several ways to represent number systems. The most common form is Base 10, or Decimal, format. Using digits 0-9

However, in Computer Science, there are other ways to represent number systems. The most common are:
* Base 2, Binary. Using digits 0 & 1
* Base 8, Octal. Using digits 0-7
* Base 16, Hexadecimal. Using 10 digits and 6 characters: 0-9 and A, B, C, D, E and F

Important Note: 0 is a significant place-holding value. Hence why all number systems start with 0.

How to build a number system?
	For base 10 (decimal) you are only allowed digits 0-9. What if you want to express a numerical value that is larger than 9? Similar to what we learned in elementary school:
		Goes to 0, carry the 1. Digits are added from right to left. If there are no available symbols left, set the value to 0, carry the 1 to the left then continue on with the sequence: 

Ex: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9… 10

Base 2, Binary is read with only the digits of 0 & 1. Similar rules as the Base 10 number system apply.

0 = 0
1 = 1
2 = 10
3 = 11

No more symbols available? Goes to zero, carry the 1

The same system applies for the octal and hexadecimal numerical systems as well:
Base 10: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
Base 8:   1, 2, 3, 4, 5, 6, 7, 10, 11, 12, 13, 14, 15, 16
Base 16: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, A, B, C, D, E ,F

Hexadecimal Notation
	by: Rukshani Athapathu

Hexadecimal (Hex for short) can be converted to various number systems. From Decimal to Binary and vise versa.

How would you do that exactly?
Simple! Just keep in mind: Hex is read in 4-bit groups. So when converting a Hex to Binary, instead of going from Hex value 1 to Binary value 1 it is written as:

Hex 1 —> 0001

Same works the other way around too:

Binary 1011 —> Hex B

Signed and Unsigned Numbers
	by Rukshani Athapathu
How Computers represent numbers:

Word: a unit of data with a defined bit length that a CPU (Central Processing Unit) can process in one go.

Most computers (a least currently) can be represented using 64 bit word sizes, but we can use 32 bits.
	For example: let’s say we want to represent 100111 as a 32 bit word. It would look like this:
		0000 0000 0000 0000 0000 0000 0010 0111

The Most Significant Bit is the LEFT most bit
The Least Significant Bit is the RIGHT most bit

How would you represent negative and positive numbers in binary?
With the Most Significant Bit (also known as the sign bit)!

If 1 is in the Most Significant Bit the number is negative.
If 0 is in the Most Significant Bit the number is positive.

Binary Numbers and Base Systems as Fast as Possible
	By: Techquickie

Counting binary is as simple as multiplication.
 Different base systems are ways to represent numbers in simpler ways.