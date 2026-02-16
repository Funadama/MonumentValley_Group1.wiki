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

