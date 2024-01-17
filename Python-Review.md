Python Review using variables, arrays, lists, loops, if, elif, and else statements, plots, scatter plots, and functions

```python
def lucky7(test_number):

# test_number = int(input(("enter a number between 1 and 10\n")))
    
# if number is greater than 10, then reject input
  if test_number >10:
    print("rejected")
    return 99
# if number is less than 1, then reject input
  elif test_number <1:
    print("rejected")
    return -99
# if the user enters 7, print "lucky guess"
  elif test_number ==7:
    print("lucky guess")
    return 1
# for all other numbers, print "not correct - better luck next time!"
  else:
    print("not correct - better luck next time!")
    return 0
```