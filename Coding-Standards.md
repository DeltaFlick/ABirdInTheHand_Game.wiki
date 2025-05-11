Coding standards for A Bird In The Hand


***


[PascalCase](https://www.theserverside.com/definition/Pascal-case) will be used for functions, methods and classes

**For example:**

* void CheckWinCondition();

* private void OnEnable();

* private Vector3 GetCameraForward();

[lowerCamelCase](https://www.techtarget.com/whatis/definition/lowerCamelCase) will be used for variables, which are always listed at the top of the script

**For example:**

* public float scoreAddAmount;

* public int totalPlayers;

* private bool gameEnded;


### Commenting

Comments will always start below the corresponding line
Proper use of spelling, grammar and punctuation throughout code


***


### Naming Conventions 

Scripts, prefabs, materials, folders and scenes are in PascalCase
No spaces between words

**For Example:**

* PlayerControls

* BirdPrefab

* StandardMaterial

* EnvironmentAssets

* MainMenu


Animations follow a different naming convention, using Name@Animation instead

**For example:**

* BudgieV1B@Fly

* BudgieV1G@Walk


Assets in the Unity hierarchy will follow naming conventions

**For Example:**

* PlayerManager

* TimerText

* GameController


***


### Exporting

All 3D game assets will be exported as .fbx files to be imported into unity
