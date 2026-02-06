# lab 3 overview
### This file is index4.html, and it combines HTML and JavaScript to display a scoreboard and calculate player statistics.
### The HTML part builds the table and the summary area. The JavaScript reads directly from that table and updates the results on the page.

---

## ERROR 1: Logical Type on Line 32
### On line 32, the for loop that reads the table rows used the wrong comparison operator. It was looping one step too far and trying to access a row that didn’t exist in index4.html. I corrected the operator so the loop only processes valid table rows from the table body.(No index for 4 positions)

Before:

![Erro01](./images/Error1.png)

After:

![Fix01](./images/Error1fix.png)

---

## ERROR 2: Logical Type on Line 82
### On line 82, the logic for finding the highest and lowest scores was reversed. The code was using Math.min() for the highest score and Math.max() for the lowest. I corrected the static method calls so the scoreboard shows accurate results.

Before:

![Erro02](./images/Error2.png)

After:

![Fix02](./images/Error2fix.png)

---

## ERROR 3: Syntax Type on Line 86
### On lines 86 through 90, the checkWinner() function in index4.html was missing a closing curly brace. Because JavaScript requires every block to be properly closed, this syntax error prevented the script from running. Adding the brace fixed execution for the entire file.

Before:

![Erro03](./images/Error3.png)

After:

![Fix03](./images/Error3fix.png)

---

## ERROR 4: Logical Type on Line 106
### On lines 106 and 107, the while loop increased the index even though the condition required it to decrease. This created the risk of an infinite loop. I corrected the logic so the loop exits properly.

Before:

![Erro04](./images/Error4.png)

After:

![Fix04](./images/Error4fix.png)

---

## ERROR 5: Syntax Type on Line 110
### On line 110, the conditional checked a string instead of a boolean value. Since strings always evaluate as true, the condition was unreliable. I corrected it so the logic behaves as intended.

Before:

![Erro01](./images/Error5.png)

After:

![Erro01](./images/Error5fix.png)

---
---

## HTML PAGE RENDERING
### After these corrections, index4.html loads without errors, the JavaScript interacts correctly with the HTML table, and the scoreboard consistently displays accurate results.


![Erro01](./images/results.png)
