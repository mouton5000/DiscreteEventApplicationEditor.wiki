This is how you should write the boolean and consequences expressions in each arc of the graph.

# Boolean expressions

The boolean expression of the arc is read and interpreted by the tokens in the input node at the current frame. The true-false value of the expression depends on what is true and what is false at the current frame. The "what" is called a property or an event (see the corresponding sections).

For example, if we know that I like pizza and you do not, then we have one property, pLikePizza, telling us who likes pizza. The following expressions should be interpreted this way :  
- "pLikePizza('me')" should be true
- "pLikePizza('me') and pLikePizza('you')" should be false
- "pLikePizza('me') or pLikePizza('you')" should be true

Warning : note that the keywords have no capital letter.

## true-false
In the expressions, you can use "true" and "false" directly. Obviously :
- `true` is interpreted as true
- `false` is interpreted as false

## Boolean operators
You can also use classic boolean operators : and, or, not.

If E1 and E2 are two boolean expressions, then:
- `E1 and E2` is true if and only if E1 and E2 are true
- `E1 or E2` is true if and only if E1 or E2 is true
- `not E1` is true if and only if E1 is false

## Arguments (Arithmetical expressions)

Some operators uses arguments. Those arguments may be constants, variables or mathematical expressions.

### Constants arguments 

Those arguments may be :
 - positive integers ; 0, 1, 49
 - positive floats : 0.1, 12.34
 - strings surounded by two simple quotes ; 'something' (containing anything but a single quote, no escaping is currently possible)
 - mathematical constants : 'pi' or 'e'

### Variables

A variable is described by a name with capital letters, digits or an underscore. It has to begin with a capital letter. For example : X, Y23, ThisIsAVariable, THIS_IS_TOO

Generally a variable has a value depending on what is true and what is false at the current frame. See Properties and Events.

### Lists, LinkedList, Set

A list is a list of arguments separated by ',' and surround by '[' and ']'
[12,XYZ, 'abc', pi]

A linkedlist is a list starting with ll : ll[3, E23]

A set is a list starting with set : set[EPAO, MANY, 3]

(A list, a linkedlist or a set is itself an argument, and then can contain a list, a linkedlist of a set).

### Mathematical operators

Depending on the argument, you can use the following operators :
- addition : A1 + A2
- substraction : A1 - A2 or -A1
- multiply : A1 * A2
- divide : A1 / A2
- divide integer : A1 // A2
- modulo : A1 % A2
- power : A1 ** A2
- mathematical functions : cos(A1), sin(A1), ceil(A1), ...

### Lists operators 

- insert : L1<<A1 is a list containing all elements of L1 and A1 at final position
- insert at : L1<A1<A2 is a list containg all elements of L1 and A2 at position descrbed by A1, which should be an integer or a variable or a mathematical expression which value is an integer.
- remove : L1 >>> A1 is a list containg all elements of L1 except those equals to A1
- remove one : L1 >> A1 is  a list containing all elements of L1 except the first equals to A1
- remove at : L1 >A1> is a list containgin all elements of L1 except the one at position described by A1
- get : L1[A1] is the argument of list L1 at position described by A1
- sublist : L1[A1:A2] is the sublist of L1 between positionsdescribed by A1 and A2. As in python, you can put nothing as A1 or A2 to get all elements from 0 to A2, or from A1 to the end.


### Parenthesis

You can surround any argument by two parenthesis to evaluate this argument before others, overriding the operator priority.
For example :
(A1 + A2) * A3 is equivalent as A1 * A3 + A2 * A3

## Comparison operators

If A1 and A2 are two arithmethical expressions (possibly strings expressions) then one can use the following operators :
- A1 >= A2
- A1 > A2
- A1 <= A2
- A1 < A2
- A1 == A2
- A1 != A2 (test if A1 and A2 are not equals, equivalent to not(A1 == A2))

## Properties, events

### Properties and events grammar

A property or an event is described by a name, and one, two or more arguments. Usually, a property remains true during many frames whereas an event is true only during one frame.

To distinguish the properties and the events, a property name starts with 'p' and an event name starts with 'e'. Then the name contains one capital letter, and then any number (including 0) of alpha numerical character. For example "pIsTall", "pIsGreaterThan", "eMouse2Click", ... 

Then a property or an event contains a list of arguments, surrounded by two parenthesis.

### When does a property or an event is true?

Stored somewhere, what can be called the truth database contains the list of true properties and events. A property or an event that is not in the truth database is false, an conversely.

At then end of each frame, each event is deleted from the database. On the contrary, a property is true until it is removed from the database.

### Simple example : read the database

For example, assuming the database contains the level of a heroes (check the consequences grammar to know how to store and delete a property from the database). Let say that the property is named 'Level' and that the arguments is the number of the level.

If the level is 2, then pLevel(2) is true and pLevel(1) is false.

### Harder example : using variables

Assuming now you want to use the level number and check if it is less or equal to 3, you could use the following expression :
pLevel(1) or pLevel(2) or pLevel(3)

This is acceptable, but what if you want to check if the level is less than 50? You should use a variable as following

pLevel(X) and X <= 50
 
- The system check if at least one property in the database is named "Level"
- the system check if, among the "Level" properties, at least one contains one argument.
- for each of those arguments, X is unified with that argument (it has the same value) and X <= 50 is tested.
- if X is an integer and less than 50 for at least one of its values, the expression is true.

**A variable can be used in an arithmetical expression if and only if it was previously unified with an argument of a property or an event.**

If the database stores, for each city in the world, the GPS coordinates as in the following example : 
pCoord('Paris',48,2). You want to check if there is at least one city for which the latitude equals the longitude divided by 2.

pCoord(C,Lat,2*Lat) returns true if such a city exists. C is unified with the name of that city and Lat is unified with the latitude. 

You **cannot** use an arithmetical expression containing a variable if that variable is not unified : 
pCoord(C,Long/2,Long) is not a valid expression.


**If multiple values can be unified with a variable, then the first value that was found is used**.

For example, if pAge('Bob', 23) and pAge('Lily', 67) are in the database, then 
- "pAge(X,Y)" is true and X and Y are respectively unified with 'Bob' and 23.
- "pAge(X,Y) and Y < 24" is true and X and Y are respectively unified with 'Bob' and 23.
- "pAge(X,Y) and Y > 50" is true and X and Y are respectively unified with 'Lily' and 67.
- "pAge(X,Y) and Y < 10" is false.

** The unnamed argument

Finally, assuming you are interested in the latitude of Paris but not its longitude, then you can use the unnamed argument "_" which means 'whatever is this value, the property is true' :
- pCoords('Paris',L,_) is true if a property called Coords containing 3 arguments and which the first argument is Paris exists. L is unified with the second argument.

## The is operator : manually unify a variable

If you need/want to unify a variable, you can do it manually with the is operator :
- X is 23
- pLevel(Y) and Y is X + 1
- Z is 'Bob'+1

** Do not use =**

## The randomExpression : unify a variable with a random float or a random positive integer