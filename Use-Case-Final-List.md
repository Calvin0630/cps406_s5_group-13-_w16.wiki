`> > AF* Additional Function`


`> 1. User accessing with phone.   `<br/>
Primary user : User<br/>
Secondary user : ATM<br/>
Trigger - the user selects the option to access their account with their phone. <br/>

Flow of Events <br/>
a. The user notice the machine, that they want to access their account with their phone. <br/>
b. The machine process the signal from the user. <br/>
c. The machines checks the ID of the user and bring back data from the data base. <br/>
d. The machine send back a panel with some personal information on the panel. (retrieved by the database)<br/>
e. The user is asked to put password in order to access the account. <br/>
f. The machine checks the password and continues to process.  <br/>


`> 2. AF: Incorrect information on NFC phone / Inactivity timeout`<br/>
Primary User : ATM<br/>
Secondary User : user <br/>
Trigger - invalid input of the user`s password. <br/>

Flow of Events.<br/>
a. The machine checks the password, compare it with the password in the database. <br/>
b. The machine signals the incorrect signal. <br/>
c. The machine sends the user with a message telling that they have inputted an invalid password. <br/>
d. The machine gives a choice whether to continue on or to exit. <br/>
d. If the user chooses to continue the process above (after e) is repeated. <br/>

`> 3. User accessing with card`<br/>
a.Ask the user for the input method.<br/>
b.After the user have selected let the user input the card.<br/>


`> 4. AF: Card read error (Such as card upside down or backwards)`<br/>
a. Tell the user about the type of the error<br/>
b.spit the Card out telling the operation was not successful and ask the user once more to input the card.<br/>


`> 5. User enters pin`<br/>
Primary User : User<br/>
Secondary User : The ATM machine that reacts to the user<br/>
Triggers - User wants to access the next step of their process, however there is security matter involved.<br/>

Flow of Events<br/>
a. The user is asked by the machine of a pin number that they have. <br/>
b. The user inputs the number, the machine make the password appear as *.<br/>
c. The user presses the next button to go to the next step.<br/>


`> 6. AF: Incorrect PIN / Inactivity Timeout`<br/>
Primary User : ATM<br/>
Secondary User : the user who inputted the wrong pin/ user who waited too long. <br/>
Triggers - the user either inputted a wrong pin number or they waited too long, so the system have terminated. <br/>

Flow of Events<br/>
a. The machine tells the user that their password is wrong. <br/>
b. The machine give a choice to the user whether to go back or to input the number again. <br/>
c. The user chooses any option to proceed. <br/>

a. The machine tells the user that their session is over, and the user have start from the beginning. <br/>
b. The machine give a choice to the user either to start again or to exit.<br/>
c. The user chooses any option to proceed. <br/>

`> 7. User withdrawing money`<br/>
Primary User : User<br/>
Secondary User : ATM<br/>
Triggers - the user press a button to get the money out of their account. <br/>

Flow of Events<br/>
a. The user presses a button to withdraw money. <br/>
b. The machine ask the user for the amount. <br/>
c. User inputs the amount of money they want. <br/>
d. The machine checks for the amount and check if it`s a valid amount (eg. multiple of 2) <br/>
e. The machine checks ahead if the users account have enough cash. <br/>
f. The machine withdraws the money. <br/>
g. The machine asks the user if they want a receipt or just to exit. <br/>
h. The user chooses their option and continues. <br/>

`> 8. AF: Invalid amount (0 or > Balance), Over account limit``<br/>
Primary user : ATM<br/>
Secondary User : User who didn't input a valid amount.<br/>
Triggers - when the user inputs invalid amount of money, from the withdrawing process. <br/>

Flow of Events<br/>
a. The machine notice the user that the amount of money that they inputted is invalid.<br/>
b. The machine ask whether to cancel out or to reenter the amount. <br/>
c. If the user reenters the amount, the above process is once again executed. <br/>



`> 10. AF: Machine capacity`


`> 11. User deposits cash`<br/>

Primary user : user<br/>

Secondary User : ATM <br/>

Triggers - the user sends signal to the machine that they want to deposit money to their account. <br/>


Flow of Events<br/>

a. The user press a button where it lets the machine know, that the deposit sequence must begin. <br/>
b. The machine send a panel to the user asking the method of their input. <br/>
c. The user selects their option and the process continues. <br/>
d. The machine send the corresponding panel to the user to continue. <br/>
e. The machine ask for the money to be inputted to the retrieving box. <br/>
f. The machine counts the money, and how much they have inputted. <br/>
g. The machines ask for a confirmation regarding the amount of money, it have counted. <br/>
h. The user confirms the amount. <br/>
g. The machine increments the data that represent the amount of money the user have in the database. <br/>
i. The machine informs the user and ask whether to exit or to do another operation. <br/>
j. The user select their option and continues on. <br/>

`> 12. User deposits cheque`


`> 13. AF: Invalid amount (0 or > Max ATM deposit)`<br/>



`> 14. Check Balance`<br/>
Primary User : user<br/>
Secondary user : ATM<br/>
Trigger - the user lets the machine know that the check balance process must be activated by pressing a button.<br/> 

Flow of Events <br/>
a. The user lets the machine know to begin the process of check balance. <br/>
b. The machine starts to search for the users matching ID in the database. <br/>
d. The machine brings back the corresponding amount of money from the database (which have the matching ID)<br/>
e. The machine send the user a panel with all of the information and displays it. <br/>
f. The machine also give the user choice to whether exit of execute another process.<br/>
h. The user checks the amount, and select one of the option to continue. <br/>


`> 15. Change PIN`


`> 16. Select Account: Allows user to select which account to draw from, chequeing savings etc.`


`> 17. Print Receipt: Prints information about user's withdrawal. Includes current balance as well as amount withdrawn.`


`> 18. Transfer Money between accounts`


`> 19. Change Display Language`


`> 20. Credit Card/Insurance/Electronic Bill Payment`


