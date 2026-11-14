# Choose a character and background


## Search
1. Find your background image and rocket spite <br>

  ![Exanple Rocket](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/rr-rocket.png "Rocket")
  ![Example Background](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/rr-backdrop.jpg "Space Backdrop")

**Tip**: Your rocket should have a transparent background. One of the easiest ways to achieve this is by searching and making sure your rocket has a ```.png``` extension

## Upload to Unity

1. Drag and drop your images into the **Project** Pane
  ![After adding images](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.00.32.png)

## Background

1. Click on the background image icon, that you just added to your project panel. Look at the **Inspector** panel (far right of the screen) and make sure your image is ```Texture Type: Sprite (2D and UI)```
   ![Backdrop Texture Type](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.07.43.png) <br>
2. In the **Hierarchy** Panel, add a UI (Canvas) > Image
   ![Add Canvas](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.15.39.png) <br>
3. In the **Hierarchy** Panel, rename the image item to "Background". **Hiint right-click**
   ![Rename image](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.23.02.png) <br>
4. Select your Background image in the **Hierarchy** Panel. In the **Inspector** panel stretch the background canvas
   ![Stretch Canvas](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.38.05.png) <br>
5. Set the margins to 0 <br>
    ![Background Margins](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.44.11.png) <br>
6. To ensure our background image is truly in the back, we need to change the canvas's **Render Mode** to ```Screen Space - Camera```
   ![Background Render Mode ](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2019.50.57.png) <br>
7. Drag your ```Main Camera``` from the ***Hierarchy** Panel to the **Inspector** Panel - into the ```Render Camera``` slot
   ![Background Render Camera](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2020.33.27.png) <br>
8. Test out your background by dragging your rocket from the **Project** Panel to the **Hierarchy** Panel.  You should see the rocket - it should not be hiding behind the background.
   ![Background Render Camera](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2021.42.41.png) <br>
9. In the **Hierarchy** panel, click on Canvas > Background. From your **Project** panel, drag your background image to the **Inspector**. Drop the image into ``Source Image``
   ![Background Render Camera](https://github.com/oigwe-frx/unity_rocket_race/blob/main/images/Screenshot%202026-11-13%20at%2021.53.08.pngg) <br>





   

