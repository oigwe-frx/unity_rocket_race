# Every few seconds, have an object for your character to collect appear on the screen.


## Add Star Sprite GameObject
1) Import your star sprite. Hint: Your sprite should be a ```.png```, as it needs to have a transparent background
2) Create a new empty **GameObject** and rename it Star
  - **Knowledge Check**: What is a GameObject?: A GameObject is an invisible container that you can attach attributes to. Attributes like image, position, rotation.
4) In the Inspector for the new star GameObject, add a **SpriteRender** component (Add Component > Rendering > SpriteRenderer. x
5) In order for our star to interact w/ the rocket - add a **Box Collider 2D**. If you haven't yet, make sure your rocket has a Box Collider 2D. We do not need a RidgedBody.
  - **Knowledge Check**: What is the difference between a Box Collider 2D and a RidgedBody 2D, in Unity? a Box Collider 2D defines a rectangular shape for collision and trigger detection, while a Rigidbody 2D puts a GameObject under the 2D physics engine so it can move, react to forces like gravity, and update its Transform.
6) Create a **MonoBehaviour Script** and attach it to your star - rename it to starCollision
  - **Knowledge Check**: What is Start()?: Start() holds any code that will run the moment the script is called - it happens **once** per function call
  - **Knowledge Check**: What is Update()?: Update() holds any code that will run continually while the script is enabled.

![Star Sprite](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%2012.43.37%E2%80%AFPM.png)

## Create a Pre-Fab (Pre fabricated)
1) From the Hierarchy, pull the Star GameObject down to the assets pane
2) Delete the star pre-fab from the hierarchy

![Star Sprite Pre-fab](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%201.00.44%E2%80%AFPM.png)

## Create a GameObject to control your Star Cloning/Spawning
1) Create a new empty GameObject
2) Create a new MonoBehavior Script and attach it to your GameObject'
3) Open it in VS Code

## Spawner Scripting

1) Start by making a reference to the prefab
![Step 1 Star Spawn](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%201.22.15%E2%80%AFPM.png)
![Step 1b Star Spawn](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%201.22.34%E2%80%AFPM.png)

2) In the update use a unity function called Instantiate

![Instantiate Star Spawn](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%201.32.24%E2%80%AFPM.png)

3) But when you go back to the game preview - you will spot an issue
![Cloning Too Quickly](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%201.48.09%E2%80%AFPM.png)


4) To correct this, we will add a timer that controls the spawnrate
- add variables for timer and spawn rate
![Variables](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-12-05%20at%201.57.45%E2%80%AFPM.png)

- conditional

https://www.youtube.com/watch?v=XtQMytORBmM&t=969s

```
using UnityEngine;
using UnityEngine.InputSystem;

public class starSpawn : MonoBehaviour
{

    //reference to the pre-fab star

    public float spawnRate = 2;

    private float timer = 0;

    public GameObject Star2;

    // This script will simply instantiate the prefab when the game starts.
    void Start()
    {
        // Instantiate at position (0, 0, 0) and zero rotation.
        Instantiate(Star2, new Vector3(0, 0, 0), Quaternion.identity);
    }

    // Update is called once per frame
    void Update()
    {
        if (timer < spawnRate) 
        {
            timer = timer + Time.deltaTime;
        }
        else 
        {
         Instantiate(Star2, GetRandomCameraPosition(), transform.rotation);
         timer = 0;
        }
    }

    private Vector2 GetRandomCameraPosition()
    {
        Vector2 viewportPos = new Vector2(Random.value, Random.value);
        Vector3 worldPos = Camera.main.ViewportToWorldPoint(viewportPos);
        return new Vector2(worldPos.x, worldPos.y);
    }

}
```




