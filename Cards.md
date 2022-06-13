# Cards
There are two main types of cards in my code: Debit cards and Visa cards. I know that it should be credit cards, not visa cards, but by the time I realized this, I had already written most of the code. so every time I say *Visa* replace it with *Credit*

|Card|
|-|
|- cardNumber : String <br/> - expmonth : int <br/> - expyear : int <br/> - CVV : int |
|+ Card() <br/> + Card(String,int,int,int) <br/> + getCardNumber() : String <br/> + getExpMonth : String  <br/> + getExpYear : String  <br/> + getCVV() : String <br/> + toString() : String |

# Debit
|Debit|
|-|
|- ballance : int |
|+ Debit() <br/> + Debit(String,int,int,int,int) <br/> + checkBallance(int) : boolean  <br/> + transaction(int) : void <br/> + getBallance() : int <br/> + deposit(int) : void|

# Visa
|Visa|
|-|
|- debt : int |
|+ Visa() <br/> + Visa(String,int,int,int,int) <br/> + getDebt : int <br/> + charge(Double) : void <br/> + payDebt(int): void <br/> + toString() : String |