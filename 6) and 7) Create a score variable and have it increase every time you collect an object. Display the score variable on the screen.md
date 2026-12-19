# Create a score variable and have it increase every time you collect an object. Display the score variable on the screen.

1. Create Text Game Object

![Text Game Object](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-11%20at%2023.44.04.png)

2. To make sure that your game looks the same across all devices, we must set the Canvas Scalar component to ``Scale with Screen Size``. Input a sensible screen size (ex: X = 1920  , Y = 1080)

![Change Canvas Scalar](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-11%20at%2023.59.27.png)

3.  Customize the size, color, placement of the text. Do not modify the scale. **Warning** If you need to modify the size of the text, modify the font size and/or  width/height. Do not modify the scale.

![Text Customize](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-12%20at%2000.16.42.png)

4. Create a new GameObject that will be used for score keeping (Logic Manager). Create a new MonoBehaviour Script and attach it to your object

![Logic Manager](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-12%20at%2000.36.13.png)



5. Logic Manager Script

```
using UnityEngine;
using UnityEngine.UI;


public class LogicScript : MonoBehaviour
{
    public int playerScore;
    public Text scoreText;

    [ContextMenu("Increase Score")]
    

    public void addScore(int score)
    {
        //function completes 2 tasks

        // 1. function must add 1 (+1) to the player's score
        playerScore = playerScore + score;

        // 2. update the score text to reflect the numerical score change
        // ToString() converts the number to a string
        scoreText.text = playerScore.ToString();  
    }
}
```

6. Create a new tag for your Logic Manager (Logic)
   
7. Add an empty child GameObject to your star PreFab, make it slightly bigger than the star.  Add a collider. Select ``isTrigger``. Attach the collision script.

![Star Child](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-12%20at%2004.35.32.png)

8. Collision Script

```\using UnityEngine;

public class starCollision : MonoBehaviour
{
    public LogicScript logic;

    void Start()
    {

        // Added quotation marks around "Logic"
        logic = GameObject.FindGameObjectWithTag("Logic").GetComponent<LogicScript>();

    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.layer == 3)
        {
            logic.addScore(1);
            Destroy(gameObject); // Destroys the instantiated object itself

        }
    }
}
```

9. Add a RidgedBody 2D to your rocket and set the BodyType to ``Kinematic``. Add a new Layer called Rocket

![Rocket](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-12%20at%2004.54.27.png)





