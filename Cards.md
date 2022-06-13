# Cards
There are two main types of cards in my code: Debit cards and Visa cards. I know that it should be credit cards, not visa cards, but by the time I realized this, I had already written most of the code. so every time I say *Visa* replace it with *Credit*

|Card|
|-|
|- cardNumber : String <br/> - expmonth : int <br/> - expyear : int <br/> - CVV : int |
|+ Card() <br/> + Card(cardNumber : String, expmonth : int, expyear : int, cvv : int) <br/> + getCardNumber() : String <br/> + getExpMonth() : String  <br/> + getExpYear() : String  <br/> + getCVV() : String <br/> + toString() : String |

# Debit
|Debit|
|-|
|- ballance : int |
|+ Debit() <br/> + Debit(cardNumber : String, expmonth : int, expyear : int,cvv : int, ballance : int) <br/> + checkBallance(ammount : int) : boolean  <br/> + transaction(ammount : int) : void <br/> + getBallance() : int <br/> + deposit(ammount : int) : void|

# Visa
|Visa|
|-|
|- debt : int |
|+ Visa() <br/> + Visa(cardNumber : String, expmonth : int, expYear : int, cvv : int, debt : int) <br/> + getDebt : int <br/> + charge(ammount : Double) : void <br/> + payDebt(ammount : int): void <br/> + toString() : String |