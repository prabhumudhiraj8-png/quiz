



computer_quiz=input("Do you want to play an a computer quiz game:      ")
if computer_quiz not in("No","NO","nO","End","end","End"):
    print(" ")
a=0
b=0
c=0

while(a<1):
    if computer_quiz in("NO","no","No","nO","end","End"):
        print("Have a nice day without playing this wonderful game")
        break

    else:
        print("Q1.What is some thing by which human cannot live:    ")
        print("A.Water        B.food\n"
              "C.shelter      D.all the above")
        Q1=input()
        if Q1 in("d","D"):
            print("correct answer\n")
            b+=1

        else:
            print("incorrect answer\n")
            c+=1

        print("Q2.What is better when u are alone:     ")
        print("A.Movie       B.Music\n"
              "C.Game        D.Outside")
        Q2=input()
        if Q2 in("B","b"):
            print("Correct answer\n")
            b+=1

        else:
            print("Incorrect answer\n")
            c+=1

        print("Q3.What is best (or) greatest programming language in the world")
        print("A.c or c++   B.javascript\n"
              "C.HTML       D.Python")
        Q3=input()
        if Q3 in("D","d"):
            print("Correct answer")
            b+=1

        else:
            print("Incorrect answer")
            c+=1


        if  (Q1,Q2,Q3) in ("End","end","stop","Stop","no","No","enough","Enough"):
            print("End of the game quiz")

            break
        if a==3:
            break
    a=a+1
if computer_quiz not in("no","No","end","End","Stop","enough","Enough"):
    print("")
    print("End of the game programme")
    print(f"Result are:  {b}.correct answer and {c}.incorrect answer")
