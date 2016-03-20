This is how you should write the boolean expressions in each arc of the graph.

# Boolean expressions

The boolean expression of the arc is read and interpreted by the tokens in the input node at the current frame. The true-false value of the expression depends on what is true and what is false at the current frame. The "what" is called a property or an event (see the corresponding sections).

For example, if we know that I like pizza and you do not, then we have one property, pLikePizza, telling us who likes pizza. The following expressions should be interpreted this way :  
- `pLikePizza('me')` should be true
- `pLikePizza('me') and pLikePizza('you')` should be false
- `pLikePizza('me') or pLikePizza('you')` should be true

Warning : note that the keywords have no capital letter.

## `true`-`false`
In the expressions, you can use `true` and `false` directly. Obviously :
- `true` is interpreted as true
- `false` is interpreted as false

## Boolean operators
You can also use classic boolean operators : `and`, `or`, `not`.

If E1 and E2 are two boolean expressions, then:
- `E1 and E2` is true if and only if E1 and E2 are true
- `E1 or E2` is true if and only if E1 or E2 is true
- `not E1` is true if and only if E1 is false

## Arguments (Arithmetical expressions)

Some operators uses arguments. Those arguments may be constants, variables or mathematical expressions.

### Constants arguments 

Those arguments may be :
 - positive integers ; `0`, `1`, `49`
 - positive floats : `0.1`, `12.34`
 - strings surounded by two simple quotes ; `'something'` (containing anything but a single quote, no escaping is currently possible)
 - mathematical constants : `pi` or `e`

### Variables

A variable is described by a name with capital letters, digits or an underscore. It has to begin with a capital letter. For example : `X`, `Y23`, `ThisIsAVariable`, `THIS_IS_TOO`

Generally a variable has a value depending on what is true and what is false at the current frame. See Properties and Events.

### Mathematical operators

If A1 and A2 are expressions which value is a number, you can use the following operators :
- addition : `A1 + A2`
- substraction : `A1 - A2` or `-A1`
- multiply : `A1 * A2`
- divide : `A1 / A2`
- divide integer : `A1 // A2`
- modulo : `A1 % A2`
- power : `A1 ** A2`
- mathematical number functions : `cos(A1)`, `sin(A1)`, `tan(A1)`, `exp(A1)`, `log(A1)`, `abs(A1)`, `sign(A1)`, `floor(A1)`, `ceil(A1)`, `round(A1)`, `acos(A1)`, `asin(A1)`, `atan(A1)`, `sh(A1)`, `ch(A1)`, `th(A1)`, `ash(A1)`, `ach(A1)`, `ath(A1)`, `rand(A1)` and `randint(A1)`


If A1 and A2 are expressions which value is a string, you can use the following operators :
- concatenation : `A1 + A2`
- length : `len(A1)`

The concatenation works also if A1 is a string and A2 is a number, and conversely.

### Parenthesis

You can surround any argument by two parenthesis to evaluate this argument before others, overriding the operator priority.
For example :
`(A1 + A2) * A3` is equivalent as `A1 * A3 + A2 * A3`

## Comparison operators

If A1 and A2 are two arithmethical expressions (possibly strings expressions) then one can use the following operators :
- `A1 >= A2`
- `A1 > A2`
- `A1 <= A2`
- `A1 < A2`
- `A1 == A2`
- `A1 != A2` (test if A1 and A2 are not equals, equivalent to `not(A1 == A2)`)

## Properties, events

What can be called the truth database contains the list of true properties and events and is stored somewhere (which is not really important). A property or an event that is not in the truth database is false, an conversely.

At then end of each frame, each event is deleted from the database. On the contrary, a property is true until it is removed from the database.

A property or an event is described by a name, some arguments and some keyword arguments. Usually, a property remains true during many frames whereas an event is true only during one frame.

The boolean expression of an arc can test if a property or an event is true.

### Properties and events expressions grammar

To distinguish the properties and the events, a property name starts with 'p' and an event name starts with 'e'. Then the name contains one capital letter, and then any number (including 0) of alpha numerical character. For example `pIsTall`, `pIsGreaterThan`, `eMouse2Click`, ... Then a property or an event contains a list of arguments and keyword arguments. 

- `pNameOfTheProperty(A1, A2, ..., An, B1 = C1, B2 = C2, ..., Bm = Cm)`, Ai, Bi and Ci are arithmetical expressions and Si are strings, is interpreted as "Is there a property in the truth database with name NameOfTheProperty, with n arguments such that either the i-th argument is the value of Ai or Ai is an unidentified variable that is identified with the i-th argument, and such that, for each 1<=j<=m, the property contains a keyword argument such that the key is the value pf Bj and either the argument is the value of Cj or Cj is an unidentified variable that is identified with the argument?"
- `eNameOfTheProperty(A1, A2, ..., An, B1 = C1, B2 = C2, ..., Bm = Cm)` is interpreted the same for events instead of properties.

Note that the expression must contain the same number of arguments (here n arguments) than the property/event it is testing but the number of keyword arguments (here m keyword arguements) can be lower than the number of keyword arguments of the property/event. We also point out that, although it does not seem useful, one can check the same keyword argument multiple times.

### Example : Check if a property with arguments is true

Assuming the database contains a property storing the name and the level of a hero (check the consequences grammar to know how to store and delete a property from the database). Let say that the property is named 'Hero' and that the two arguments are successively the name and the the number of the level of the hero.

For example, if the hero called 'Kolji' is level 2 and the hero called 'Nima' is level 5 then  
- `pHero('Kolji', 2)` is true
- `pHero('Kolji', 1+1)` is true
- `pHero('Kolji', 5)` is false.
- `pHero('Kolji', 2) and pHero('Nima', 2+3)` is true.
- `pHero('Kolji', 'Nima')` is false.

Note that the arguments must be in the right order :
- `pHero(5, 'Nima')` is false.

Note that if an argument is missing , the expression is false :
- `pHero('Kolji')` is false.

### Check if a property with keyword arguments is true

For example, assuming the database contains the statistics of a hero. Let say that the property is named 'Stat' and that it contains one argument, the name of the hero, and 4 keyword arguments, the attack with keyword 'ATK', the defense with keyword 'DEF', the agility with keyword 'AGI' and the luck with keyword 'LCK'.

If the hero is named Kolji and if its 4 statistics are respectively 10, 4, 8 and 3 then:
- `pStat('Kolji', 'ATK'=10, 'DEF'=4, 'AGI'=8, 'LCK'=3)` is true
- `pStat('Kolji', 'AT'+'K'=10, 'DEF'=2+2, 'AGI'=4*2, 'LCK'=3)` is true
- `pStat('Kolji', 10, 4, 8, 3)` is false, because the property contains 1 argument and 4 keyword arguments and this expression check the existence of a property with 5 arguments.
- `pStat('Kolji', 'ATK'=8, 'DEF'=4, 'AGI'=8, 'LCK'=3)` is false
- `pStat('Kolji', 'ATK'='10', 'DEF'=4, 'AGI'=8, 'LCK'=3)` is false

Note that the keyword arguments can be in any order: 
- `pStat('Kolji', 'LCK'=3, 'AGI'=8, 'ATK'=10, 'DEF'=4)` is true

Note that a keyword argument can be missing, contrary to the other arguments:
- `pStat('Kolji', 'AGI'=8, 'LCK'=3)` is true
- `pStat('Kolji')` is true
- `pStat('AGI'=8, 'LCK'=3)` is false

Note that a keyword argument can be checked multiple times:
- `pStat('Kolji', 'AGI'=8, 'AGI'=5+3)` is true

### Harder example : using variables

Assuming now you have a property 'Level' storing the level of the main character. You want to check if it is less or equal to 3, you could use the following expression :
`pLevel(1) or pLevel(2) or pLevel(3)`

This is acceptable, but what if you want to check if the level is less than 50? You should use a variable as following
- `pLevel(X) and X <= 50`

The system check if at least one property in the database is named "Level". Then, it checks if, among the "Level" properties, at least one contains one argument. For each of those arguments, X is unified with that argument (it has the same value) and `X <= 50` is tested. If X is an integer and less than 50 for at least one of its values, the expression is true and the evaluation of X is returned. It works as in the Prolog language.

**A variable can be used in an arithmetical expression if and only if it was previously unified with an argument of a property or an event.**

If the database stores, for each city in the world, the GPS coordinates as in the following example : 
`pCoord('Paris',48,2)`. You want to check if there is at least one city for which the latitude equals the longitude divided by 2.
- `pCoord(C,Lat,2*Lat)` returns true if such a city exists. C is unified with the name of that city and Lat is unified with the latitude. 

You **cannot** use an arithmetical expression containing a variable if that variable is not unified : 
`pCoord(C,Long/2,Long)` is false as it is not a valid expression.

It would also be possible to use the following expression: 
- `pCoord(C,Lat,Long) and Long == 2 * Lat`.


**Note that multiple values can be unified with a variable.** When such an expression is evaluated, the list of every possible evaluations is returned.

For example, if pAge('Bob', 23) and pAge('Lily', 67) are in the database, then 
- `pAge(X,Y)` is true and X and Y are firstly respectively unified with 'Bob' and 23 ans secondly with 'Lily' and 67.
- `pAge(X,Y) and Y < 24` is true and X and Y are respectively unified with 'Bob' and 23.
- `pAge(X,Y) and Y > 50` is true and X and Y are respectively unified with 'Lily' and 67.
- `pAge(X,Y) and Y < 10` is false.

**The unnamed argument**

Finally, assuming you are interested in the latitude of Paris but not its longitude, then you can use the unnamed argument `_` which means 'whatever is this value, the property is true' :
- `pCoords('Paris',L,_)` is true if a property called Coords containing 3 arguments and which the first argument is Paris exists. L is unified with the second argument.

## The `is` operator : manually unify a variable

If you need/want to unify a variable, you can do it manually with the ˋisˋ operator :
- `X is 23`
- `pLevel(X) and Y is X + 1`
- `Z is 'Bob'+1`

The ˋisˋ operator erases the previous unification of a variable if it exists. 
- ˋX is 2 and X is 3ˋ is true and X is unified with 3.

** Do not use = to unify a variable with a value**

## The `del` operator : ununify a variable

The `del` operator lets you undo the unification of a variable. This variable can then be unified with an other value. For instance, if `pTomatoes(3)` and `pPotatoes(4)` are true, then
- `pTomatoes(X) and pPotatoes(X)` is false
- `pTomatoes(X) and del X and pPotatoes(X)` is true and X is unified with 4.

## The randomExpression : unify a variable with a random float or a random positive integer