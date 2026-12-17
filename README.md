# UIExtension

Adds runtime extension points to Unreal Engine user interfaces.

## Integration

Place a UIExtensionPointWidget in a layout, then use UIExtensionSystem to register content for the matching extension tag.

## Installation

For a working example, clone [LyraFrameworkPublic](https://github.com/MIbnuSyaBan/LyraFrameworkPublic) with its submodules. To integrate this plugin separately, place the repository in `Plugins/UIExtension`, enable `UIExtension` in your project and rebuild the editor target with Unreal Engine 5.9.

**Plugin dependencies declared in [UIExtension.uplugin](UIExtension.uplugin)**

[CommonGame](https://github.com/MIbnuSyaBan/CommonGame)

## Credits

Original plugin by Epic Games, Inc. See the [Lyra Starter Game](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine) for the reference implementation. This repository contains the version maintained for [LyraFrameworkPublic](https://github.com/MIbnuSyaBan/LyraFrameworkPublic). The framework builds on Epic Games' [Lyra Starter Game](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine) and integrates modular plugins by [Chronicler Software](https://github.com/chronicler-software).

Existing copyright and license notices apply to their respective files.
