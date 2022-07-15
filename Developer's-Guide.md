# Github

## Committing
- Commit often. ***Don't*** wait until the end of the day to commit. Whenever you complete a sub-task, commit it. If you start work on different files, that is usually a sign that you should commit.
- Commit names should always be specific, meaningful, and include a past tense verb. Sentence case only.
  - Good Examples:
    - `Hawk AI aiming accuracy improved`
    - `Collision damage implemented`
    - `Ship duplication bug fixed`
  - Bad Examples:
    - `Better aiming`
    - `ships now go crash`
    - `Fixed`
- If the commit name does not fully explain the changes in a commit, then add a commit description. Descriptions should be complete sentences.
- If your code does not compile prefix your commit with [Does not compile] Ex: `[Does not compile]Started work on cannon module`

## Branching
- Create branches ***only*** when starting work on a new issue. Each issue should have an associated branch with the same name.
- Avoid merging with any branch other than master.
- Don't merge your branch into master without first creating a [pull request](https://github.com/Hexrin/Voidsinger/wiki/Developer's-Guide#pull-requests).
- Create your branch using the issue create branch button.
<img width="265" alt="image" src="https://user-images.githubusercontent.com/56327428/174495651-07850c0a-186a-40e7-9913-2c4d64782504.png">

***

# File System

## Naming Conventions
All assets should follow one of the following naming conventions:

* `[Prefix]_[Feature Name]`
* `[Prefix]_[Feature Name]_[Asset Name]`
* `[Prefix]_[Feature Name]_[Asset Name]_[Asset Number]`

Examples:

* `T_Tree_Leaf`
* `DA_Tree_Stats`
* `SM_Rock_Small_12`
* `SM_Rock_Small_3`
* `BP_PlayerCharacter`

### Prefixes

| ***File Type***   | ***Prefix*** | ***File Type***            | ***Prefix*** | ***File Type***   | ***Prefix*** | ***File Type***   | ***Prefix*** |
|-------------------|--------------|----------------------------|--------------|-------------------|--------------|-------------------|--------------|
| Texture           | T            | Blueprint                  | BP           | Data Asset        | DA           | Wave              | W            |
| Material          | M            | Widget Blueprint           | WBP          | Data Table        | DT           | Metasound         | MS           |
| Material Instance | MI           | Blueprint Function Library | BFL          | Curve Table       | CT           | Sound Class       | SC           |
| Niagara Emitter   | FXE          | Blueprint Macro Library    | BML          |                   |              | Sound Class Mix   | SMX          |
| Niagara System    | FXS          | Blueprint Interface        | BI           |                   |              | Sound Attenuation | SA           |
| Niagara Function  | FXF          | Enum                       | E            |                   |              |                   |              |
| Static Mesh       | SM           | Structure                  | F            |                   |              |                   |              |
| Paper Sprite      | S            |                            |              |                   |              |                   |              |
| Skeletal Mesh     | SKM          |                            |              |                   |              |                   |              |

### Feature Name

This should be the main feature that the asset is related to but not necessarily what the asset is, and can be shared with assets with different functions.

### Asset Name

This should be what the asset actually is as specifically as possible, and can be shared ***only*** with assets with the same purpose. Only necessary if the feature requires multiple assets.

### Asset Number

This should be unique to the asset. Only necessary if there are other assets with the same purpose.

## Hierarchy

```
|-- Content
    |-- Plants
    |-- Trash
    |-- NPCs
    |-- Game Management
|-- Source
    |-- Syrup
        |-- Plants
        |-- Trash
        |-- NPCs
        |-- Game Management
```