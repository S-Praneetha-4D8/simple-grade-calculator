a=float(input())
if(a>100 or a<0):
    print('Invalid input')
elif(a<=100 and a>=90):
    print('Grade A')
elif(a>=80 and a<=89):
    print('Grade B')
elif(a>=70 and a<=79):
    print('Grade C')
elif(a>=60 and a<=69):
    print('Grade D')
elif(a>=50 and a<=59):
    print('Grade E')
else:
    print('Fail')
