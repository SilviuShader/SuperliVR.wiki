# Perequisites

* Latest Unity 2022 LTS version
* Steam VR must be installed
* Git

# Project structure

## Namespaces

All scripts specific to the application must be placed inside the SuperliVR folder and its subfolders. The namespaces in which the classes are defined must follow the structure of the directories. 

For example: the script `PlayerInteractions.cs` is located in `Scripts/SuperliVR/Movement`, so the `PlayerInteractions` class is in the `SuperliVR.Movement` namespace.

## VR Wrapper

There is a singleton class called `VRHelper` which is meant to be a wrapper over the specific implementation details of various VR systems. It wraps both `SteamVR` and `OpenVR`. The instance of this class can be found in the Resources folder as it's a `ScriptableObject` type of singleton. This detail was deliberate so that the parameters of the instance can be tweaked in the inspector.

The `VRHelper` class contains a field that returns true if the user is in VR mode and false otherwise.

## VR and Desktop mode

We want the game to work both in VR and standalone mode. That's why no component should depend on anything Desktop/ VR specific (which includes input, rendering, tracking and so on). Components that do depend on VR/ Desktop interactions should provide methods through which they receive the data that they need. Those methods have to be called by VR/ Desktop specific components.

For example: The class `PlayerInteractions` needs a `Vector2` variable that defines the movement direction. In the case of VR, this value should be taken from the left VR controller, while in the case of Desktop this value should be given by the WASD keys. There are 2 components that give that `Vector2` to the `PlayerInteractions` class. One for VR and one for desktop. They both require the `PlayerInteractions` component and call the `Move` function with the correct value.

VR specific components should only work in VR mode, and Desktop components should only work in Desktop mode. These specific components should check if the user is in VR mode or Desktop mode using the variable that specifies this in `VRHelper`.

## Components

The components should be as modular as possible. We (often) don't want components that implement whole mechanics/ systems. When code is repeated in multiple components, we might consider breaking the repeating part of code into a separate component, or moving it to an existing component for which it is suitable. If the code is generic enough and has nothing to do with specific components, it has to be moved inside an utility class.

For example: if the VR controller for one mechanic is similar to the Desktop one in terms of math, the common code should be moved inside the class that takes the input from those controllers.

Another example: if 2 ore more classes implement the same formula that is not present in Unity's math library, that formula should be moved inside a static Math class called `MathHelper` (and another namespace should also be created for it, something like `Utils`).

## URP

The project uses `URP`, which means that only `URP` materials are valid. If assets are imported from the `Asset Store`, they may not have materials compatible with `URP`. If this happens, the materials should be manually migrated by changing the shader to an `URP` one (for example `Lit`) and then reassigning the textures.

## Input

### Desktop

In the case of Desktop mode, the input is handled by the new `Unity Input System`. This means that for each new movement type in the game, an action should be defined and also it's corresponding bindings. Since we'll only have on control scheme, the actions should be defined in the `Player Input Actions` file from the `Input` folder. This input is sent to scripts via `Invoke Unity Events`. This means that for each action defined, a `GameObject` should be specified and the method where we want to receive the input.

### VR

In the case of VR Mode, the input is defined using the `Steam Input` system. Actions and bindings are manually defined using the `SteamVR` UI. Right now they are directly used and referenced by the code, but we might add a wrapper on top of them.

## C# conventions

* Function/ Methods names should be defined using `PascalCase`.
* Class/ Structure names should be defined using `PascalCase`.
* Interfaces are defined using `PascalCase` and they are prefixed with `I` (for example: `IShape`)
* Local variables are defined using `camelCase`.
* Public or protected variables and properties are defined using `PascalCase`.
* Private variables are defined using `camelCase` and they are prefixed with `_` (underscore).
* When we are allowed, we prefer to use `var` instead of specifying the type of the variable.
* In the case of public variables we prefer using properties instead (If the situation allows us to because public variables and properties behave differently. Properties are not serialized.)
* Methods that don't modify variables/ properties should be defined as `static`.
* Inside a class, the content will be defined in the following order: internal data structures, variables, properties and lastly methods. For each element inside a class, the order is the following: `public`, `protected` and then `private`. `static` elements will be defined after the class specific elements.
* When we have an `if`, a `for` or a `while`, and there is only one line of code inside of it, we will remove the curly brackets.
* That functions that only contain one line of code will be transformed into `body expressions`.
* The access level of the class contents will be manually specified for each element (by default, everything is `private`). 