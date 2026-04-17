# containing-duplicates-in-array
nums = list(map(int,input("Enter numbers").split()))
list = set()
result = False
for i in nums:
    if i in list:
        result = True
        break
    list.add(i)
print(duplicate_found)
