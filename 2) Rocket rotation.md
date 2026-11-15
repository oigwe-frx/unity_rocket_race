# Have your character rotate right when the right arrow key is pressed, and left when the left arrow key is pressed.

## Create MonoBehaviorScript
<br>

1. Create Script in Unity
![Creaate MonoBehaviorScript](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2001.45.49.png)


2. Rename Script <br>
   ![Rename Script](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2014.28.38.png)
   <br>

3. Drag and drop your script icon from the **Project Panel** into the rocket sprite **Inspector** <br> **Tip:** Drop it over the ```Add Component``` button <br>
   ![Attach Script to Rocket](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2017.45.44.png)
   <br>

## C# in Visual Studio
1. In unity, double click on script icon - Visual Studio should open up and you can directly start writing the script in **C#**
2. First import UnityEngine.InputSystem
```
using UnityEngine;
using UnityEngine.InputSystem;
```
- ```using``` — Tells C# that the script needs access to code stored in another namespace.
- ```UnityEngine``` — Contains Unity’s main tools and classes, including MonoBehaviour, GameObject, Transform, and Time.
- ```UnityEngine.InputSystem``` — Contains Unity’s newer input tools. It allows the script to detect keyboard, mouse, controller, and other player input.
- ```.``` — Connects a namespace to a more specific section inside it. Here, InputSystem is part of UnityEngine.
- ```;``` — Marks the end of each using statement.
Together, these lines give the script access to Unity’s basic game-development tools and its newer player-input system. They are usually placed at the top of the script.

   ![Import UnityEngine](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2014.52.03.png)
  <br>
  
3. Define the initial rotation speed variable and value

```
// Define speed of the rotation
public float rotationSpeed = 100.0f;
```
- ```// Define speed of the rotation``` — A comment explaining what the next line controls. Unity ignores comments when running the game.
- ```public``` — Makes the variable visible and editable in Unity’s Inspector.
- ```float``` — The variable’s data type. A float stores a number that can contain a decimal.
- ```rotationSpeed``` — The variable’s name. The code can use this name whenever it needs the rocket’s rotation speed.
- ```=``` — The assignment operator. It gives the variable a value.
- ```100.0f``` — The variable’s starting value. The f tells C# to treat the number as a float.
- ```;``` — Marks the end of the C# statement.

Together, the line creates a public decimal-number variable named rotationSpeed, gives it a starting value of 100, and allows that value to be changed in Unity’s Inspector.

   ![Define first variable - rotationSpeed](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2017.34.44.png)

4. Create the rotation movements that are triggered by key press

```void Update()
{
    if ((Keyboard.current != null) && Keyboard.current.aKey.isPressed)
    {
        transform.Rotate(0f, 0f, rotationSpeed * Time.deltaTime);
    }

    if ((Keyboard.current != null) && Keyboard.current.dKey.isPressed)
    {
        transform.Rotate(0f, 0f, -rotationSpeed * Time.deltaTime);
    }
}
```

Update() runs once during every frame of the game and continuously checks for keyboard input.
- Keyboard.current != null — Confirms that Unity has detected a keyboard.
- && — Means and. Both conditions must be true.
- aKey.isPressed — Checks whether the A key is being held.
- dKey.isPressed — Checks whether the D key is being held.
- transform.Rotate() — Rotates the GameObject.
- 0f, 0f — Prevent rotation on the X- and Y-axes.
- rotationSpeed — Controls how quickly the rocket rotates.
- -rotationSpeed — Rotates the rocket in the opposite direction.
- Time.deltaTime — Keeps the rotation speed consistent across computers with different frame rates.

Together, the code continuously checks the keyboard: A rotates the rocket in one direction, while D rotates it in the other direction.

   ![Define first variable - rotationSpeed](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2017.34.44.png)



