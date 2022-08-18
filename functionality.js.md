"functionality.js" is the heart of the BlackJack game. From line 1 - 21 the default variables are declared and stored. Local storage is checked for any saved user balance. If it is absent the game stays with its default "playerMoney" of 500.
```javascript
function setPlayerMoney(passPlayerMoney) 
```
Anytime the "playerMoney" variable is updated, this function set the new user balance.

```javascript
function enableBts() 
```
In order to guide the user, many of the "action" buttons are disable once the user starts to make decision during the game which causes these buttons to be irrelevant for the current user status within the game.
```javascript
function showAlert(status, message, type) 
```
This function concludes all games variations. 3 arguments are passed into this function in order to determine the game outcome. "status" is an argument which explains wether the user won, lost or pushed. "message" is the data being passed to the alert box with detailed information regarding the game outcome. The "type" argument determines what Bootstrap color code the alert message will be. 

```javascript
return false;
```
This "return" concludes the current game and "showAlert()" function telling javascript to stop everything until the next user event/bet.

```javascript
function checkAces(cardObj) 
```
"checkAces() is called 10 times throughout the app. The "playerCards" object is passed to verify if the player has aces and when to apply them as a value of one or eleven. Upon this evaluation, the function return the sum of the players cards.

```javascript
function removeCards(dealerCards, playerCards)
```

Every time a card leaves the deck the "removeCards()" function runs a "for loop" through the current cards against the original set of cards. If any of these are represented within the array of cards the dealer and player currently have they are removed from the deck.

```javascript
function ckInsurance(card1, card2) 
```
"ckInsurance()" is an optional event click the user may select. This link is generated once a "for loop", within the "deal()" function determines if the dealer has a value of 10 showing once the game starts.