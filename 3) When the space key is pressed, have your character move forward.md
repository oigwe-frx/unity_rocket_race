# When the space key is pressed, have your character move forward. 

## Add space keypress logic to your rocket script

1. Add a variable that will be used to hold the movement (straight directional movement) value

    ![Movement Variable Definition](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2018.25.08.png)

2. Add a third conditional that triggers the forward movement
```
if (Keyboard.current.spaceKey.isPressed)
{
    transform.position +=
        transform.right * movementSpeed * Time.deltaTime;
}
```
This if statement moves the rocket forward while the spacebar is held down.
- Keyboard.current.spaceKey.isPressed — Checks whether the spacebar is currently being held.
- transform.position — The rocket’s current location.
- += — Adds movement to the current position.
- transform.right — The direction the rocket’s local right side is pointing. In this project, that is also the direction of its nose.
- movementSpeed — Controls how quickly the rocket moves.
- Time.deltaTime — Keeps the movement speed consistent across computers with different frame rates.
As the rocket rotates, transform.right rotates with it. Therefore, pressing the spacebar moves the rocket in the direction its nose is currently pointing.

    ![Space Key Movement](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-15%20at%2022.48.54.png)



