### What is Functional Programming?
- Construct a program with only pure function
- What are pure functions? Functions that have no side effects
- What are side effects? It does something other than simply return a result:
	- Modifying a var
	- Printing to console
	- Read write IO
	- etc.
- Restriction on how we write programs, but not on what programs we can express
### Program with a Side Effect
Suppose Alice want to buy coffee
##### Program with a side effect
- buyCoffee -> new Cup -> call transaction credit card (with price cup) -> return cup    
##### Program without a side effect
- buyCoffee -> new Cup -> return cup and charge
- Charges -> payment processor
##### Referential transparency and substitution model
- Program is RT when we substitute the parameter with the output it will still the same
- For example: a function to sum two integer, f(2, 3) return 2 + 3 will be always same with f() 5
- Another example: modifying string will always return the same value, because string is immutable, it will create a new string for modified string
	- x = “hello”
	- r1 = x.reverse // “olleh”
	- r2 = x.reverse // “olleh”
- RT violation example: append string
	- x = new StringBuilder(“hello”)
	- r1 = x.append(“ world”) // “hello world”
	- r2 = x.append(“ world”) // “hello world world”
	- This returned not same value for r1 and r2