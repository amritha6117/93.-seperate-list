# 93.-seperate-list
NumList = []
Positive = []
Negative = []

Number = int(input("Please enter the Total Number of List Elements: "))

for i in range(1, Number + 1):
    value = int(input("Please enter the Value of %d Element: " % i))
    NumList.append(value)

for j in range(Number):
    if NumList[j] >= 0:
        Positive.append(NumList[j])
    else:
        Negative.append(NumList[j])

print("Elements in Positive List are:", Positive)
print("Elements in Negative List are:", Negative)
output:
Please enter the Total Number of List Elements: 4
Please enter the Value of 1 Element: 12
Please enter the Value of 2 Element: 24
Please enter the Value of 3 Element: 36
Please enter the Value of 4 Element: 48
Elements in Positive List are: [12, 24, 36, 48]
Elements in Negative List are: []
