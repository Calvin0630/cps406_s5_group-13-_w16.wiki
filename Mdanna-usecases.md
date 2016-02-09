Use Cases

<h4>1 Withdraw Money</h4>
**Desc**: This use case describes the withdrawal process<br />
**Actors**:User (Primary) and System(Secondary)<br />
**Trigs**:User selects the withdrawal option from the operations screen to start this use case.<br />
**Flow of Events**
* SYSTEM prompts for card/taps for NFC
* USER puts card in slot/taps for NFC
* SYSTEM prompts for PIN
* USER enters PIN
* System shows all operation options
* USER presses "Withdraw"
* SYSTEM asks which account
* USER selects account
* SYSTEM asks amount, gives presets (10, 20, 40, 60, 80, CUSTOM)
* USER selects option (if CUSTOM then dialog box opens for USER to enter number)
* SYSTEM checks if enough total > withdraw_amount if yes give money/ask if receipt wanted, exit if no dialog error box, go back to option screen for withdraw<br />
<br />**Special Requirements**: None
<br />**Preconditions**: 
<br />**Success Postconditions**:
<br />**Failure Postconditions**:
<br />**Extension Points**:
<h4>2 Transfer Money</h4>
**Desc**: This use case describes the money transfer process<br />
**Actors**:User (Primary) and System(Secondary)<br />
**Trigs**:User selects the transfer option from the operations screen to start this use case.<br />
**Flow of Events**
* SYSTEM prompts for card/taps for NFC
* USER puts card in slot
* SYSTEM prompts for PIN
* USER enters PIN
* System shows all operation options
* USER presses "transfer"
* SYSTEM asks which account to take from
* USER selects account
* SYSTEM asks which account to transfer to
* USER selects account
* SYSTEM asks amount, gives presets (10, 20, 40, 60, 80, CUSTOM)
* USER selects option (if CUSTOM then dialog box opens for USER to enter number)
* SYSTEM checks if enough total > withdraw_amount if yes give money/ask if receipt wanted, exit if no dialog error box, go back to option screen for withdraw
* SYSTEM asks if USER wants to do anything else
* USER selects "no"
* SYSTEM gives back card, returns to card prompt


<br />**Special Requirements**: None
<br />**Preconditions**: 
<br />**Success Postconditions**:
<br />**Failure Postconditions**:
<br />**Extension Points**:

<h4>3 Deposit Cheque</h4>
**Desc**: This use case describes the depositing process<br />
**Actors**:User (Primary) and System(Secondary)<br />
**Trigs**:User selects the deposit option from the operations screen to start this use case.<br />
**Flow of Events**
* SYSTEM prompts for card
* USER puts card in slot/taps for NFC
* SYSTEM prompts for PIN
* USER enters PIN
* SYSTEM shows all operation options      
* USER presses "Deposit Cheque"
* SYSTEM prompts USER to enter cheque in envelope into slot
* USER places envelope in slot
* SYSTEM asks if USER wants to do anything else
* USER selects "no"
* SYSTEM gives back card, returns to card prompt


<br />**Special Requirements**: None
<br />**Preconditions**: 
<br />**Success Postconditions**:
<br />**Failure Postconditions**:
<br />**Extension Points**:
   
<h4>4 Change Language </h4>
**Desc**: This use case describes the change language process<br />
**Actors**:User (Primary) and System(Secondary)<br />
**Trigs**:User selects the change language option from the operations screen to start this use case.<br />
**Flow of Events**
* SYSTEM prompts for card 
* USER puts card in slot/taps for NFC
* SYSTEM prompts for PIN
* USER enters PIN
* SYSTEM shows all operation options   
* USER presses "Change Language"
* SYSTEM gives options for other languages
* USER selects a language
* SYSTEM goes back to operation options


**Special Requirements**: None
<br />**Preconditions**: 
<br />**Success Postconditions**:
<br />**Failure Postconditions**:
<br />**Extension Points**:

<h4>5 Check amount in account(s)</h4>
**Desc**: This use case describes the check amount process<br />
**Actors**:User (Primary) and System(Secondary)<br />
**Trigs**:User selects the check amount option from the operations screen to start this use case.<br />
**Flow of Events**
* SYSTEM prompts for card 
* USER puts card in slot/taps for NFC
* SYSTEM prompts for PIN
* USER enters PIN
* SYSTEM shows all operation options   
* USER presses "Check Account"
* SYSTEM lists all accounts USER has
* USER selects chequing/savings/etc.
* SYSTEM prints amount to screen/receipt
* SYSTEM asks if USER wants to do anything else
* USER selects "no"
* SYSTEM gives back card, returns to card prompt
<br />**Special Requirements**: None
<br />**Preconditions**: 
<br />**Success Postconditions**:
<br />**Failure Postconditions**:
<br />**Extension Points**:

<h4>6 Credit Card/Insurance/Electronic Bill Payment</h4>
**Desc**: This use case describes the bill paying process<br />
**Actors**:User (Primary) and System(Secondary)<br />
**Trigs**:User selects the pay bill option from the operations screen to start this use case.<br />
*Flow of Events*
* SYSTEM prompts for card 
* USER puts card in slot/taps for NFC
* SYSTEM prompts for PIN
* USER enters PIN
* SYSTEM shows all operation options   
* USER presses "Pay Bill"
* SYSTEM lists all accounts associated with USER
* USER selects account to pay off (credit card/insurance/bill)
* SYSTEM lists amount owed and shows textfield for USER to enter amount to pay
* USER enters amount to pay and hits "OK"
* SYSTEM checks bank account amount > bill amount if so then proceed to ask USER if they want to do anything else, otherwise error screen displays "Insufficient funds, please select other account" and returns to previous screen
* SYSTEM exits
<br />**Special Requirements**: None
<br />**Preconditions**: 
<br />**Success Postconditions**:
<br />**Failure Postconditions**:
<br />**Extension Points**: