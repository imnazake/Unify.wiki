### Downloading and Locating the Gameplay Interaction Plugin

**Step 1:** 
Download the Gameplay Interaction plugin from the Epic Games Launcher for whatever engine version you wish to use from 5.2 and above.

**Step 2:** 
After downloading, you can find the plugin in the following directory:

`{EngineDirectory}/Plugins/Marketplace/GameplayInteraction`

![Capturewwww](https://github.com/user-attachments/assets/04a7357f-00b7-483c-80f6-7f5f2a17048a)

**Step 3:** Make sure your project is closed (the editor is not running), then copy the `GameplayInteraction` plugin folder to your project and paste it inside the `Plugins` folder.

* **Note:** Create the `Plugins` folder if it does not exist already, and paste the `GameplayInteraction` folder in there.

See the image below for reference:

![dwdw](https://github.com/user-attachments/assets/1eddb31b-0a48-4832-bc1f-ec62141cfbf3)
![qqqq](https://github.com/user-attachments/assets/89ba3d6d-394e-4c38-a322-2b5f6ec94930)

**Step 4:** Open your project in Unreal Editor, and go to `Edit > Plugins > Gameplay` category. Ensure that the plugin "Gameplay Interaction" is enabled. If it's not, click on the enable checkbox to the left, and you might be prompted to restart the editor.

See the image below for reference:

![www](https://github.com/user-attachments/assets/6aab8dbe-b056-4caa-ba18-69eddceb88b2)

**Note:** Also, make sure the `Gameplay Abilities`, `Enhanced Input`, `Common UI`, `Modular Gameplay` plugins are enabled in your project.

**Step 5:** Now let's get to the implementation. If your project is a Blueprint project (does not have C++ code), you will need to do this step to make it a C++ project.

Go to `Tools > New C++ Class` and choose `PlayerController` and another new class for `PlayerState`, or whatever class you would like to use for the Gameplay Ability System component, which is required to use the Gameplay Interaction plugin.

**Note:** For multiplayer games, it's recommended to put the Gameplay Ability System component in the `PlayerState` or the `Character` (I prefer `PlayerState`). For single-player games, it probably does not matter; you can even put it in the `PlayerController` class.
I'm going to use the player state in this case.

See the image below for reference:

![347748980-aafafbf3-5a04-445a-8783-5ded7ba0b83f](https://github.com/user-attachments/assets/9edad7be-e678-4151-a2d1-c89163b91b1f)
![347749981-69aa4067-e8f6-4af1-ae61-79318dbbb8e9](https://github.com/user-attachments/assets/8048aff1-bf37-4871-9f8f-c91dbd2ca7a7)

