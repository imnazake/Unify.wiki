### Downloading and Locating the Gameplay Interaction Plugin

**NOTE: If an image is not clear, right click it and choose `Open Image In New Tab`**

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

**Step 5:** Open the project solution in your favorite IDE, I use JetBrains Rider IDE for UnrealEngine.

* Go to `Unify.Build.cs` file and add `GameplayInteraction` to the `PublicDependencyModuleNames`

![sssss](https://github.com/user-attachments/assets/92678ec4-b143-418c-a104-dd05b552e196)

**Step 6:** Right click `Unify.uproject` file and click on Genereate Visual Studio project files

![wewewe](https://github.com/user-attachments/assets/1a987080-c0fb-4c76-8865-bf1e4f1a3e66)

**Step 7:** Open the project solution in your favorite IDE, I use JetBrains Rider IDE for UnrealEngine.

**Step 8:** Implementation, we will need to change few things to implement the plugin.

- Navigate to `Unify.h` header file in your IDE solution files 

![wdwd](https://github.com/user-attachments/assets/0ab97f51-c8bd-4512-b0af-e083f40d51ca)

- Now, you will need to enable Compile Gameplay Interaction plugin code by changing `COMPILE_GAMEPLAY_INTERACTION` value from 0 to 1 

![wwww](https://github.com/user-attachments/assets/a53f9a09-874f-461c-b88b-6432f0460b96)

- Next, you will need to navigate to `UnifyPlayerController.h` and edit the code shown in the image below, by uncommenting the UFUNCTION & UPROPERTY and then commenting the macro.

![wewew](https://github.com/user-attachments/assets/e4c12a5e-deb0-4e61-a111-eed2c25fa249)

The code in `UnifyPlayerController.h` should look like this after editing

![0000](https://github.com/user-attachments/assets/b410f37f-2e7a-4a06-9e08-72844ff34018)

- Next, in your IDE navigate to `Plugins/GameplayInteraction/GameplayInteraction.Build.cs` and add `Unify` to the `PublicDependencyModuleNames`

![ewewew](https://github.com/user-attachments/assets/810b1183-e10c-4a96-b302-8c2e48511e82)

- Next, in your IDE navigate to `Plugins/GameplayInteraction/Public/Core/Abilities/GameplayAbility_Interact.h` and change the parent class to use `UnifyGameplayAbility.h` and same for `Plugins/GameplayInteraction/Public/Core/Abilities/GameplayAbility_Interaction.h` change it to use `UnifyGameplayAbility.h` also the same case for `Plugins/GameplayInteraction/Public/Core/Abilities/GameplayAbility_Interaction_ShowOptions.h` like in the picture below

![qqqqq1](https://github.com/user-attachments/assets/6994e6af-d6b3-4ce8-9aa9-da9a6d85279f)
![qqqq2](https://github.com/user-attachments/assets/519fbca9-0618-41b0-b97f-45c9ab1aa786)
![qweqweqwe](https://github.com/user-attachments/assets/a23385cd-56e4-4883-9f60-89472936ba2f)

We're pretty much done here, now just compile the project and launch the unreal editor from IDE or manually.

- When you open the unreal engine editor, go to `Project Settings > Collision` and make sure you add the collision presets in the pictures below.

![0111](https://github.com/user-attachments/assets/2af9d030-8a34-4a7b-9eaf-a1c527724c93)
![0222](https://github.com/user-attachments/assets/0eeecac7-0ae4-40bc-a9b0-a69160bd37ab)

- Next, navigate to `Plugins/GameplayInteraction/Content` 

![Capturewewe](https://github.com/user-attachments/assets/8d7ce15e-e1bc-4e23-9a62-fea270bca346)

- Few things to setup here, if you navigate to `Input/Configs` you will most likely find an invalid input config asset. you can select it and press delete button to remove it, if it does not exist no worries, we will create a new one anyway.

* Right click and choose `Miscellaneous > Data Asset` 

![wwewewe](https://github.com/user-attachments/assets/b1e1c52b-3a05-4738-8bdb-7d01c18a37ab)

* Then, search for `Unify` or `Input` and choose `UnifyInputConfig` then press `Select`

![wewewqqqqq](https://github.com/user-attachments/assets/d18176d6-6c0f-4e87-831e-f481360ac91e)

* You may rename it however you like, I renamed it to `UIC_GameplayInteraction` in this case, UIC short for UnifyInputConfig

![qweqwe](https://github.com/user-attachments/assets/1a9b6b79-6316-474f-bbfb-dd3ce25bc2f5)

- Next, open that data asset `UIC_GameplayInteraction` and add 2 entries to `Ability Input Actions` and add the gameplay interaction input actions like mentioned in the picture below, make sure they also have the same input pressed/released triggers

![wwwqq](https://github.com/user-attachments/assets/18e0747c-e77e-4174-8a65-78c75d8f910f)

- Next, Navigate to `Plugins/GameplayInteraction/Content/Core/AbilitySets`, you will most likely find an invalid data asset class, simply just select it and press delete button, if it does not exist no worries we will create a new one anyway.

* Create a new data asset by right clicking and choosing `Miscellaneous > Data Asset` then searching for `Unify` and selecting `UnifyAbilitySet` and press `Select`

![qweqwessss](https://github.com/user-attachments/assets/af6b8cf3-b553-41d3-939e-d4ef8d7518d5)

* Now rename the newly created data asset however you like, I renamed it to `UAS_GameplayInteraction` with UAS short for UnifyAbilitySet

- Next, open the `UAS_GameplayInteraction` and add 2 entries to `Granted Abilities` like the picture below

![weqwqqq](https://github.com/user-attachments/assets/af5f02e4-2911-4520-81d5-43900c91b57d)

- Next, go to `Unify/Content/Characters` and open `BP_Unify_Character` blueprint under `Variables` `Unify > Input` Category click on `Input Configs`
And on the left side panel add a new input config and select the one we recently created `UIC_GameplayInteraction`

![qewqeqwe](https://github.com/user-attachments/assets/f8f7b793-9695-4868-b80a-4d779bf41d24)

* Next, under the same category `Unify > Abilities` select `Ability Sets` and on the left side panel add a new ability set and select the one we recently created `UAS_GameplayInteraction`

![wewewewew](https://github.com/user-attachments/assets/d8f75c07-b719-48a2-8fdd-5487180abede)

- Next, go to plugin content folder and navigate to `Content/Core/Abilities` and open `GA_Interact` ability blueprint and make sure the `Activation Policy` is set to `On Spawn`

![qweqweqwe](https://github.com/user-attachments/assets/1b894d04-0e0a-4873-858c-3d9c5bc568ca)

* Also make sure the `GA_Interact` ability blueprint tasks are using the collision profiles that we added earlier to the project settings like in the picture below.

![Captureqwqeqweqwe](https://github.com/user-attachments/assets/5f3803f3-5dc6-457a-9974-39f1cd532d3e)

**- NOTE: If you encounter errors with abilities like OpenDoor, CloseDoor, Open GarageDoor, Close GarageDoor etc... Its because of an invalid cast the player controller, you can replace it like shown in the picture below to fix that error for all these abilities blueprint in `CanActivateAbility` function**

![qwdqwdwwww](https://github.com/user-attachments/assets/47ca0913-11a7-4476-b7f9-655b9029d47e)

- Next, lets setup the UI elements. First navigate to Unify Content folder `Content/UI/Menus` and create an activatable widget inheriting from `UnifyActivatableWidget` and call it `W_InteractionMenu` then open it and add the interaction menu options to it like in the picture below.

* I added a border with black brush color and made the background transparent.

![Captureqweweqwe](https://github.com/user-attachments/assets/b6d331d4-4f15-457c-acad-559bfd24017e)

* Now, close this widget blueprint and go to `GA_Interact_ShowOptions` ability blueprint, which can be found in plugin content folder `Content/Core/Abilities` and open it and in `Push Content to Layer for Player` node select the widget we just created then save and close the ability.

![qweqweqwe](https://github.com/user-attachments/assets/42b9b9c0-9ac6-42e7-a920-0b8c0e3e15fd)

- Next, go to Unify content folder and navigate to `Content/UI/HUD` and open `W_HUD` widget and under the Overlay element add the following elements
`WBP_Interaction_Indicator` like in the picture below.

![qweqwe](https://github.com/user-attachments/assets/64bd8631-b6b3-4409-97b2-3aafc2697a82)

* Next, add another element under the same overlay, which is `WBP_Interaction_Timed_Indicator` like the picture below.

![wqeqweqwaaaa](https://github.com/user-attachments/assets/74def84f-6135-446c-99b5-488ffd9eef1c)

* NOTE: Make sure to change the visibility of these 2 added elements to `Collpased` initially.

- Next, to setup the outline material, you will need to add a post process volume to your Level and set `Infinite Extent (Unbound)` to true

![qweqwesss](https://github.com/user-attachments/assets/ad23ea09-ffda-403a-9dae-98098d5ad4f0)

* Next, add the outline material to be used by the post process volume, and select `MI_Outline` which is provided by the gameplay interaction plugin.

![qqqqq](https://github.com/user-attachments/assets/c2838a1a-6e2a-4298-942b-64226708af55)

* Next, check if every entity does implement `IOutlineDrawingEntityInterface` in blueprint, for example go to plugin content folder `Content/Entities` and open `BP_Door` blueprint and check if the interface is implemented in blueprint in order for outline to function properly.

![qweqweqwe](https://github.com/user-attachments/assets/476a006e-9857-4f4d-bab0-48bc34db29d9)

* NOTE if not implemented, you should implement to look like this, double click (with mouse left click) on every interface function to implement it like this

![qwdqwdqwqd00](https://github.com/user-attachments/assets/513000a4-e467-444a-9f51-89dd21dd6c78)
![qweqwe111](https://github.com/user-attachments/assets/85ce05b7-6547-4143-9bd2-3e506f35e274)
![wwqeq333](https://github.com/user-attachments/assets/d62a7807-662d-496c-84e3-15fbffaf6e9f)

- Next, drag an interactive entity from the plugin Content folder in `Content/Entities` and place it in your level.

![qweqwe](https://github.com/user-attachments/assets/d4ff74c9-9aae-49ee-b5b0-d70a8baa94a0)
![qweqweaaa](https://github.com/user-attachments/assets/d2ccc9e9-02aa-4a38-889b-70a398fa62b3)

- Now press play to test it and walk to the placed entity and try to interact with it.

![fwfwfw](https://github.com/user-attachments/assets/0eb4194c-5a1d-422d-aed5-571b7c4a366e)

_Note: You can go to each entity blueprint and customize the interaction behavior. You can also check out the `Unify` demo project source code for more information on how to implement input handling for your project, you can also use it as a foundation project to build up on._