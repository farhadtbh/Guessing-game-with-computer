# Guessing-game-with-computer
Play a guessing game with the computer
#Importing random module
import random

#Created function
def guessing_number():
    #This variable chooses a random number between 1 and 100
    numbertoguess = random.randint(1, 100)
    #Counts the attempts it takes the user to guess
    attempts = 0 
    #While loop to keep the code running
    while True:
        guess = int(input("Guess a number between 1-100: "))
        #If the guess is incorrect / they get it in 1  attempt, add 1 to the attempts
        attempts += 1
        #If the number guessed is too low try another one
        if guess < numbertoguess:
            print("Number too low! Try again.")
        #If the number guessed is too high try another one
        elif guess > numbertoguess:
            print("Number too high! Try again.")
        #Else you guessed the right number!
        else:
            print(f"YAY you got the right number in {attempts} attempts!")
            break

guessing_number()
