We categorized the project into 2 major groups: role and game control.

# 1. ROLE
## 1. Hero
### grid system
Unlike other 2D game, this game is designed with a grid system, which means every movement has to be within a single gird.<br>
To build this grid system, we simply create a grid map and scale it to fit the unit in Unity.<br>
After creating the map, we have to solve the movement of our roles.<br>
### basic movement
In this game, we create a "move point" GameObject for each role. When receiving directives to move, we change the position of the move point instantly and then let the role to catch up using the function "Vector3.MoveTowards". This technique is used for all Hero, Uninfected man and Sneezer. Note that the move point must not be a child of the role since the movement of the two have to be independent with each other.<br>
Here we provide the code for the basic control of Hero below. The function "Physics2D.OverlapCircle" is used for collider detection.<br>
```C#
this.transform.position = Vector3.MoveTowards(transform.position, move