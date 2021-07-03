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
Also, we add a integer variable to store the direction (0 for right, 1 for left, 2 for up, 3 for down). We say that if the player press a arrow key for the first time, Hero will only change direction. The movement starts after pressing the same arrow key for the second time. This setting can let the player be able to shoot in the right direction without moving, which is more reasonable for playing the game. Hence, the movement control becomes more complex since we have to determine whether the action is moving or turning depending on the value of the variable "direction". The code is provided below.<br>
```C#
this.transform.position = Vector3.MoveTowards(transform.position, movePoint.position, moveSpeed * Time.deltaTime);
if (Vector3.Distance(this.transform.position, movePoint.position) <= 0.05f)
{
    //ChangeAnimationState(FRONT_STANDING);
    if (Input.GetKeyDown(KeyCode.RightArrow)) // Press right button
    {
        if (direction == 0) // Already facing right
        {
            if (!Physics2D.OverlapCircle(movePoint.position + new Vector3(1f, 0f, 0f), 0.2f, whatStopMovement)) // Collider detection
            {
                movePoint.position += new Vector3(1f, 0f, 0f);
                ChangeAnimationState(RIGHT_MOVE);
                Invoke("WalkCompleted", ANI_TIME);
            }
        } else // Not facing right
        {
            direction = 0;
            ChangeAnimationState(RIGHT_STANDING);
        }
    }
    if (Input.GetKeyDown(KeyCode.LeftArrow)) // Press left button
    {
        if (direction == 1) // Already facing left
        {
            if (!Physics2D.OverlapCircle(movePoint.position + new Vector3(-1f, 0f, 0f), 0.2f, whatStopMovement)) // Collider detection
            {
                movePoint.position += new Vector3(-1f, 0f, 0f);
                ChangeAnimationState(LEFT_MOVE);
                Invoke("WalkCompleted", ANI_TIME);
            }
        } else // Not facing left
        {
            direction = 1;
            ChangeAnimationState(LEFT_STANDING);
        }
    }
    if (Input.GetKeyDown(KeyCode.UpArrow)) // Press up button
    {
        if (direction == 2) // Already facing left
        {
            if (!Physics2D.OverlapCircle(movePoint.position + new Vector3(0f, 1f, 0f), 0.2f, whatStopMovement)) // Collider detection
            {
                movePoint.position += new Vector3(0f, 1f, 0.1f);
                ChangeAnimationState(BACK_MOVE);
                Invoke("WalkCompleted", ANI_TIME);
            }
        } else // Not facing left
        {
            direction = 2;
            ChangeAnimationState(BACK_STANDING);
        }
    }
    if (Input.GetKeyDown(KeyCode.DownArrow)) // Press down button
    {
        if (direction == 3) // Already facing down
        {
            if (!Physics2D.OverlapCircle(movePoint.position + new Vector3(0f, -1f, 0f), 0.2f, whatStopMovement)) // Collider detection
            {
                movePoint.position += new Vector3(0f, -1f, -0.1f);
                ChangeAnimationState(FRONT_MOVE);
                Invoke("WalkCompleted",ANI_TIME);
            }
        } else // Not facing down    
        {
            direction = 3;
            ChangeAnimationState(FRONT_STANDING);
        }
    }
}
```
### shoot bullets
#### move along direction
When the player presses space key, we simply generate a GameObject "bullet" using "Instantiate" which is set as a prefab.<br>
For the bullet prefab, we create its own script, saying that it will move along the right direction using the variable "direction" taken from Hero.<br>
```C#
void Start()
{
    hero = GameObject.Find("Hero");
    hero_script = hero.GetComponent<Hero>();
    direction = hero_script.direction;
}
void Update()
{
    if (direction == 0)
        this.transform.Translate(Vector3.right * bullet_speed * Time.deltaTime);
    else if (direction == 1)
        this.transform.Translate(Vector3.left * bullet_speed * Time.deltaTime);
    else if (direction == 2)
        this.transform.Translate(Vector3.up * bullet_speed * Time.deltaTime);
    else
        this.transform.Translate(Vector3.down * bullet_speed * Time.deltaTime);
}
```
#### trigger objects
There are three types of result when the bullet's collider triggers another collider.<br>
1. Obstacles / boundaries: Destroy the bullet itself.
2. Sneezer / Virus: Destroy both the bullet and the sneezer / Virus.
3. Uninfected: Destroy both the bullet and the uninfected. Also set a "freeze screen" to active to start a three-second countdown. The freeze screen is an extra punishment for player when shooting an uninfected man. It is controlled by the script provided below.
```C#
int countdownTime = 3;
public void Setup ()
{
    this.gameObject.SetActive(true);
    StartCoroutine(CountDownToStart());
}
IEnumerator CountDownToStart ()
{
    countdownTime = 3;
    hero.GetComponent<Hero>().enabled = false;
    while (countdownTime > 0)
    {
        countdownText.text = "Freezed until  " + countdownTime.ToString() + "s";
        yield return new WaitForSeconds(1f);
        countdownTime -= 1;
    }
    hero.GetComponent<Hero>().enabled = true;
    this.gameObject.SetActive(false);
}
```
## 2. Uninfected Man
### movement
This is pretty similar to the movement for Hero. The difference is that it generates a random direction for each movement, which makes it look like wandering around.<br>
### infection
When the collider triggers a collider of a Sneezer or a Virus, we want it to turn into a Sneezer. To do so, we simply destroy it and generate a Sneezer in its position.
## 3. Sneezer
### movement
This is pretty similar to the movement for Uninfected man. The difference is that here we need to create a random variable to determine whether it will sneeze or move.
### sneeze
When a Sneezer sneezes we simply generate a Virus in its position. Here we also use the function "Physics2D.OverlapCircle" to avoid generating a Virus when there is already one.
### social distancing (flashing red frame)
While designing this game, we wanted to simulate the world's situation during COVID-19 pandemic. We create a frame with a size of 3x3 around each Sneezer. If Hero entries this zone, the frame will flash with a red light. We do this by controlling the transparency (alpha) of the frame's sprite renderer with the following code.
```C#
public class Flashing : MonoBehaviour
{
    SpriteRenderer image;
    Coroutine currentFlashRoutine = null;
    
    private void Awake()
    {
        image = this.GetComponent<SpriteRenderer>();
        image.color = new Color(1, 0, 0, 0);
    }
    public void StartFlash(float sceondsForOneFlash, float maxAlpha)
    {
        // Ensure maxAlpha is not above 1
        maxAlpha = Mathf.Clamp(maxAlpha, 0, 1);
        if(currentFlashRoutine != null)
        {
            StopCoroutine(currentFlashRoutine);
        }
        currentFlashRoutine = StartCoroutine(Flash(sceondsForOneFlash, maxAlpha));
    }
    IEnumerator Flash(float sceondsForOneFlash, float maxAlpha)
    {
        // Animate flash in
        float flashInDuration = sceondsForOneFlash / 2;
        for(float t = 0; t <= flashInDuration; t += Time.deltaTime)
        {
            // Create a new color change
            Color colorThisFrame = image.color;
            colorThisFrame.a = Mathf.Lerp(0, maxAlpha, t / flashInDuration);
            image.color = colorThisFrame;
            // Wait until the next frame
            yield return null;
        }
        // Animate flash out
        float flashOutDuration = sceondsForOneFlash / 2;
        for(float t = 0; t <= flashOutDuration; t += Time.deltaTime)
        {
            // Create a new color change
            Color colorThisFrame = image.color;
            colorThisFrame.a = Mathf.Lerp(maxAlpha, 0, t / flashOutDuration);
            image.color = colorThisFrame;
            // Wait until the next frame
            yield return null;
        }
        // Ensure alpha is set to 0
        image.color = new Color(1, 0, 0, 0);
    }
}
```


# 2. GAME CONTROL
![Side Bar](https://github.com/mujaychung/TooCloseToDie_v_1_1_3/blob/main/截圖%202021-06-23%20下午5.53.25.png)<br>
This side bar represent the remain uninfected mans, rest bullets and health point respectively.
## 1. Cure Control
![rest bullet](https://github.com/mujaychung/TooCloseToDie_v_1_1_3/blob/main/截圖%202021-06-23%20下午5.53.38.png)<br>
There is total 3 shot, and each shot would reload automatically.<br>
The period is defined as BULLET_PER_SECOND
```C#
            // Bullet Reload
            bulletCount = Mathf.Clamp(bulletCount + Time.deltaTime * BULLET_PER_SECOND , 0f, MAX_BULLET);
            if (bulletCount >= 2)
            {
                Cure_0.sizeDelta = new Vector2(bulletCount - 2f, CURE_HEIGHT);
                Cure_1.sizeDelta = CURE_SIZE;
                Cure_2.sizeDelta = CURE_SIZE;
            }
            else if (bulletCount < 2 && bulletCount >= 1)
            {
                Cure_0.sizeDelta = new Vector2(0f, CURE_HEIGHT);
                Cure_1.sizeDelta = new Vector2(bulletCount - 1f, 0.3f);
                Cure_2.sizeDelta = CURE_SIZE;
            }
            else if (bulletCount <= 1)
            {
                Cure_0.sizeDelta = new Vector2(0f, CURE_HEIGHT);
                Cure_1.sizeDelta = new Vector2(0f, CURE_HEIGHT);
                Cure_2.sizeDelta = new Vector2(bulletCount, CURE_HEIGHT);
            }
```

## 2. Health Bar
![Health Point](https://github.com/mujaychung/TooCloseToDie_v_1_1_3/blob/main/截圖%202021-06-23%20下午5.54.48.png)<br>
The code below shows how to differentiate the hurt and health point.<br>
Hero would regen(the blood would increase automatically).
```C#
 void Update()
    {
        GameObject[] sneezers = GameObject.FindGameObjectsWithTag("Sneezer");
        selfColliders = new CapsuleCollider2D[sneezers.Length];
        distanceColliders = new BoxCollider2D[sneezers.Length];
        for (var i = 0; i < sneezers.Length; i++)
        {
            selfColliders[i] = sneezers[i].GetComponent<CapsuleCollider2D>();
            distanceColliders[i] = sneezers[i].transform.GetChild(0).GetComponent<BoxCollider2D>();
        }
        //將綠色血條同步到當前血量長度
        lifePoint.sizeDelta = new Vector2(currentHealth, lifePoint.sizeDelta.y);
        if (hurt.sizeDelta.x > lifePoint.sizeDelta.x)
        {
            //讓傷害量(紅色血條)逐漸追上當前血量
            hurt.sizeDelta += new Vector2(-5f, 0) * Time.deltaTime * 2;
        } else if(hurt.sizeDelta.x < lifePoint.sizeDelta.x)
        {
            hurt.sizeDelta = lifePoint.sizeDelta;
        }
        //回血
        if (currentHealth < maxHealth)
        {
            currentHealth += 10f * Time.deltaTime;
        }
        // Game over
        if (currentHealth <= 0)
        {
            gameOverScreen.Setup();
        }
    }
```

## 3. Remain Count
![Remain](https://github.com/mujaychung/TooCloseToDie_v_1_1_3/blob/main/截圖%202021-06-23%20下午5.53.33.png)<br>
When Hero shot all Sneezers down, the win screen would be activated and it shows the remain uninfected number.<br>
On the other hand, when there is no uninfected, game over.
```C#
    void Update()
    {
        GameObject[] sneezers = GameObject.FindGameObjectsWithTag("Sneezer");
        sneezerCount = sneezers.Length;
        GameObject[] normalers = GameObject.FindGameObjectsWithTag("Normaler");
        normalerCount = normalers.Length;
        GameObject[] viruses = GameObject.FindGameObjectsWithTag("Virus");
        virusCount = viruses.Length;
        if (normalerCount == 0) // Lose (no more healthyman)
        {
            gameOverScreen.Setup();
        }
        if(sneezerCount == 0) // Win (no more sneezer)
        {
            Win(normalerCount);
        }
    }
    void Win(int score)
    {
        winScreen.Setup(score);
    }
```



this.transform.position = Vector3.MoveTowards(transform.position, move
this.transform.position = Vector3.MoveTowards(transform.position, move