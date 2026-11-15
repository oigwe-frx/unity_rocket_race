# Have your character rotate right when the right arrow key is pressed, and left when the left arrow key is pressed.

## Create MonoBehaviorScript
<br>

1. Create Script in Unity
![Creaate MonoBehaviorScript](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2001.45.49.png)


2. Rename Script <br>
   ![Rename Script](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2014.28.38.png)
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

  ```Start()``` is a Unity method that runs once, when the GameObject first becomes active at the beginning of the game.

It is commonly used to:
- Set starting values.
- Find or connect game objects.
- Place a character at its starting position.
- Begin timers or other game processes.
- void — The method does not return a value.
- Start — The method’s Unity-recognized name.
- () — Holds information passed into the method. Start() does not require any.
- { } — Contains the code that runs when the game starts.
<br/>

```void``` means that a method performs an action but does not return a value.
```Start()``` runs an algorithm, but it does not send a value back to the code that ran it.
<br>

```
void Start()
{
    Debug.Log("Game started!");
}

```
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

   ![Define first variable - rotationSpeed](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2017.02.48.png)
