# Introduction
Remember that string is a object so if we call “==” to compare two string it will compare the
memory location of the strings and if both the string objects are not pointing to same memory
location / same string then it will fail. But many time we want to compare if the content of the two
is same so string class had provided equals() method, which will compare if the given string
content is same as the string object on whose equals() method is called.

String str1 = "hello";
String str2 = "hello";
String str3 = "Hello";
System.out.println("str1 equals str2 :" + str1.equals(str2));
System.out.println("str1 equals str3 :" + str1.equals(str3));

Output:-
str1 equals str2 :true
str1 equals str3 :false

# Note:- 
equals method belongs from Object class String class override this method and changed it behavior, So in String class equals method compare two string char-by-char and case sensitivity as well.

# String Matching 
For comparing text either into long text doc file or small, We need a String matching algorithm in this section we'll see some string matching techniques.


=========================================================================================================================
Q- 3 
 Sample Input 0

abccddde
6
1
3
12
5
9
10
Sample Output 0

Yes
Yes
Yes
Yes
No
No

# Solution:

[WeightedUniformString.java](https://github.com/sandeeptiwari/RotatingMind/blob/master/WeightedUniformString.java)

# Funny String:

[FunnyString.java](https://github.com/sandeeptiwari/RotatingMind/blob/master/FunnyString.java)