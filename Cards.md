# Cards
There are two main types of cards in my code: Debit cards and Visa cards. I know that it should be credit cards, not visa cards, but by the time I realized this, I had already written most of the code. so every time I say *Visa* replace it with *Credit*

## Attributes
All cards have the attributes
* Number
* expiryMonth
* expiryYear
* CVV
## Card()
Creates a card. all of the attributes are generated randomly.
# Debit
Very similar to `Card`, but it also has a balance, and this balance can be changed to reflect the funds of the user on this specific card.

## checkBallance(int)
returns a boolean value that is true if the card's balance exceeds the input.
# Visa
very similar to `Debit` except balance has been replaced by debr