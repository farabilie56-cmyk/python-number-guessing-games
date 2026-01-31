# python-number-guessing-games

#Number guessing game
import random

while True:#1
    try:
        user_input = int(input("Enter your number : ")) # 1-10
        if user_input == random.randint(1,10):
            print(f"Congratulation! Your Input Number is Correct. \n Your number is {user_input}")
        elif user_input<=0 or user_input>10:
            print("Your Input number is invalid. Please input 1 to 10.")
        else:
            print(f"Your Gussing number is wrong. \n Your number is {user_input}")


    except ValueError:
        print("Pleaase don't input alphabet. Please input number")
