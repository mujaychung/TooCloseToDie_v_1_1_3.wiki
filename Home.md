We categorized the project into 2 major group:

# 1. ROLE
## 1. Hero
### grid system
Unlike other 2D game, this game is designed with a grid system, which means every movement has to be within a single gird.<br>
To build this grid system, we simply create a grid map and scale it to fit the unit in Unity.<br>
After creating the map, we have to solve the movement of our roles.<br>
### movement
In this game, we create a "move point" GameObject for each role. When receiving directives to move, we change the position of the move point instantly and then let the role to catch up using the function "Vector3.MoveTowards". This technique is used for both Hero and Sneezer. Note that the move point must not be a child of the role since its movement has to be independent.<br>
Here we provide the code for the basic control of Hero below. The function "Physics2D.OverlapCircle" is used for collider detection.<br>
```C#
this.transform.position = Vector3.MoveTowards(transform.position, movePoint.position, moveSpeed * Time.deltaTime);

if (Vector3.Distance(this.transform.position, movePoint.position) <= 0.05f)
{
    if (Input.GetAxisRaw("Horizontal") == 1f || Input.GetAxisRaw("Horizontal") == -1f)
    {
        // Collider detection
        if (!Physics2D.OverlapCircle(movePoint.position + new Vector3(Input.GetAxisRaw("Horizontal"), 0f, 0f), 0.2f, whatStopsMovement))
        {
            movePoint.position += new Vector3(Input.GetAxisRaw("Horizontal"), 0f, 0f);
        }
    } else if (Input.GetAxisRaw("Vertical") == 1f || Input.GetAxisRaw("Vertical") == -1f)
    {
        if (!Physics2D.OverlapCircle(movePoint.position + new Vector3(0f, Input.GetAxisRaw("Vertical"), 0f), 0.2f, whatStopsMovement))
        {
            movePoint.position += new Vector3(0f, Input.GetAxisRaw("Vertical"), 0f);
        }
    }
}
```
### shoot
#### direction
In order to let Hero shoot in the right direction, we add a integer variable to store the direction (0 for right, 1 for left, 2 for up, 3 for down). We say that if the player press a arrow key for the first time, Hero will change direction without moving.
## 2. Sneezer
### movement
### sneeze
### (Flashing)

## 3. Uninfected Man
### movement
### infection

# 2. GAME CONTROL
## 1.Cure Control
## 2.Health Bar
## 3.Count
## 4.Remain Count



