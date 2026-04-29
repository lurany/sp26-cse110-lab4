1. Line 12 will print 3 because the loop goes through indexes 0, 1, and 2, then i becomes 3 and the loop stops.
2. 150, because the last value assigned to discountedPrice is from the last price, 300, and 300 * (1 - 0.5) is 150.
3. 150 since finalPrice last value assigned to finalPrice is 300, and the final rounded value is 150.
4. [50, 100, 150], since the loop loops through all the lines in the for loop and pushes each final price into the discounted array.
5. Returns error because i is declared with let inside the for loop, so it cannot be accessed outside.
6. Returns error since discountedPrice is declared with let inside the for loop, so it cannot be accessed outside of that loop.
7. 150 beacuse discountedPrice is 300 * (1 - 0.5), which equals 150.
8. [50, 100, 150],  because the function loops through each price and applies the discount. 100 * (1 - 0.5) = 50, 200 * (1 - 0.5) = 100, and 300 * (1 - 0.5) = 150. 
9. Returns error since i is declared with let inside the for loop.
10. 3, because prices array has 3 values. 
11. [50, 100, 150], the loop applies 100 * (1 - 0.5) = 50, 200 * (1 - 0.5) = 100, and 300 * (1 - 0.5) = 150.
12.  

        A. student.name
        B. student['Grad Year']
        C. student.greeting()
        D. student['Favorite Teacher'].name
        E. student.courseLoad[0]
13.  


        A. '32' because + with a string does string concatenation, where 2 is converted to a string.
        B. 1 since - converts the string '3' into the number 3, then subtracts 2.
        C. 3 because null is converted to 0.
        D. '3null', since null is converted to the string 'null' from +.
        E. 4 because true is converted to 1.
        F. 0 since false and null is convered to 0.
        G. '3undefined' due to string concatenation from +.
        H. NaN because undefined is converted to NaN, and subtracting NaN results in NaN.
14.   


        A. true since '2' is converted to the number 2.
        B. false because both values are strings, so JS compares them lexicographically.
        C. true since == allows type conversion.
        D. false because === checks both value and type, and number 2 is not the same type as string '2'.
        E. false since true is converted to 1.
        F. true because Boolean(2) is true.
15. == compares values after allowing type conversion, but === operator compares both value and type without type conversion. 
16. 
17. The result would be [2, 4, 6]. modifyArray loops through [1, 2, 3] and calls doSomething on each value. doSomething function multiplies each number by 2. 
18.  
19. Output:
    1
    4
    3
    2
