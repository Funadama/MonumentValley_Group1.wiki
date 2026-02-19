## 1. Unreal assets presets

|WhatFile|Prefix|
|-|-|
|Blueprint|BP_|
|Widget Blueprint|WBP_|
|Blueprint Interface|BPI_|
|Enumeration|E_|
|Structure|S_|
|Function Library|FL_|
|Macro Library|ML_|
|Components(Blueprint/Actor)|Comp_|
|Curve Float/Linear Color/Table/Vector|Curve_|
|Data Table|DT_|
|Physical Material|PM_|
|Particle System|PS_|
|Physics Asset|Phys_|
|Materials|M_|
|Material Instances|MI_

## 2. Variable Naming Conventions

* Use **PascalCase** for all variable names.
* Make variable names descriptive and meaningful; avoid vague names like Temp1, TestVar, etc.
* **Local Variables Prefix:** L_

### Examples:
```
L_PlayerStats
```

## 3. Magic Variables

* Create variables for values that make sense depending on the context.
* Name variables clearly to indicate their purpose.
### Examples of magic variables that should be replaced:
```
Speed of a character
Offset in a position
```
### Examples of magic variables that are fine:
```
Variables in a print string
Math that doesn’t get changed
```

## 4. Commenting Guidelines

* **All code should be in comments**.
* **Comment Colors:**
  - Red = Delete / Deprecated Code
  - Yellow = Temporary / Work in Progress
  - Grey = Default / Standard Comments
  - Black = Comment inside comment

### Example:
![Good example](https://github.com/user-attachments/assets/31f308b8-8de3-4dc1-8d5c-c25bf4efd7b8)


## 5. Lines Between Nodes
The lines between nodes should be clear for other developers and should immediately show which node they connect to. Try to avoid line crossings as much as possible and try to go through as few nodes as possible with the lines. Make sure the nodes are readable and aligned from left to right.

**Good example:**

![Good example](https://github.com/user-attachments/assets/d3641dee-63eb-40de-ac42-c673f3f3123e)

**Bad example:**

![Bad example](https://github.com/user-attachments/assets/45d54c34-96f1-4b64-9b9e-f6a409000e83)

## 5. Event Dispatchers
* Event Dispatchers should always start with 'On'.
* They should have names that clearly indicate their purpose.

## 6. Categories
* Variables  
```
* If more than 3 variables aren’t in a category
* Local variables: if there are more than 5, they should be in a category
* If public or editable in the editor
```
* Functions
```
* If the functions belong together
* If the function is callable in the editor
```
Example:

<img width="165" height="162" alt="image" src="https://github.com/user-attachments/assets/511c0be8-953d-42ba-9859-847c02d47b7c" />
<img width="192" height="181" alt="image" src="https://github.com/user-attachments/assets/f347508b-98d9-4fc2-841c-ba7334493482" />



## 7. Extra's
* Macros | Only if it can't be a function.
* Sequence nodes | Try not to use them, only if necessary (Don't use them for code cleanup).
* Collapsed nodes | Never use them.