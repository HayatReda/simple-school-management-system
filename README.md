# simple-school-management-system
A beginner-friendly school management system in Python that manages students, grades, and basic operations.


students={
    "Ali":[80,88,90],
    "Rida":[90,87,89]
}

while True:
    print("\n...........Welcome to school website please choose one of thus options..........")
    print("1.Add student")
    print("2.Add grade")
    print("3.Check grades")
    print("4.Average grade")
    print("5.Show students")
    print("6.Exit")
    choice=input("Enter your choice :")
    if choice=="1":
        name=input("Enter the student name :")
        if name in students :
            print("The student already exists!")
        else :
            students[name]=[]
            print("The student added successfully")
    elif choice=="2":
        name=input("Enter the student name :")
        if name not in students :
            print("The student doesn't exists!!")
        else :
            grade=int(input("Enter the Grade :"))
            students[name].append(grade)
            print("The grade addes successfully")
    elif choice =="3":
        name=input("Enter the student name :")
        if name not in students or len(students[name])==0:
            print("We are not able to find any grade!!")
        else :
            for x in students[name]:
                print(x)
    elif choice =="4":
        name=input("Enter the student name :")
        if name not in students or len(students[name])==0:
            print("We cannot find any grade !")
        else :
            avr=sum(students[name])/len(students[name])
            print("The average grade is ",avr)
    elif choice =="5":
        if not students :
            print("There is no student!")
        else :
            for name , grades in students.items() :
                print(name)
                for grade in grades :
                    print(":",grade)
    elif choice =="6":
        print("Thank you for visiting our website!")
        break;
    else :
        print("wrong option try again !")
