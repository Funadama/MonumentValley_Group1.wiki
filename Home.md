## 1. NO N-GONS

Meshes should have no N-Gons ( Faces with more than 4 points of connection ( 5 verticies on one face and above)). Make sure there are no N-Gons on the mesh before export.

<img width="440" height="280" alt="image" src="https://github.com/user-attachments/assets/d5c314e1-f3bb-43da-acc1-f933e400b4b9" />

## 2. Polycount

Small props should have the least amount of polygons possible no more than 150 tris especially for props that will be duplicated repeatedly
Larger props like the towers should have no more than 3500 (preferable around 1000 or less per separate sections)

## 3. Exporting

Use FBX
Make sure that origin points are placed logically, like on the bottom corner of a mesh or the at the center of the base. 
Movable objects should be exported per object and set to the world origin (Have the pivot point of the object be at the center of the world( First set cursor to world origin then do selection to cursor).
In the geometry tab while exporting, make sure smoothing is set to SMOOTHING GROUPS. 
Then export.

## 4. Texturing

Texture sizes should be 2048x2048, and for smaller props 1024x1024. 
UV-Unwrapping should be done with minimal stretching and maximum space usage in mind (use all the space on the uv!)

Textures should always be made in Substance Painter and with the provided Substance Material.
Always set these materials to Roughness: 1.
The lineart should always be done with the normal brush with the Roughness set to 1, to not have any reflections on the models.

For bigger props and assets, the UV-map should have all the smaller props on it as well, for efficiency. That way we won't have too many materials in Unreal Engine.



