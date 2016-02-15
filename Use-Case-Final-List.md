`> > AF* Additional Function`


`> 1. User accessing with phone.   `<br/>
Brief Description : User wants to access their account through phone.<br/>
Primary user : User<br/>
Secondary user : ATM<br/>
Trigger - the user selects the option to access their account with their phone. <br/>

Flow of Events <br/>
a. The user places their phone against the NFC reader of the ATM. <br/>
b. The machine reads information from the user's phone. <br/>
c. The machines checks the ID of the user and retrieves data from the data base. <br/>
d. The machine displays basic personal information of the user on screen. (retrieved by the database)<br/>
e. The user is prompted for their password in order to access the account. <br/>
f. The machine checks the password and continues to process.  <br/>

Postconditions: User must have a phone and the ATM can't be in a busy state where it cannot process the signal from the user. <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee]: User is granted permission to access their account through phone. <br/>

Failure Postcondition(s) [a.k.a. the Minimal Guarantee] :User cannot access the account by phone<br/>

Extension Points:None<br/>

`> 2. AF: Incorrect information on NFC phone / Inactivity timeout`<br/>
Brief Description : This User Case describes the Incorrect Information process<br/>
Primary User : ATM<br/>
Secondary User : User <br/>
Trigger - invalid input of the user`s password. <br/>

Flow of Events.<br/>
a. The machine compares the password with the password in the database. <br/>
b. The machine identifies the input password as incorrect. <br/>
c. The machine sends the user with a message telling that they have inputted an invalid password. <br/>
d. The machine gives a choice whether to continue on or to exit. <br/>
d. If the user chooses to continue the process above (after e) is repeated. <br/>

Special Requirements : none<br/>
Preconditions: the user must input a wrong Password from his phone, also the ATM machine have successfully compare the two passwords. One from the database and the other from the user. <br/>
Postconditions<br/>

Success Postcondition(s) [a.k.a. the Success Guarantee]: the user is successfully as whether if they want to exit or to retry entering the password.<br/>

Failure Postcondition(s) [a.k.a. the Minimal Guarantee]: the user is not asked whether if they want to exit or to retry. And the ATM machine does not make any progress<br/> 

Extension Points: none <br/> 



`> 3. User accessing with card`<br/>
Brief Description : User wants to access their account through card.<br/>
Primary User : User 
Secondary User : ATM 
Trigger : User sends a signal to the ATM indicating that he wants to access his account through card <br/>

Flow of events <br/>
a.The user selects the option, to access their account though card. <br/>
b. The machine process the signal the returns the corresponding panel to the main frame.<br/>
c. The user is asked to input the card of their choice into the machine. <br/>
d. The machine reads the users card and processes it. <br/>
e. If there are no errors then the user is presented with a welcome panel, that contains all of the options they can perform. <br/>

Special Requirements: none <br/>
Preconditions : User must have the card ready, ATM must not be busy and be ready to process the signal from the user <br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : the user is granted access to their account by card.<br/> 
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : the user cannot access their account by card. <br/>
Extension Points: none<br/>






`> 4. AF: Card read error (Such as card upside down or backwards)`<br/>
Brief Description : This User Case describes the Card Read Error process and it is called from the card reading process when there is an error. <br/>
Primary User : ATM <br/>
Secondary User : User<br/>
Triggers : User inputs the card in wrong direction  <br/> 

a. After the machine reads the users card it notices an error. <br/>
b. The machine sends an error signal to the main system. <br/>
c. The main system, returns an panel with, possible solutions regarding to that particular error. <br/>
d. The user is presented with an panel that contains the information regarding the error<br/>
b. The machine dispenses the user's card and displays a message on screen to try again.<br/>
c. The display returns to the start screen<br />

Special Requierments : none <br/>

Preconditions : the user must have inputted the card in wrong direction and ATM machine must not be busy, in order to process the error <br/>

Postconditions<br/>

Success Postcondition(s) [a.k.a. the Success Guarantee]:The user is successfully asked from the ATM machine whether if they want to exit or try inputting the card again.<br/>

Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : The user is not asked whether to exit or to try it again, because the ATM machine was not successful with processing the error signal. <br/>

Extension points : none <br/>




`> 5. User enters pin`<br/>
Brief Description : This User case describes a situation where the user wants to input their PIN number. <br/>
Primary User : User<br/>
Secondary User : ATM<br/>
Triggers - User wants to access the next step of their process, however there is security matter involved.<br/>

Flow of Events<br/>

a. The user chooses an option that requires a security verification. <br/> 
b. The machine receives a signal from the user panel, and returns a panel with a location for PIN number. <br/>
c. The user is prompted for their PIN number. <br/>
d. As the user inputs the number, the machine masks each character as * on screen.<br/>
e. The user presses the next button to go to the next step.<br/>
f. The machine compared the two PIN number and check whether if they match or not. The one that the user have inputted and the one in the database. <br/>
g. If there are no errors then the user is presented with the next screen. <br/>

Postconditions: User must have choose an option where they need security verification. <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee]: User is granted permission to access the next step. <br/>

Failure Postcondition(s) [a.k.a. the Minimal Guarantee] :User cannot access to the next step.<br/>

Extension Points:None<br/>

`> 6. AF: Incorrect PIN / Inactivity Timeout`<br/>
Brief Description : This User case describes a situation where user input an incorrect PIN or user's session time have ran out. <br/>
Primary User : ATM<br/>
Secondary User : the user who inputted the wrong pin/ user who waited too long. <br/>
Triggers - the user either inputted a wrong pin number or they waited too long, so the system have terminated. <br/>

Flow of Events<br/>
a. The machine compares the two PIN number one received by the user and the other the one in the database. <br/>
b. The machine sends a error signal to the main system, indicating an error.<br/>
c. The main system returns a panel, that corresponds to the indicated error. <br/>
d. The user is presented by the panel, that gives them the option whether to input the number again or exit out. <br/>
e. The user chooses any option to proceed. <br/>

a. The machine's session time sends a signal to the main system, tell it that the user time have expired. <br/>
b. The machine tells the user that their session is over, and the user have start from the beginning. <br/>
c. The machine give a choice to the user either to start again or to exit.<br/>
d. The user chooses any option to proceed. <br/>

Special Requirements : none <br/>

Preconditions : the user must have inputted a wrong PIN number or have used all of their session time. <br/>

Post conditions<br/>

Success Post condition(s) [a.k.a. the Success Guarantee]:The user is either successful at inputting the PIN number or start from the beginning. <br/>
Failure Post condition(s) [a.k.a. the Minimal Guarantee] : The user is not able to retry at inputting the number or start from the beginning. <br/>

Extension points : none <br/>

`> 7. User withdrawing money`<br/>
Brief Description : This User case describes a situation where the user withdraws money from their account. <br/>
Primary User : User<br/>
Secondary User : ATM<br/>
Triggers - the user press a button to get the money out of their account. <br/>

Flow of Events<br/>
a. The user presses a button to withdraw money. <br/>
b. The machine displays all available accounts to withdraw money from. <br />
c. The user selects an account.
d. The machine displays preset withdraw amounts as well as a custom option. <br/>
e. The user either selects a preset or custom and inputs the amount of money they want. <br/>
f. The machine checks for the amount and whether it is a valid amount (eg. multiple of 10) <br/>
g. The machine checks if the withdraw amount is greater than the account total and if not, continues. <br/>
h. The machine withdraws the money. <br/>
i. The machine asks the user if they want a receipt or to exit. <br/>
j. The user chooses their option and the ATM either exits or prints a receipt then exits. <br/>

Special Requirements: none <br/>
Preconditions : User has accessed their account through NFC or card and PIN login procedure. <br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : the user withdraws a valid amount of money.<br/> 
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : the user cannot withdraw any money. <br/>
Extension Points: none. <br/>

8.  AF: Invalid amount (0 or > Balance)<br/>
`> 8. AF: Invalid amount (0 or > Balance)<br/>
Brief Description : This User case describes the process where the user enters an invalid withdrawal amount. <br/>
Primary user : User<br/>
Secondary User : ATM System<br/>
Triggers - when the user inputs invalid amount of money during the withdrawing process. <br/>
Flow of Events<br/>
a. The amount entered is either not divisible by available bills, greater than balance, greater than account limit.<br/>
b. An error is displayed to the screen with an option to either return to previous screen. Special Requirements: none <br/>
Preconditions : User has accessed their account through NFC or card and PIN login procedure, and is in withdraw window<br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : The user is returned to Withdrawal Screen <br/>
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : the user cannot withdraw any money. <br/>

Extension Points: none <br/>



`> 9. User deposits cash`<br/>
Brief Description : This User case describes a situation where user deposit cash<br/>
Primary user : User<br/>

Secondary User : ATM <br/>

Triggers - the user selects the Deposit option. <br/>


Flow of Events<br/>

a. The user selects the option to deposit money. <br/>
b. The machine displays the user's accounts and prompts the user to select which account to deposit into.<br />
c. The machine send a panel to the user asking the method of their input. <br/>
d. The user selects their option and the process continues. <br/>
e. The machine displays the corresponding panel to the user. <br/>
f. The machine ask for the money to be inputted to the retrieving box. <br/>
g. The machine counts the money, and how much they have inputted. <br/>
h. The machines ask for a confirmation regarding the amount of money. <br/>
i. The user confirms the amount. <br/>
j. The machine adds the amount to the user's account. <br/>
k. The machine informs the user and ask whether to exit or to do another operation. <br/>
l. The user select their option and continues on. <br/>

Special Requirements: none <br/>
Preconditions : User has accessed their account through NFC or card and PIN login procedure and have the money to deposit<br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : the user is successful at depositing the money.<br/> 
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : the user is not succesful at depositing their money. <br/>
Extension Points: none. <br/>


`> 10. User deposits cheque`<br/>
Brief Description : The operation of the ATM system in the case of user depositing by cheque.<br/>
Primary Actor: User<br/>
Secondary Actor: ATM System<br/>
Trigger: User has selected to deposit a cheque.<br/>

Flow of events:<br/>
a.  User has selected to deposit by cheque.<br/>
b.  System prepares for insertion of cheque.<br/>
c.  System takes in cheque.<br/>
d.  Using interior hardware (camera) and recognition software, gets amount represented by cheque.<br/>
    May have error.<br/>
e.  Confirms with user amount on cheque.<br/>
    Either correct, or error.<br/>

Special Requirements: none <br/>

Pre-conditions: User has passed verification phase and while in deposit menu, has selected method of cheque.<br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : Amount is deposited into account.<br/>
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] :Cheque is returned with error message on screen, prompting user to try again.<br/>
Extension Points: none. <br/>

Special Requirements : The user has cash to deposit into account <br/>
Preconditions: The user has selected the “Deposit Cash”<br/>
Postconditions<br/>
Success Postcondition(s) [a.k.a. the Success Guarantee]: The ATM has successfully collected the correct amount of cash set by the User and has then updated the User's selected account by the correct amount.<br/>
Failure Postcondition(s) [a.k.a. the Minimal Guarantee]: The ATM was unable to get a specified amount and times out. User's bank account is not updated by any amount and any cash provided is returned to the user.<br/> 
Extension Points: none <br/>

`> 11. Check Balance`<br/>
Brief Description : This User case describes the situation where user wants to check the balance of their account<br/>
Primary User : User<br/>
Secondary user : ATM<br/>
Trigger - the user selects the Check Balance option.<br/> 

Flow of Events <br/>
a. The user selects the Check Balance option. <br/>
b. The machine starts to search for the users matching ID in the database. <br/>
d. The machine brings back the corresponding amount of money from the database (which have the matching ID)<br/>
e. The machine send the user a panel with all of the information and displays it. <br/>
f. The machine also give the user choice to whether exit of execute another process.<br/>
h. The user checks the amount, and select one of the option to continue. <br/>

Special Requirements: none <br/>

Pre-conditions: User has passed verification phase and check the option to check the balance.<br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : User successfully check their account.<br/>
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : User is not successful at checking their account and taken back to the main screen.<br/>
Extension Points: none. <br/>

Special Requirements : The user has a cheque  to deposit into account <br/>
Preconditions: The user has selected the “Deposit Cheque” option<br/>
Postconditions<br/>
Success Postcondition(s) [a.k.a. the Success Guarantee]: The ATM has successfully scanned the correct amount indicated on the cheque and confirmed by User. The ATM has then updated the User's selected account by the correct amount.<br/>

Failure Postcondition(s) [a.k.a. the Minimal Guarantee]: The ATM was unable to get a specified amount from the cheque or the amount found on the cheque was not confirmed by the user. User's bank account is not updated by any amount.<br/> 
Extension Points: none <br/>


`> 12. Change PIN`<br/>
Brief Description : This User case describes the situation where the user wants to change the PIN number <br/>
Primary User : User <br/>
Secondary users: the machine<br/>
triggers: the user decides to change their pin.<br/>

Flow of events:<br/>
a. the user selects the options menu from the main screen.<br/>
b. the user selects change pin from the list of options<br/>
c. the user is prompted to enter their current pin<br/>
d. the user must enter their new pin.<br/>
e. the user is prompted to re enter their pin<br/>
f. the user is then shown a confirmation screen with an option to go back to the main menu<br/>
g. the machine updates the database.<br/>

Special Requirements: none <br/>

Pre-conditions: User has passed verification phase and check the option to change their password.<br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : User successfully at changing their password.<br/>
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : User is not successful at changing their password and taken back to the main screen.<br/>
Extension Points: none. <br/>


`> 13. Select Account: Allows user to select which account to draw from, chequeing savings etc.`<br/>
Brief Description : This User case describes the situation where they get the option to choose between differents account<br/>
Primary User : User<br/>
Secondary users: the machine.<br/>
triggers: the user selects the option to switch between their accounts.<br/>

Flow of events:<br/>
a. the user is shown a list of accounts associated with their card.<br/>
b. once the user selects the account they are given the option to withdraw or deposit money.<br/>


Special Requirements: none <br/>

Pre-conditions: User has passed verification phase and have multiple accounts where they can choose from.<br/>
Postconditions <br/>
Success Postcondition(s) [a.k.a. the Success Guarantee] : User successfully change the default account<br/>
Failure Postcondition(s) [a.k.a. the Minimal Guarantee] : User is not successful at changing the account and taken back to the main frame.<br/>
Extension Points: none. <br/>


'>14. Print Receipt: Prints information about user's withdrawal. Includes current balance as well as amount withdrawn.<br/>
Brief Description : This User case describes the situation where the machine prints out a information regarding the users balance.<br/>
Primary User : User <br/>
Secondary users: the machine<br/>
triggers: the user selects the option to print a receipt<br/>
Flow of events:<br/>
a. User selects an option where they receives a receipt. <br/>
b. The machine reads the signal and sends it to the main system.<br/>
c. the machine creates a formatted string that includes all of the relevant information (ie. date, withdrawal amount, current balance)<br/>
d. the machine sends the string to printer.<br/>
e. the receipt is printed.<br/>
f. the user receives the receipt and proceeds on. <br/>

Special Requirements : none <br/>
Preconditions : The user must have enough money to send and the account must exist.<br/>

Postconditions 
Successful Post conditions : The user is presented with a message telling them that the money was succesfully sent.<br/>
Failure Post conditions : The user is not presented with the message and the transfer fails.<br/> 
Extension Points : none <br/>


`> 15. Transfer Money between accounts`<br/>
Brief Description : This User case describes a situation where the user wants to transfer money between two accounts. <br/> 
Primary User : User <br/>
Secondary User : ATM <br/>
Triggers : In the main frame the user selects the option to send money to another account. <br/>

Flow of Events<br/>
a. The user selects the option to send money to another account. <br/>
b. The machine gets that information and process it, returns a corresponding panel to the main frame.<br/>
c. The user inputs the account number of which they want to send the money to. <br/>
d. The machine check if that account exist and returns the next panel.<br/>
e. The user inputs the amount of money they want to send <br/>
f. The machine checks if there are enough amount of money in the users account if there are no error, then subtract the amount of money from the users account and add that amount to the given account.<br/>
g. The machine sends a success message back to the main frame<br/>

Special Requirements : none <br/>
Preconditions : The user must have enough money to send and the account must exist.<br/>

Postconditions 
Successful Post conditions : The user is presented with a message telling them that the money was succesfully sent.<br/>
Failure Post conditions : The user is not presented with the message and the transfer fails.<br/> 
Extension Points : none <br/>


`> 16. Change Display Language`<br/>
Brief Description : This User case describes the change display language process, and it is called from the main frame when the user presses the corresponding button. <br/>

Primary user : User <br/>
Secondary User : ATM <br/>
Triggers :in the main frame user chooses the correct button to change the language display option and that signal is successfully processed to the ATM machine. <br/> 

Flow of Events <br/>
a. From the main frame the user selects the option to change the language.<br/>
b. The machine receives the signal and returns the corresponding panel back to the main frame.<br/>
c. The user selects the language of their choice and returns the signal back to the user.<br/> 
d. The machine receives the signal and find the corresponding data that are represented by the language of the users choice from the database. <br/>
f. The user is presented a new main frame with the language of their choice.<br/>

Special Requirements : none <br/>
Preconditions : the user must have a preference for a language, and the machine cannot be in a busy state in order to process the signal.<br/>

Postconditions 
Successful Postconditions : The user is presented with the operating system with the language of their choice.<br/>
Failure Postconditions : The user is not presented with the operating system of their choice and the ATM makes no progress.<br/> 

Extension Points : none <br/>
`> 17. Credit Card/Insurance/Electronic Bill Payment`<br/>
Brief Description : This User case describes the general payment process. This use case is called from the ATM machine when the user chooses the correct responding button. <br/>
Primary Actors : User <br/>
Secondary Actor : ATM <br/>
Trigger : User selects an option to pay a certain bill by the ATM and not physically. <br/>
Flow of Events 
a. The User selects the option to pay bill from the main screen <br/>
b. The machine gives a list of choice, of what kins of bill that they can pay.<br/> 
c. The user selects on of the options from the list. <br/>
d. The machine process that signal and returns a corresponding panel to the main frame.<br/>
e. The user is asked to put in a amount they they want to pay and to press OK after. 
f. The machine gets the OK signal and process the information, such as if the user have the right amount of money in their account <br/>
g. If no error the machine successfully transfers the money to the other account, and prints out the done panel to the main frame. <br/>

Special Requirements : none <br/>

Preconditions : There must be an account where the user can send money to. <br/>

Postconditions

Success Postconditions : The user succesfully transfer the amount of money to the account they wanted. <br/>
Failure Postconditions : The user was not able to send the money to the other account, because there was an error with one of the processing procedure<br/>

Extension Points : none<br/> 