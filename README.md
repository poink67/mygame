secret = 6
popitki = 3
while popitki > 0:
    answer = int(input(f"Угадай число от 0 до 10. У тебя есть {popitki} пoпытки."))
    if answer == secret:
        print("Правильно")
        break
    else:
        popitki = popitki - 1 
        if popitki > 0:
            print("Неправильно")
        else:
            print("Попытки закончились")
