```javascript
Guess {
    main {
        guesses: 0
        MIN:: 1
        MAX:: 1000
        
        Console writeLine ("I'm thinking of a number between \{MIN} and " + 
                "\{MAX}. Try to guess it!")
        
        target: Random int (MAX - MIN) + MIN
        
        {
            Console write "Guess: "
            guessString: Console readLine
            guessString ?? !
            
            guess: Integer from guessString
            
            guess ?? (
                Console writeLine ("I don't understand '\{guessString}'. " + 
                        "Please enter a number between \{MIN} and \{MAX}.")
                !!
            )
            
            guesses += 1
            
            guess > target ?
                Console writeLine "Lower!"
            ?? guess < target ?
                Console writeLine "Higher!"
            ?? (
                guesses = 1 ?
                    Console writeLine "You got it in 1 guess!"
                ??
                    Console writeLine "You got it in \{guesses} guesses!"
                
                !
            )
            
            !!
        }
    }
}
```