# App - _Bit Tactics_

## Team structure and roles 
+ Mingyu Hao @u6684258 - design program structure , build game UI
+ Ran Wei @u6685135 - note taker, Game maps maker, build game UI
+ Yu Hong Matthew Qiu @u6718252 - game mechanics designer, implement most classes
+ Yanjun Yang @u5875772 - tricky android codes, code checker, writing tests

## App Overview 

The app is a turn-based tactics game. Each game has two players, and the goal is capturing the other's headquarter. Players can capture cities to earn more money, and use money to build units, which can fight and capture more terrain and finally beat the enemy. Two players play the game on same device, or single player play against an AI(currently the AI simply end its turn without doing anything).

We pre-make two maps, encoded and stored as xml file. Each map consists of eight different type of terrain, each has different defend and function. for example, city makes money, and workshop build units. There are five types of units(we made it possible to add new different type units easily), each has different strength and disadvantage.

Each turn, player can move their unit to fight against enemies or capture buildings. The function calculating move cost to player chosen destination used a greedy algorithm, which cannot promise a lowest cost but performs well enough in such small scale game. 

The user interface(UI) is based on the _Game Boy Advance(GBA)_, which has four direction key and button "A" and "B". When cursor is on a workshop, "A" open the building unit menu; When cursor is on a unit, "A" shows its move range if moveable, "B" shows available attack targets(if fire-able). To move or attack, move the cursor onto target and press "A", or cancel by press "B".![Screen_Shot_2019-05-22_at_11.49.51](uploads/3830d8660acd21cbc3bfe22b9c6296ee/Screen_Shot_2019-05-22_at_11.49.51.png)![](https://github.com/u6684258/android_advanced_war/blob/main/Screen%20Shot%202020-11-23%20at%2017.34.57.png)

## statement of originality
+ [s o o](soo)


## Design Documentation 
+ [Design Summary](designsummary)
+ [Testing Summary](testingsummary)

## Minuted Meetings
+ [Meeting 1 - 19/04/2019 - decide team structure and app](meeting1)
+ [Meeting 2 - 29/04/2019 - divide up tasks](meeting2)
+ [Meeting 3 - 13/05/2019 - consider and plan extension aspects](meeting3)
+ [Meeting 4 - 20/05/2019 - review and practice demo](meeting4)

## Statement of Originality

I _Mingyu Hao_ declare that everything I have submitted in this
assignment is entirely my own work, with exceptions given below.

I _Ran Wei_ declare that everything I have submitted in this
assignment is entirely my own work, with exceptions given below.

I _Yu Hong Matthew Qiu_ declare that everything I have submitted in this
assignment is entirely my own work, with exceptions given below.

I _Yanjun Yang_ declare that everything I have submitted in this
assignment is entirely my own work, with exceptions given below.

### Inspiration

This game is based on the game "Advance War 2" published by _Nintendo_ on September 10, 2001.

The control and UI system are also based on the origin platform of this game, namely the _Game Boy Advance_, developed, manufactured and marketed by _Nintendo_.

### Code


### Assets 
All pictures are purchased from internet with legal copyrights.
The background music comes from a purchased collection of music. details: https://johnleonardfrench.com/downloads/ugmc.pdf