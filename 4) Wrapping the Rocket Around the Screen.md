# Wrapping the Rocket Around the Screen

To make the rocket teleport to the opposite side when it leaves the screen, we add a **screen-wrapping block** at the bottom of `Update()`. Instead of guessing pixel sizes, we let Unity's camera measure the screen using percentages from `0` to `1`.

## Complete Script (`rocketMovement.cs`)

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class rocketMovement : MonoBehaviour
{
    public float rotationSpeed = 100.0f;
    public float movementSpeed = 5.0f;

    void Update()
    {
        if (Keyboard.current == null) return;

        // 1. Rocket Controls
        if (Keyboard.current.aKey.isPressed)
        {
            transform.Rotate(0f, 0f, rotationSpeed * Time.deltaTime);
        }

        if (Keyboard.current.dKey.isPressed)
        {
            transform.Rotate(0f, 0f, -rotationSpeed * Time.deltaTime);
        }

        if (Keyboard.current.spaceKey.isPressed)
        {
            transform.position += transform.right * movementSpeed * Time.deltaTime;
        }

        // 2. Screen Wrap
        Vector3 viewportPos = Camera.main.WorldToViewportPoint(transform.position);

        if (viewportPos.x > 1f) viewportPos.x = 0f;
        else if (viewportPos.x < 0f) viewportPos.x = 1f;

        if (viewportPos.y > 1f) viewportPos.y = 0f;
        else if (viewportPos.y < 0f) viewportPos.y = 1f;

        transform.position = Camera.main.ViewportToWorldPoint(viewportPos);
    }
}
```

---

## How the Screen Wrap Works (Step by Step)

### Step 1: Convert World Position to Camera Coordinates (`0` to `1`)
```csharp
Vector3 viewportPos = Camera.main.WorldToViewportPoint(transform.position);
```
* **What it does:** Asks the camera where the rocket is on screen right now.
* **Why we do it:** In Unity's **Viewport Space**, the screen edges are always `0` and `1` regardless of screen resolution:
  * **Left edge:** `x = 0` | **Right edge:** `x = 1`
  * **Bottom edge:** `y = 0` | **Top edge:** `y = 1`
  * **Dead center:** `(0.5, 0.5)`

### Step 2: Check the Left and Right Edges (`x`)
```csharp
if (viewportPos.x > 1f) viewportPos.x = 0f;
else if (viewportPos.x < 0f) viewportPos.x = 1f;
```
* If `viewportPos.x` goes **greater than `1`**, the rocket flew past the **right** edge — we set `x` to `0` (the **left** edge).
* If `viewportPos.x` goes **less than `0`**, the rocket flew past the **left** edge — we set `x` to `1` (the **right** edge).

### Step 3: Check the Top and Bottom Edges (`y`)
```csharp
if (viewportPos.y > 1f) viewportPos.y = 0f;
else if (viewportPos.y < 0f) viewportPos.y = 1f;
```
* If `viewportPos.y` goes **greater than `1`**, the rocket flew past the **top** edge — we set `y` to `0` (the **bottom** edge).
* If `viewportPos.y` goes **less than `0`**, the rocket flew past the **bottom** edge — we set `y` to `1` (the **top** edge).

### Step 4: Move the Rocket Back into the Game World
```csharp
transform.position = Camera.main.ViewportToWorldPoint(viewportPos);
```
* **What it does:** Converts our updated `0`–`1` camera coordinates back into regular game world coordinates and moves the rocket there.
* **Important:** If the rocket never crossed an edge, `viewportPos` stays unchanged, so the rocket smoothly stays where it is.

---

# Smooth Screen Wrapping (Accounting for Rocket Size)

In the simpler screen-wrap version, the rocket teleports the instant its **center point** touches the edge—causing half the rocket to suddenly pop across the screen. 

In this upgraded version, we measure the rocket's size first so it waits until its **entire sprite** leaves the screen before reappearing smoothly on the opposite side.

## Complete Script (`rocketMovement.cs`)

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class rocketMovement : MonoBehaviour
{
    public float rotationSpeed = 100.0f;
    public float movementSpeed = 5.0f;

    private Camera mainCam;
    private float halfSize;

    void Start()
    {
        mainCam = Camera.main;

        // Calculate a buffer based on the sprite's largest dimension 
        // so it wraps only after fully exiting the screen
        SpriteRenderer sr = GetComponent<SpriteRenderer>();
        if (sr != null)
        {
            halfSize = Mathf.Max(sr.bounds.extents.x, sr.bounds.extents.y);
        }
    }

    void Update()
    {
        if (Keyboard.current == null) return;

        if (Keyboard.current.aKey.isPressed)
        {
            transform.Rotate(
                0f,
                0f,
                rotationSpeed * Time.deltaTime
            );
        }

        if (Keyboard.current.dKey.isPressed)
        {
            transform.Rotate(
                0f,
                0f,
                -rotationSpeed * Time.deltaTime
            );
        }

        if (Keyboard.current.spaceKey.isPressed)
        {
            transform.position += transform.right * movementSpeed * Time.deltaTime;
        }
    }

    void LateUpdate()
    {
        WrapAroundScreen();
    }

    void WrapAroundScreen()
    {
        if (mainCam == null) return;

        float zDistance = Mathf.Abs(mainCam.transform.position.z - transform.position.z);

        // Convert the camera's bottom-left (0,0) and top-right (1,1) corners to world coordinates
        Vector2 bottomLeft = mainCam.ViewportToWorldPoint(new Vector3(0, 0, zDistance));
        Vector2 topRight = mainCam.ViewportToWorldPoint(new Vector3(1, 1, zDistance));

        Vector3 pos = transform.position;
        bool hasWrapped = false;

        // Wrap horizontally (Right <-> Left)
        if (pos.x > topRight.x + halfSize)
        {
            pos.x = bottomLeft.x - halfSize;
            hasWrapped = true;
        }
        else if (pos.x < bottomLeft.x - halfSize)
        {
            pos.x = topRight.x + halfSize;
            hasWrapped = true;
        }

        // Wrap vertically (Top <-> Bottom)
        if (pos.y > topRight.y + halfSize)
        {
            pos.y = bottomLeft.y - halfSize;
            hasWrapped = true;
        }
        else if (pos.y < bottomLeft.y - halfSize)
        {
            pos.y = topRight.y + halfSize;
            hasWrapped = true;
        }

        if (hasWrapped)
        {
            transform.position = pos;
        }
    }
}
```

---

## How the Upgraded Screen Wrap Works (Step by Step)

### Step 1: Measure the Rocket's Size in `Start()`
```csharp
mainCam = Camera.main;

SpriteRenderer sr = GetComponent<SpriteRenderer>();
if (sr != null)
{
    halfSize = Mathf.Max(sr.bounds.extents.x, sr.bounds.extents.y);
}
```
* **Caching `mainCam`:** Searching for `Camera.main` every frame slows down your game. Storing it once in `Start()` makes the script faster.
* **Measuring `halfSize`:** `sr.bounds.extents` gives half the width (`x`) and half the height (`y`) of your sprite in world units. Because the rocket rotates in all directions, `Mathf.Max(...)` grabs whichever measurement is longer so the nose or tail never gets cut off early.

### Step 2: Run the Check in `LateUpdate()`
```csharp
void LateUpdate()
{
    WrapAroundScreen();
}
```
* **Why `LateUpdate()` instead of `Update()`?** Unity always runs `Update()` first and `LateUpdate()` immediately after. Putting `WrapAroundScreen()` here guarantees the rocket finishes moving for the current frame *before* we check if it crossed an edge.

### Step 3: Find the Screen Edges in World Units
```csharp
float zDistance = Mathf.Abs(mainCam.transform.position.z - transform.position.z);

Vector2 bottomLeft = mainCam.ViewportToWorldPoint(new Vector3(0, 0, zDistance));
Vector2 topRight = mainCam.ViewportToWorldPoint(new Vector3(1, 1, zDistance));
```
* `ViewportToWorldPoint` translates the camera's normalized corners—`(0, 0)` for bottom-left and `(1, 1)` for top-right—into actual `(X, Y)` coordinates in your game world.
* `zDistance` measures how far the rocket is from the camera along the Z-axis (typically `10` units in a default 2D scene) so Unity calculates the exact depth plane your rocket flies on.

### Step 4: Add the `halfSize` Buffer to Each Edge Check
```csharp
if (pos.x > topRight.x + halfSize)
{
    pos.x = bottomLeft.x - halfSize;
    hasWrapped = true;
}
```
* Instead of wrapping right at `topRight.x`, we wait until the rocket's center reaches **`topRight.x + halfSize`**—meaning its tail has completely cleared the screen.
* We then place it just outside the opposite edge at **`bottomLeft.x - halfSize`** so its nose smoothly enters the frame from off-screen.
* The same math applies to the left, top, and bottom edges.

### Step 5: Apply the New Position Only When Needed
```csharp
if (hasWrapped)
{
    transform.position = pos;
}
```
* Using a `bool hasWrapped` flag ensures we only overwrite `transform.position` on the exact frame the rocket teleports across an edge, leaving normal movement completely untouched.

