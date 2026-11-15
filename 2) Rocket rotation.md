# Have your character rotate right when the right arrow key is pressed, and left when the left arrow key is pressed.

## Create MonoBehaviorScript
<br>

1. Create Script in Unity
![Creaate MonoBehaviorScript](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2001.45.49.png)


2. Rename Script <br>
   ![Rename Script](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2014.28.38.png)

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

