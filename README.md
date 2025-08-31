low, high = 1, 100
tries = 0

while True:
    if low > high:
        print("Something went wrong! Check your answers.")
        break
   
    guess = (low + high) // 2
    tries += 1
    print(f"My guess: {guess}")
    
    answer = input("Is your number bigger (b), smaller (s), or correct (c)? ").strip().lower()
    
    if answer == "b":
        low = guess + 1
    elif answer == "s":
        high = guess - 1
    elif answer == "c":
        print(f"Correct! Found in {tries} tries.")
        break
    else:
        print("Please type 'b', 's', or 'c'.")
