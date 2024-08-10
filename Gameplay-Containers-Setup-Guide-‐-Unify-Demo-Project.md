### Getting the demo project

To get the demo project, you can either clone the repository [here](https://github.com/imnazake/Unify) or manually download it, currently its for unreal engine version 5.3 or higher

### Downloading and Locating the Gameplay Containers Plugin

**NOTE: If an image is not clear, right click it and choose `Open Image In New Tab`**

**Step 1:** 
Download the Gameplay Containers plugin from the Epic Games Launcher for whatever engine version you wish to use from 5.1 and above.

**Step 2:** 
After downloading, you can find the plugin in the following directory:

`{EngineDirectory}/Plugins/Marketplace/GameplayContainers`

![347741896-726acb1a-c65a-438b-9baa-c7ba21a60868](https://github.com/user-attachments/assets/11f0770d-2245-4e63-af11-7cb9bfb60bc3)

**Step 3:** Make sure your project is closed (the editor is not running), then copy the `GameplayContainers` plugin folder to your project and paste it inside the `Plugins` folder.

* **Note:** Create the `Plugins` folder if it does not exist already, and paste the `GameplayContainers` folder in there.

See the image below for reference:

![356566180-1eddb31b-0a48-4832-bc1f-ec62141cfbf3](https://github.com/user-attachments/assets/6fdc33ca-f18e-4864-9a85-60193df0b344)
![Captureewewewe](https://github.com/user-attachments/assets/25e6b4a0-93bf-4bed-bd57-8158b10f3bb3)

**Step 4:** Open your project in Unreal Editor, and go to `Edit > Plugins > Gameplay` category. Ensure that the plugin "Gameplay Containers" is enabled. If it's not, click on the enable checkbox to the left, and you might be prompted to restart the editor.

See the image below for reference:

![wewewe](https://github.com/user-attachments/assets/6ef6b68c-79a1-438f-95b4-1ea9586826d1)

**Step 5:** Open the project solution in your favorite IDE, I use JetBrains Rider IDE for UnrealEngine.

* Go to `Unify.Build.cs` file and add `GameplayContainers` to the `PublicDependencyModuleNames`

![qweqwe](https://github.com/user-attachments/assets/5926be5f-6fb5-410d-a221-4f3a53c6aedb)

**Step 6:** Right click `Unify.uproject` file and click on Genereate Visual Studio project files

![wewewe](https://github.com/user-attachments/assets/1a987080-c0fb-4c76-8865-bf1e4f1a3e66)

**Step 7:** Implementation, we will need to change few things to implement the plugin.

- Navigate to `Unify.h` header file in your IDE solution files 

![sdsdsd](https://github.com/user-attachments/assets/32503e33-ae80-4505-8699-5a79feef7936)

- Now, you will need to enable Compile Gameplay Containenrs plugin code by changing `COMPILE_GAMEPLAY_CONTAINERS` value from 0 to 1 

![sdsdsd](https://github.com/user-attachments/assets/343b22f2-4afb-48f0-8058-960e637c7e4e)

- Next, you will need to navigate to `UnifyPlayerController.h` and edit the code shown in the image below, by uncommenting the UFUNCTION & UPROPERTY and then commenting the macro. Follow the images below.

![qweqwe](https://github.com/user-attachments/assets/43bcad00-09a0-4614-b736-59e4f0b8efb1)
![qweqwessss](https://github.com/user-attachments/assets/9f5e5555-4af4-49ff-8cab-3a452576cd62)
![qweqwssss](https://github.com/user-attachments/assets/e78e7c26-34d1-4f54-91e5-3ca6cb5245f0)
![we000](https://github.com/user-attachments/assets/21b85dd5-b5d2-4266-b11a-811a78204bd9)
![wqdqwd](https://github.com/user-attachments/assets/f96888ea-8817-4b0b-b1a6-bd70a7ba075e)
![ewewew](https://github.com/user-attachments/assets/06a3ccaf-ecc6-44d5-a06d-4f27a73940a7)

- Next, go the `UnifyPlayerController.cpp` and make sure there's no errors or missing includes.

![wewewe](https://github.com/user-attachments/assets/4453f222-e4fb-4e9e-8269-0676b1176cd4)
![Capturewewe](https://github.com/user-attachments/assets/5f6371da-d2af-40e2-a8c0-97baaff04420)
![wwww](https://github.com/user-attachments/assets/91074c24-1414-4e12-9545-2fff3fa4ea16)

- Next, go the character class for `Unify` demo project, which can be found in `Character` folder `UnifyCharacter.h`

![wdwdwd](https://github.com/user-attachments/assets/7dc658ac-8dd5-46c1-b3e3-70d8d9f22171)
![dwdwd](https://github.com/user-attachments/assets/e3cc1267-6e7f-40b4-9286-e23188c0dda1)
![qweqwe](https://github.com/user-attachments/assets/347412fa-8d80-487f-992f-62195d477072)
![wewewsss](https://github.com/user-attachments/assets/7f0b69ae-a966-44b5-bfd5-122df17dc411)

- Next, go the `UnifyCharacter.cpp` and make sure there's no errors or missing includes.

![fefefe](https://github.com/user-attachments/assets/df3eee05-5a75-4e7e-842d-c1efbd262d2e)

- Next, in your IDE navigate to `Plugins/GameplayContainers/GameplayContainers.Build.cs` and add `Unify` to the `PublicDependencyModuleNames`

![Capturewewewe](https://github.com/user-attachments/assets/851f287f-5c2a-4633-9342-3b7aee5316c3)

- Next, navigate to `Plugins/GameplayContainers/Core/Abilities` and edit `GameplayAbility_Base.h` header file and change the ability parent class to use `UnifyGameplayAbility` instead of the default one.

![wewewewe](https://github.com/user-attachments/assets/121fcdaf-ea46-4b4a-a2f3-d9b29d019e0e)
![ewewew](https://github.com/user-attachments/assets/9d6b798e-5d79-4940-a6c0-8b4164580111)

* Note: You will also need to change the constructor for these 3 ability classes in the gameplay containers plugin ( `GameplayAbility_Base`, `GameplayAbility_FromEquipment`, `GameplayAbility_FromItem` ) to match `UnfiyGameplayAbility` constructor

![Capturewewewe](https://github.com/user-attachments/assets/73c205a9-9d8c-4b6f-baec-dd2b294afc06)
![qweqwe](https://github.com/user-attachments/assets/ca44e158-9fe2-4c24-a973-679cf032c5a1)
![ewewe](https://github.com/user-attachments/assets/827f57e6-5771-46fa-91d7-870ec1cd85b1)
![wewewewww](https://github.com/user-attachments/assets/4e032f1f-ac94-4264-a6ac-56ed99043349)

- We're pretty much done here, now just compile the project and launch the unreal editor from IDE or manually.

