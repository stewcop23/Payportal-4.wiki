# Cards
There are two main types of cards in my code: Debit cards and Visa cards. I know that it should be credit cards, not visa cards, but by the time I realized this, I had already written most of the code. so every time I say *Visa* replace it with *Credit*

|Card|
|-|
|- String cardNumber <br/> - int expmonth <br/> - int expyear <br/> - int CVV|
|+ Card() <br/> + Card(String,int,int,int) <br/> + String getCardNumber() <br/> + String getExpMonth <br/> + String getExpYear <br/> + String getCVV() <br/> + String toString()|

# Debit
|Debit|
|-|
|- int ballance|
|+ Debit() <br/> + Debit(String,int,int,int,int) <br/> + boolean ccheckBallance(int) <br/> + transaction(int) <br/> + int getBallance() <br/> + deposit(int)|

# Visa
|Visa|
|-|
|- int debt|
|+ Visa() <br/> + Visa(String,int,int,int,int) <br/> + int getDebt <br/> + charge(Double) <br/> + payDebt(int) <br/> + String toString()|