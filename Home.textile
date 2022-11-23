Welcome to the No_gussing_Program wiki!
print("you have only Guss The Three time ")
n=18
i=0
while(i<=3):
    i=i+1
    if i>3:
        print("Game over,try again!")
        break
    else:
        print("Guss the number:")
        num=int(input())
        m=3-i
        if num==n:
            print("Congratulation you won the game  gusses",i)
            break
        else:
            print("you left only gusses:",m)
        if num<n:
            #print("you have only 1")
            print("you guss low guss the high number")
        elif num>n:
            print("you guss the high number guss the low number")
