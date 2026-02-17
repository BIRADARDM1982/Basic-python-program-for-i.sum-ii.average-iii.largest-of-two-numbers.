# Basic-python-program-for-i.sum-ii.average-iii.largest-of-two-numbers.
# a simple and basic python code for sum, average and largest of two given numeric inputs.

a = int(input("Enter a value\n"))
b = int(input("Enter b value\n"))

sum = a+b;
average = (a+b)/2;

if a>b :
    print("a is larger than b")
elif a==b:
    print("both a and b are equal")
else:
    print("b is larger than a")
   
    
    
    

print("Sum of given numbers is:",sum)
print("average of given numbers is:",average)
