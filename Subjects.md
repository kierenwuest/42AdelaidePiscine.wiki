# C00 
## Summary
The C00 subject covers the write function to print characters and integers to the output, as opposed to the commonly used printf function. It then progresses into counting functions which count through different combinations of characters and integers. Some of the catches in here are to iterate with loops and prevent duplications of characters in the requested exercises.

## Exercises

### ex00
This exercise is a simple process of using the right function to print a character.

You can use a loop in the main to test the function across a series of different characters based on their ASCII value.

***
### ex01
This exercise extends the write function, we just made, and should return the characters of the alphabet. Those characters can be defined as their representation in the ASCII table with single quotes `'b'`, or you can even use the decimal ascii value. A simple while loop can be used to iterate from 97 up to 122 for the alphabet in lowercase.

***
### ex02
Here we do the same type of thing as the above exercise. Although we de-increment the loop to display the letters in reverse.

***
### ex03
For this exercise we are asked to print numeral characters. Numerals in the ASCII table are not aligned with their character numbers so, we can increment from 48 to 57. Or use `'0'` to `'9'`.

***
### ex04
In this exercise we create a Boolean type function that will identify whether a number is positive or negative and return a N or a P character. The trick here is to read the exercise closely and note that a zero should be displayed as positive.

***
### ex05
This seems to be the first challenging piece of code that takes some figuring out. The exercise specifically states all different combination of three digit numbers, which means that numbers cannot be repeated in the combination of three.
After some time wrestling with this. Take the note that the final number should be 789, this should give a clue to the end state of the counting mechanism.
The counting mechanism I used was, three while loops, that are nested and increment each character value, within the appropriate conditions. Then using Write functions to print out the characters and mange the format of the `, ` with if condition. Duplication of digits can be prevented up the chain of while loops, by setting the consecutive while loop variable, to the one that it is nested in, plus 1.

***
### ex06
This exercise mixes things up a little bit by using a combination of two, two digit numbers. If you imagine a clock that went up to 99 for the left and the right side of the : . This counter should increment like an odometer and also prevent from showing duplicates of characters. This introduces the usage of the division operator and the modulo operator for managing characters.

My first attempt at this resulted in the increment of two separate of functions of 0 to 99, but my code didn't have them relating to each other.

After searching online I found a YouTuber which had solved the problem and talked through the idea in a way that made perfect sense and he even showed his code. After I broke down the code and wrote it myself and submitting for this one, I got a "did not compile error". Which looking back shows that I should have more deeply understood the functions and created it from my own thought devices. This is good learning experience in that even though you can see somebody who can write the code and explain it in a way that seems perfectly fine. Perhaps I don't actually perfectly understand it .... YET!

***
### ex07
For this exercise, the premise of the instruction seems incredibly simple, although what is hidden is the way that the code manages the numbers that are the biggest integers either positive or negative.
For your code to manage this, I was not sure and I referred to the same YouTuber I mentioned above. I followed along and wrote the code in a way that I understood it. I could get the code to produce the results that the question was asking for. But it did not pass. So again, this is either a nuance issue in the Moulinette grading or what this person has done is just wrong. But from my perspective the results were showing how they should be shown.
In working through this problem and trying to understand where it had gone wrong, I had found the use of pythontutor online for C, and played around with some ways to debug within my own code, ways to slow down and step through the process of the loops using the usleep() and sleep() functions in our alled <unistd.h> library to give a delay and a kind of animation to the process of the code functioning, rather than just presenting a result in light speed.

***
### ex08
Even though this YouTuber had completed this exercise. It was exponentially more difficult, in that. It does number combinations not just in 2 and 3 but from one all the way up to nine.

At this point, rather than get obsessed with finishing the subject, I took the advice to move on and get the pass to move on to the next subject. I might revisit this exercise and write the code independently for a personal challenge.

***

# C01 
## Summary
This subject is taking us through pointers, integer manipulation with division and modulus, while loop conditions and a swap algorithm.


## Exercises

### ex00
A function that simply sets an integer to an integer value via a pointer.

***

### ex01
This exercise does the same as the above but with a multitude of pointers, this is demonstrating the dereferencing principle.

***
### ex02
This is an important exercise utilising a swap algorithm. This swap algorithm can be used to do a bubble sort, which will help in future exercises. Take note.

The idea is to utilise a new variable as a placeholder to hold the value of one variable, as assigning the variables can only be done one line at a time. Kinda like the old cup and balls routine. 

***
### ex03
This introduces us to the div and mod functions, which are useful number modifiers that have extensive interesting mathematical properties, useful for manipulating variables in many different ways

***
### ex04
This is a merging of the concepts in ex02 and ex03. 

***
### ex05
Here we make our own version of `printf()` but simpler. Here I discovered that in a while loop `while (str[i] != '\0')` can be written to have the same effect as `while (str[i])` 

We're taking our putchar and looping it through an array of characters. A pointer to a char variable will act like an array (as a string of characters at the memory address) so I'm using this principle.

***
### ex06
Here we are using a loop with the same while condition to persist through the arbitrary length of string as an array of characters, until it reaches a terminating char `'\0'` (see ex05) we increment i for each loop and the return i to give us the length value as an integer.

***
### ex07
In this exercise we utilise a swap algorithm on an integer array which is controlled by a size variable of the integer array. 
The function declares three new variables:

* **count:** A counter variable that is used to keep track of the current position in the array.
* **nsize:** A variable that stores the size of the array minus 1.
* **placeholder:** A temporary variable that is used to store a value from the array while it is being swapped with another value.


The function then enters a loop that will run until count is less than size / 2. This ensures that the loop will only run for half of the elements in the array, since reversing the array beyond that point would result in the original order being restored.


Inside the loop, the function swaps the value at the current position (tab[count]) with the value at the opposite position (tab[nsize]) using a temporary placeholder variable. It then increments count and decrements nsize to move to the next pair of elements to be swapped.

Going back I would have liked to have used a dynamic size of array using `sizeof()`

***
### ex08
This uses the swap algorithm as a bubble sort. Sorting being the ultimate aim of the game here.

My ft_sort_int_tab function is implementing a bubble sort algorithm, which is not the most efficient way to sort an array of integers. Quicksort or merge sort algorithms sort an array more efficiently.

* ** Bubble sort **is a simple sorting algorithm that works by repeatedly iterating through the array, comparing adjacent elements, and swapping them if they are in the wrong order. It has a time complexity of O(n^2) in the worst case, which makes it less efficient than some other sorting algorithms for large arrays.

* **Quick sort** has a time complexity of O(n*log(n)) on average, which makes it more efficient than bubble sort for large arrays. However, quicksort can have a worst-case time complexity of O(n^2), which makes it less efficient than some other sorting algorithms in the worst case.

* **Merge sort** has a time complexity of O(n*log(n)), which makes it more efficient than bubble sort and quicksort for large arrays. Merge sort is a stable sort, which means that the relative order of elements with equal keys is preserved.


_Sizeof Array:_


Size of the array is calculated as `sizeof(array) / sizeof(int)`. The sizeof(array) expression returns the total size of the array in bytes, and sizeof(int) returns the size of a single element in the array in bytes. Dividing the total size of the array by the size of a single element gives the number of elements in the array.


***
# C02 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
### ex06


***
### ex07


***
### ex08


***
### ex09


***
### ex10


***
### ex11


***
### ex12


***
# C03 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
# C04 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04



***
### ex05


***
# C05 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
### ex06


***
### ex07


***
### ex08


***
# C06 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
# C07 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
# C08 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
# Shell00 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
### ex06


***
### ex07


***
### ex08


***
### ex09


***
# Shell01 
## Summary



## Exercises

### ex00


***

### ex01


***
### ex02


***
### ex03


***
### ex04


***
### ex05


***
### ex06


***
### ex07


***
### ex08


***