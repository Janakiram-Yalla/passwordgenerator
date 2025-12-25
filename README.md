# passwordgenerator
import random
l=[]
c=0
res="Password is not generated"
print("PASSWORD GENERATOR".center(130,'*'))
yesno=input("Do you want to Generate a password(Yes/No):").lower()
while(yesno=='yes'or yesno=='y'):
    l=[]
    if(yesno=='yes' or yesno=='y'):
        def number():
            return random.randint(2,4)
        for i in range(number()):
            l.append(chr(random.randint(65,90)))    #For Capital Letters
        for i in range(number()):
            l.append(chr(random.randint(97,122)))   #For Small Letters
        for i in range(number()):
            l.append(chr(random.randint(48,57)))    #For Numbers
        for i in range(number()):
            l.append(chr(random.randint(33,39)))    #For Special Characters
        random.shuffle(l)
        res="".join(l)
        print("Your password is:",res)
        yesno=input("Do you want to generate another password(Yes/No):").lower()
        c=1
if(c==1):
    print("Your final password is:",res)
else:
    print(res)
print("  Thanks for using my Password generater  ".center(130,chr(1)))
