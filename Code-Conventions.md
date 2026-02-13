## 1. Unreal assets presets

* What File 							|	Prefix
* Blueprint								|	BP_
* Widget Blueprint                    	|	WBP_
* Blueprint Interface                 	|	BPI_
* Enumeration                         	|	E_
* Structure                           	|	S_
* Function Library                    	|	FL_
* Macro Library                       	|	ML_
* Components (Blueprint/Actor)        	|	Comp_
* CurveFloat/LinearColor/Table/Vector 	|	Curve_
* DataTable                           	|	DT_
* PhysicalMaterial                    	|	PM_
* ParticleSystem                      	|	PS_
* PhysicsAsset                        	|	Phys_
* Materials 							|	M_
* Material Instances 					|	MI_

## 2. Variable Naming Conventions

* Use **PascalCase** for all variable names.
* Make variable names descriptive and meaningful; avoid vague names like Temp1, TestVar, etc.
* **Local Variables Prefix:** L_
* **Constants / Magic Numbers:** All constants should have descriptive variable names

### Examples:
```
L_PlayerStats
```


## 3. Commenting Guidelines

* **All code should be in comments**.
* **Comment Colors:**
  - Red = Delete / Deprecated Code
  - Yellow = Temporary / Work in Progress
  - Grey = Default / Standard Comments
  - Black = Comment inside comment

### Examples:


## 4. Lines Between Nodes
The lines between nodes should be clear for other developers and should immediately show which node they connect to. Try to avoid line crossings as much as possible and try to go through as few nodes as possible with the lines. Make sure the nodes are readable and aligned from left to right.

**Good example:**

![Good example](https://github.com/user-attachments/assets/d3641dee-63eb-40de-ac42-c673f3f3123e)

<img width="1372" height="384" alt="image" src="https://github.com/user-attachments/assets/e64fd2d5-df0c-4d52-84ab-1cc8e4c3c5ff" />

**Bad example:**

![Bad example](https://github.com/user-attachments/assets/45d54c34-96f1-4b64-9b9e-f6a409000e83)
