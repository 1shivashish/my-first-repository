# my-first-repository
Grade students based on theere marks
<br>

M1 = float(input("enter your maths marks: "))
M2 = float(input("enter your physics marks: "))
M3 = float(input("enter your chemestry marks: "))

total = M1 + M2 + M3

percentage =(total/300)*100

print("percentage: ",percentage)


if(percentage >100 or percentage < 0):
    print("invalid marks")
elif(percentage >= 95):
    print("A+")
elif(percentage >= 90 and percentage < 95 ):
    print("A")
elif(percentage >= 80 and percentage <90):
    print("B")
elif(percentage >= 70 and percentage <80):
    print("C+")
elif(percentage >= 60 and percentage <70):
    print("c")
else:
    print("D")
