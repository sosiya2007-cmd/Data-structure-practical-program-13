Find the largest and smallest number# create an array
arr = [10, 25, 5, 40, 15]

# assume first element as largest and smallest
largest = arr[0]
smallest = arr[0]

# loop through array
for i in arr:
    if i > largest:
        largest = i
    if i < smallest:
        smallest = i

# display results
print("Largest number:", largest)
print("Smallest number:", smallest)# Data-structure-practical-program-13
