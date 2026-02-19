# Unreal Scripts Pipeline

## 1. Setup & Preparation
- **Pull the latest develop branch**
  
  The developer checks Trello to see which task needs to be done.  
  Then they open SourceTree and check out the `develop` branch.  
  The developer ensures there are no uncommitted changes, if there are, they discard them.  
  After that, they pull the latest changes so they can start working on a new branch.
  
- **Create a new branch**
  
  The developer follows the [Naming Conventions](https://github.com/Funadama/MonumentValley_Group1/wiki/Gitflow) for the branch name,  
  using the corresponding user story number or name.
  
## 2. Development Phase

### Code (C++ / Blueprints)

The developer then follows the [Code Conventions](https://github.com/Funadama/MonumentValley_Group1/wiki/Code-Conventions) 
to implement the required changes in C++ or Blueprints.

## 3. Testing

The developer tests their changes locally in **Play-In-Editor (PIE)** 
and verifies that everything works as expected.

## 4. Commit & Push

The developer commits their work using the correct commit [message format](https://github.com/Funadama/MonumentValley_Group1/wiki/Gitflow#5-commits),
ensuring only relevant files are included.

## 5. Merge Request (MR)

The developer then creates a Merge Request with the [required information](https://github.com/Funadama/MonumentValley_Group1/wiki/Gitflow#4-merge-requests--code-review),
including a description of what was added or changed.

###  Conflicts

The developer who created the **Merge Request** is responsible for resolving any conflicts.
After resolving them, they must always test the project in Unreal to confirm everything works correctly.

# Art Pipeline

In this document we describe the route that all art assets take before they are implemented into the game, including responsibilities and final approval.
Our team works with Blender (3D modeling, rigging, animation), Substance Painter (texturing) and Unreal Engine (implementation and testing).

## Asset Route
All assets follow the same structured pipeline:

Concept → 3D Modeling → UV Unwrapping → Texturing → Rigging/Animation (if needed) → Implementation in Unreal → Testing → Lead Artist Approval → Merge into develop branch.

Each asset type (Character, Environment, UI, VFX) has its own folder inside the Art directory. Every asset is placed in its correct folder and committed to the art branch before being merged.

## Character Asset Pipeline

**Character Route**

`Concept → Lead Artist Approval → 3D Modeling → UV Unwrapping → Texturing → Rigging → Animation → Implementation in Unreal → Testing → Lead Artist Approval → Merge into develop branch.`

1. For character assets, the process starts with concept development. The character concept and visual direction are created first and approved by the Lead Artist.

2. After approval, the 3D model is created in Blender. The model is checked for clean topology and correct scale. The character is then UV unwrapped and textured in Substance Painter. Texture maps (BaseColor, Normal, Roughness, Metallic if needed) are exported and saved in the correct character folder.

3. Next, the character is rigged in Blender and animations are created. These animations are exported as .FBX files.

4. After this, the character model, textures and animations are imported into Unreal Engine. Materials are set up, an Animation Blueprint is created and connected to the Character Blueprint. Sound effects and particle effects are implemented where needed.

5. The asset is tested for bugs and errors in Editor and in a build. The Lead Artist performs a final quality check before the asset is merged.

## Environment Asset Pipeline

The environment starts with a 2D concept of the level. Based on this concept, the gameplay layout is created.

Environment models are created in Blender, UV unwrapped and textured in Substance Painter. The assets are exported as .FBX files and placed in the correct folder.

The models are then imported into Unreal Engine. Materials are assigned, assets are placed in the level and lighting is adjusted. The snow particle system is implemented in Unreal to match the winter setting.

The level is tested in Editor and in a build. After visual and technical verification by the Lead Artist, the assets are approved.

## UI Pipeline

The UI process starts with designing the main menu, logo, typography and interactive buttons.

UI elements are exported and imported into Unreal Engine. Widgets are created and connected via Blueprints together with the programmers.

The UI is tested in Editor and in a build, checked for readability and functionality before approval.

# Roles & Responsibilities

## Olesia – Lead Artist / Concept Artist
* Defines overall visual direction
* Creates character concept art
* Creates environment concept art
* Writes short backstory
* Creates animation reference sketches
* Conducts visual research
* Performs final visual approval before merge

## Wies – UI & Color Designer
* Designs main menu
* Creates logo and typography
* Designs interactive buttons
* Creates character color variations
* Refines small visual details

## Jilenko – 3D Artist / VFX Artist
* Creates moodboard and color palette
* Models characters and environment assets in Blender
* Performs UV unwrapping
* Creates textures in Substance Painter
* Implements snow particle system in Unreal

## Vash – Technical Artist / Animator / Audio
* Creates gameplay layout
* Performs rigging in Blender
* Creates character animations
* Imports assets into Unreal
* Sets up materials and Animation Blueprints
* Implements sound effects and music

## Isaac - Developer / Scrum master
* Plans Sprint retrospective
* Starts Daily scrum
* Informs the team about the scrum princeples
* Develops features into the game
* Actively gives merge request feedback 

## Wessel - Developer
* Develops features into the game
* Actively gives merge request feedback 

## Dylan - Developer
* Develops features into the game
* Actively gives merge request feedback 


# Lead Artist Control
Before any asset is merged into the develop branch, the Lead Artist verifies:

* Visual consistency with the style guide
* Correct scale and proportions
* Proper material setup
* Animation quality
* Correct implementation in Unreal Engine
* Only after approval is the asset considered production-ready.