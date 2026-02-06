# Lab 3 — Troubleshooting & Debugging Log  
**Project:** SingleA Armageddon  
**Team:** Mark, Hasan, Peter, Ruben  
**Lab:** Debugging & Troubleshooting  
**Method Used:** SEM + RE²V  

---

## Debugging Strategy Overview

For each file, we followed this structured process:

- **S (See):** Run the program and observe the exact error message.
- **E (Explain):** Identify the type of error (syntax, runtime, logic).
- **M (Modify):** Apply a minimal targeted fix.
- **R (Re-run):** Execute the file again.
- **E² (Evaluate):** Confirm behavior improved or moved forward.
- **V (Verify):** Confirm final correct execution and expected output.

We fixed syntax errors first (fatal), then runtime errors, then logic errors.

---

# SECTION 1 — python_app4.py (Ruben)

## Test Setup

**Input File:** `numbers.txt`

Contents:
- 55  
- 0.25  
- 50.25  
- 85  

Expected:
- Total = 190.5  
- Average = 47.625  

Note: Script reads `numbers.txt` directly from working directory.

---

ERROR #1 (Type Logic): Line 16  
Incorrect numeric casting in read_numbers()

Description:  
The code was converting file input to integers using int().  
This causes decimal values (e.g., 0.25, 50.25) to be rejected or truncated.

1. Original Code:

![Error1](./image/error1.png)

Problem:  
num = int(stripped)

The program expected to handle decimal values but forced integer conversion.

2. Fix:

![Fix1](./image/fix1.png)

Corrected Code:
num = float(stripped)

Justification:  
Using float() allows both integers and decimal values to be processed correctly.

Verification Result:  
Program successfully processed:
55  
0.25  
50.25  
85  

Total: 190.5  
Average: 47.625  

No errors thrown.


ERROR #2 (Type Logic): Line 31  
Incorrect denominator used in average calculation within calculate()

Description:  
The code was dividing the total by 0 instead of dividing by the number of elements in the list.  
Dividing by zero is mathematically invalid and causes a runtime error in Python.

1. Original Code:

![Error2](./image/error2.png)

Problem:  
avg = total / 0  

The program attempted to divide the total by zero rather than by the count of values in the list.

2. Fix:

![Fix2](./image/fix2.png)

Corrected Code:  
avg = total / len(numbers)

Justification:  
The mathematical formula for average is sum ÷ count.  
len(numbers) correctly returns the number of elements in the list.  
The function also includes a guard clause that prevents division when the list is empty.

Verification Result:  
Program successfully calculated:

55  
0.25  
50.25  
85  

Total: 190.5  
Average: 47.625  

No runtime errors occurred.  
Execution completed successfully.


ERROR #3 (Type Syntax): Line 85  
Missing colon after else statement in loop block

Description:  
The else statement in the loop was missing a colon (:).  
In Python, conditional blocks require a colon to define the start of a code block.

1. Original Code:

![Error3](./image/error3.png)

Problem:  
else  

The else statement was missing the required colon.  
This caused a SyntaxError and prevented the program from executing.

2. Fix:

![Fix3](./image/fix3.png)

Corrected Code:  
else:

Justification:  
Python requires a colon after control statements such as if, elif, else, for, and while.  
Adding the colon restores proper block structure and allows the program to execute.

Verification Result:  
Program executed successfully past the loop block.  
No SyntaxError occurred after correction.



ERROR #4 (Type Logic): Line 92  
Incorrect counter update inside while loop

Description:  
The while loop was incrementing the counter instead of decrementing it.  
This caused the loop condition (counter >= 0) to never become false.

1. Original Code:

![Error4](./image/error4.png)

Problem:  
counter += 1  

The loop condition was:
while counter >= 0

But the counter was increasing instead of decreasing.  
This would cause an infinite loop unless manually interrupted.

2. Fix:

![Fix4](./image/fix4.png)

Corrected Code:  
counter -= 1

Justification:  
To exit the loop properly, the counter must move toward the stopping condition.  
Since the loop continues while counter >= 0, the value must decrease each iteration.  
Using counter -= 1 ensures the loop eventually terminates.

Verification Result:  
Loop executed as expected:

Counter is 3  
Counter is 2  
Counter is 1  
Counter is 0  

Loop terminated correctly without running indefinitely.



ERROR #5 (Type Syntax): Line 97  
Missing colon after function definition in flawed_function()

Description:  
The function definition for flawed_function was missing a colon (:).  
Python requires a colon at the end of function definitions to begin the indented block.

1. Original Code:

![Error5](./image/error5.png)

Problem:  
def flawed_function(x, y)

The function header did not include the required colon.  
This caused a SyntaxError and prevented the program from running.

2. Fix:

![Fix5](./image/fix5.png)

Corrected Code:  
def flawed_function(x, y):

Justification:  
Python requires a colon after function definitions to define the start of the function body.  
Adding the colon restores proper syntax structure and allows execution to continue.

Verification Result:  
Program executed successfully past the function definition.  
No SyntaxError occurred after correction.



ERROR #6 (Type Logic): Line 114  
Condition used a string instead of a Boolean value

Description:  
The variable flag was assigned a string value ("yes") instead of a Boolean value.  
While non-empty strings evaluate as True in Python, this is not proper Boolean usage and reduces clarity.

1. Original Code:

![Error6](./image/error6.png)

Problem:  
flag = "yes"  

The condition relied on Python’s truthy evaluation of non-empty strings instead of using an explicit Boolean value.

2. Fix:

![Fix6](./image/fix6.png)

Corrected Code:  
flag = True

Justification:  
Boolean conditions should use explicit True or False values for clarity and correctness.  
Using True makes the intent of the condition clear and avoids relying on implicit truthiness.

Verification Result:  
Program executed successfully.  
"Flag is truthy" printed as expected.  
No ambiguity in condition logic.



