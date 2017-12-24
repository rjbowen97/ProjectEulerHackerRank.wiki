# Problem #196: Prime Triplets 

## Progress Log  
* Figured out the starting number of the row is the prefix sum of that row number + 1.  
  * So, implemented an O(n) prefix sum algorithm to calculate a target row's start number

## Challenge  
Build a triangle from all positive integers in the following way:  
1  
2  3  
4  5  6  
7  8  9  10  
11 12 13 14 15  
...

Each positive integer has up to eight neighbors in the triangle.

A set of three primes is called a _prime triplet_ if one of the three primes has the other two as neighbors in the triangle.

For example, in the second row, the prime numbers  and  are elements of some prime triplet.

If row 8 is considered, it contains two primes which are elements of some prime triplet, i.e. 29 and 31.
If row 9 is considered, it contains only one prime which is an element of some prime triplet: 37.

Define _S(n)_ as the sum of the primes in row _n_ which are elements of any prime triplet.
Then S(8) = 60 and S(9) = 37.

You are given that S(10000) = 950007619.

Find S(a) + S(b).

Input Format "a b", where 1 <= a,b <= 10^7

Output Format: Exactly one number equal to S(a) + S(b).