# AutoCAD Object Recognition Plugin

AutoCAD .NET plugin that finds and counts every copy of a selected drawing element, even when the element is not a block but just loose lines and circles.

On large electrical plans, symbols such as sockets, switches and luminaires are often drawn as plain geometry instead of blocks, so AutoCAD cannot count them. This plugin replaces counting them by hand.

https://github.com/user-attachments/assets/e3915de5-cb92-4a2f-914b-94db38587bf6

## How it works

1. Select one instance of the symbol you want to count.
2. Run the `Lines` command.
3. The plugin searches the whole drawing for matching geometry, highlights every match and reports the total count.

Two elements are a match when their geometry agrees:

- **Lines:** same linetype, lineweight and length.
- **Circles:** same linetype, lineweight and radius.
- **Relative layout:** the distance and angle between the parts are compared, so a copy is found even when it is moved or rotated.

## Tech

- C# / .NET Framework 4.7.1
- AutoCAD .NET API (`accoremgd`, `acdbmgd`, `acmgd`)
- Built against AutoCAD 2021

## Project structure

| File | Purpose |
|---|---|
| `Lines/myCommands.cs` | `Lines` command entry point |
| `Lines/Functions.cs` | Selection, geometry comparison and matching logic |
| `Lines/FoundObjects.cs` | Containers for the matched components |
| `Lines/myPlugin.cs` | Plugin initialization |

## Build and run

1. Open `Lines/Lines.sln` in Visual Studio.
2. If AutoCAD is installed somewhere else, update the reference paths to the AutoCAD DLLs (`accoremgd.dll`, `acdbmgd.dll`, `acmgd.dll`).
3. Build, then in AutoCAD run `NETLOAD` and select the built `Lines.dll`.
4. Run the `Lines` command.
