This is how you should write the consequences in each arc of the graph. When a token goes through an arc, all the consequences are run (see the General overview page for more information). The consequences are executed exactly once per true evaluation by the token of the boolean expression of the arc. Possibly multiple tokens goes through the same arc at the same time and all the consequences are executed in an indifferent order. 


# Overview of the consequences

A consequence of an arc can
- add, edit or remove a property or a event of the truth database
- add, edit or remove a shape of the graphics
- add a sound
- add a token to any place or remove the current token
- add, remove or edit a variable of the current token
- edit global properties

An arc can contain any number of consequences. Each one must end with `;`.

Here is an example of list of consequences :
- `add pLikePizza('Me'); add eLaunchEvent('You', 2);` adds a new property called `LikePizza` with one parameter with value `'Me'` and one event called `LaunchEvent` with two parameters with respective values `'You'` and `2`.
- `add pNewElement('value' = X + 2); edit globals('fps', 60); add toAnimation(POSITION=2);` adds a property called `NewElement` with one keyword property with key 'value' and with value `X + 2` where `X` is a variable previously evaluated by the token while it went through the arc ; then it edits the fps of the game to 60 and, finally, it adds a new token to the node with id `Animation`, this new token enters the arc with an existing evaluation of the variable `POSITION` with value 2.
- `edit grTable(id = 34 | color = '44F4F4'); add X;` edits an existing rectangle to the panel of the game and changes it colors to `'44F4F4'`, each shape has an id, this one must satisfy `id = 34` ; then it adds `X`, where `X` is an existing evaluated variable, to the current token so that, until this variable is removed, each time the token enters an arc, it enters with an existing evaluation of `X` (it will be evaluated with the current value of `X`).

# Arguments (Arithmetic expressions)

Many consequences uses evaluated arithmetic expressions as argument. Those expressions use exactly the same grammar than the arithmetical expression describe in the Boolean expressions grammar page.

# Manage properties and events

To distinguish the properties and the events, a property name starts with 'p' and an event name starts with 'e'. Then the name contains one capital letter, and then any number (including 0) of alpha numerical character. For example pIsTall, pIsGreaterThan, eMouse2Click, ... Then a property or an event contains a list of arguments and keyword arguments.

## Add a property or an event

In order to add a property or an event to the truth database, use the following expressions:
- `add pNameOfTheProperty(A1, A2, ..., An, B1 = C1, B2 = C2, ..., Bm = Cm)`, where Ai, Bi, Ci are arithmetic expressions, is interpreted as "add one property in the truth database with name NameOfTheProperty, with n arguments of value Ai and m keyword arguments such that the key is the value of Bj and the argument is the value of Cj".
- `add eNameOfTheProperty(A1, A2, ..., An, B1 = C1, B2 = C2, ..., Bm = Cm)` adds similarly an event with n arguments and m keyword arguments.

## Remove a property or an event

In order to remove a property or an event from the truth database, use the following expressions:
- `remove pNameOfTheProperty(A1, A2, ..., An, B1 = C1, B2 = C2, ..., Bm = Cm)`, where Bi are arithmetic expressions and where Ai and Ci are unnamed arguments or arithmetic expressions, is interpreted as "remove one property in the truth database with name NameOfTheProperty, with n arguments of value Ai (or is ignored if Ai is an unnamed argument) and m keyword arguments such that the key is the value of Bj and the argument is the value of Cj (or is ignored if Ai is an unnamed argument)".
- `add eNameOfTheProperty(A1, A2, ..., An, B1 = C1, B2 = C2, ..., Bm = Cm)` removes similarly an event with n arguments and m keyword arguments.

## Edit a property or an event