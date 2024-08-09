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

**Step 5:** Right click `Unify.uproject` file and click on Genereate Visual Studio project files

![wewewe](https://github.com/user-attachments/assets/1a987080-c0fb-4c76-8865-bf1e4f1a3e66)

**Step 6:** Open the project solution in your favorite IDE, I use JetBrains Rider IDE for UnrealEngine.

**Step 7:** Implementation, we will need to change few things to implement the plugin.

- Navigate to `Unify.h` header file in your IDE solution files 

![wdwd](https://github.com/user-attachments/assets/0ab97f51-c8bd-4512-b0af-e083f40d51ca)

- Now, you will need to enable Compile Gameplay Interaction plugin code by changing `COMPILE_GAMEPLAY_INTERACTION` value from 0 to 1 

![wwww](https://github.com/user-attachments/assets/a53f9a09-874f-461c-b88b-6432f0460b96)

- Now, you will need to navigate to `UnifyPlayerController.h` and edit the code shown in the image below, by uncommenting the UFUNCTION & UPROPERTY and then commenting the macro.

![wewew](https://github.com/user-attachments/assets/e4c12a5e-deb0-4e61-a111-eed2c25fa249)

The code in `UnifyPlayerController.h` should look like this after editing

![Capturewdwdw](https://github.com/user-attachments/assets/dff9cdb6-07e5-4155-a206-0b5f66ded2c1)

- Now, in your IDE navigate to `Plugins/GameplayInteraction/GameplayInteraction.Build.cs` and add `Unify` to the `PublicDependencyModuleNames`

![ewewew](https://github.com/user-attachments/assets/810b1183-e10c-4a96-b302-8c2e48511e82)



