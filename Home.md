# UNO Game 
## introduction

***

Uno is a card game that is typically played by at 2-10 players, and contains 108 cards divided as follows:\
• Numbered cards (0-9)\
• Action cards (Reverse, Skip, Draw Two)\
• Wild cards (Wild, Wild Draw Four)\
\
\
![UNO GAME GARDS IMAGE](https://upload.wikimedia.org/wikipedia/commons/thumb/9/95/UNO_cards_deck.svg/699px-UNO_cards_deck.svg.png)
## Design

***
![UML diagram](https://drive.google.com/uc?export=view&id=114_pRL5ZfwjyQC1_FEeUt-GqbOWwjxWK)

[Click Here To Open Diagram ](https://app.diagrams.net/#G1cgzsjmSGjdY5E2Oyf3rhmjolij8pCjr8)


## Design Patterns : 

***

> * _**Visitor Design Pattern :**_
> 
> In UNO game there is a rule for each type of cards, for example if the current card is a number card\
> you can not put any card above, it should have the same number or the same color or wild action card\ 
> and so on for each type.\
> So here I decided to use visitor design pattern that will validate that the card which the player picked\
> to play can be played with current card and named the visitor ValidCardToPlayVisitor: \
> ![ValidCardToPlayVisitor class](https://drive.google.com/uc?export=view&id=1xnPP3kP2O4XP-0aDHWrO_5h6TJF_Sf97)\
> Also, after validating the card, if it is valid to play there is actions that should be done if you played it\
> so I have also implement CardPlayVisitor to handle this .\
> ![CardPlayVisitor class](https://drive.google.com/uc?export=view&id=1fPjE36w-nvEL6fMbSY7-4XOpFeYyC8MB)

> * _**Observer Design Pattern :**_
> In Card Games player should be aware of cards in his hand and current top card( or we can say game status) 
> after each move, so I have used observer design pattern to notify each player with current game status after
> each move.
> 
> ![Observer class](https://drive.google.com/uc?export=view&id=1WkY7XAvIKzD1AxeihYEuBFjshhzDq8GU) \
> ![Player class](https://drive.google.com/uc?export=view&id=1mWJMWABfwQCnp7mqgVi7E3TLcDpA-88g)  \
> ![Subject class](https://drive.google.com/uc?export=view&id=1_XeqQLQMFnDyD8AY0lcVi0F_Q45Kq89R)  \
> ![Game class](https://drive.google.com/uc?export=view&id=1P396FsaMntvtAJFnjE0WWfU2_JDn-hYz)  

> * _**Factory Design Pattern :**_
>
> for initializing new cards in different types in UnoCardSet I have used Factory Design pattern \
>
> like this : \
> ![UnoCardSet initializing](https://drive.google.com/uc?export=view&id=1qu_lW7MlIRwK_vVwt6sS5FjOFzsI-kAw) \

## Effective Java items I focused on:

***
> * **Item 1 : "Consider static factory methods instead of constructors"**  \
In UnoGame class I fount it useful to use use static factory method instead of public constructor so I can 
receive the parameter and validate it then pass to constructor. 


> * **Item 4 : "Avoid creating unnecessary objects."**  \
I did Avoid using unnecessary object, all object I have used it meant to be there.


> * **Item 8 : "Prefer interfaces to abstract classes"**  \
I have preferred using interfaces instead of abstract classes in my code except for classes that I had to use abstract in because I have variables I did not wanted it to be final.



> * **Item 9 : "Prefer try-with-resources to try-finally"**  \
I have used try-with-resources for to close Scanner instead of try-finally.


> * **Item 12 : "Always override toString"**  \
I have override toString method in most of classes, and made it mandatory in some classes like GameStatus.

## Clean Code principles focused on:

> * **Meaningful Names**
> all names in have used in my code is descriptive and means what it really do 

> * **No long list of parameters in methods** 
>I have avoid using multiple parameters in methods, instead I have used Objects 

> * **methods should do one thing** 
>I have implemented methods to do only one thing 

> * **avoided using comments** 
>instead of writing comments I have made my methods and variables clear so It doesn't need any comment to describe.

> * **Use exceptions rather than return codes** 
>instead of returning Boolean values I have used throw Exception when there is something wrong so I can handle it better.

>* **do not return null or pass null** 
>I did not use null return in my code.

>* **avoid magic numbers**
> I have created Constants class instead.


>* **return as early as possible**

>* **Higher cohesion and Less Coupling**


## SOLID principals : 
> **SRP : Single Responsibility Principle** \
> \
> in my code the cohesion is high and every method do one single thing also my classes \
>for example, card player class is focusing on the player hand only \
>also CardSet class have only initialize cards and set cards methods and so on.


>**OCP : Open Closed Principle**
> \
> my code is open for extension and closed to modification,\
>for example if you need to add new Card type you just add the class then add it to card set and the rule for this card in visitor. \
>also if you need to make new uno game rules you can just add your visitor to put your rules in.


>**LSP : Liskuv Substitution Principle**
>\
>Objects in my Code is replaceable with their subtypes, UnoGame class is built with Player abstract class, \
>and in Game Driver I have define it as UnoPlayer that extends Player.


>**ISP : Interface Segregation Principle**
>\
>interfaces in my code have only important methods that every client should and need to use them.\
>like CardSet Interface, GameStatus and player.

>**DIP : Dependency Inversion Principle**
>\
>my code is depending on abstraction for  software components.
 

