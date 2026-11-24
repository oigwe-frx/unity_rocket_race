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
