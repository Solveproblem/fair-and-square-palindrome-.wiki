Welcome to the fair-and-square-palindrome- wiki!

Zoe likes palindromes, and thinks them to be nice. A palindrome is just an integer that reads the same backwards and forwards - so 6, 11 and 121 are all palindromes, while 10, 12, 223 and 2244 are not (even though 010=10, we don't consider leading zeroes when determining whether a number is a palindrome). 

She recently became interested in squares as well, and formed the definition of a nice and square number - it is a number that is a palindrome and the square of a palindrome at the same time. For instance, 1, 9 and 121 are nice and square (being palindromes and squares, respectively, of 1, 3 and 11), while 16, 22 and 676 are not nice and square: 16 is not a palindrome, 22 is not a square, and while 676 is a palindrome and a square number, it is the square of 26, which is not a palindrome. 

Now he wants to search for bigger nice and square numbers. Your task is, given an interval  Zoe is searching through, to tell her how many nice and square numbers are there in the interval, so she knows when she has found them all. 

Input

The first line of the input gives the number of test cases, T. T lines follow. Each line contains two integers, A and B - the endpoints of the interval Zoe is looking at. 

Output

For each test case, output one line containing "Case #x: y", where x is the case number (starting from 1) and y is the number of fair and square numbers greater than or equal to A and smaller than or equal to B. 
Limits

Small dataset 
1 ≤ T ≤ 100.   		1 ≤ A ≤ B ≤ 1000. 

Large dataset 
1 ≤ T ≤ 10000.	1 ≤ A ≤ B ≤ 1014. 

Sample

Input   
3
1 4
10 120
100 1000
	
output
Case #1: 2
Case #2: 0
Case #3: 2

### Can anyone help solve the above problem
