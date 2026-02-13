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

## 2. Lines Between Nodes
The lines between nodes should be clear for other developers and should immediately show which node they connect to. Try to avoid line crossings as much as possible and try to go through as few nodes as possible with the lines. Make sure the nodes are readable and aligned from left to right.

**Good example:**

![Good example](https://github.com/user-attachments/assets/5e103f4f-9696-4ea2-b6a1-1d2d1090007c)

**Bad example:**

![Bad example](https://github.com/user-attachments/assets/45d54c34-96f1-4b64-9b9e-f6a409000e83)
