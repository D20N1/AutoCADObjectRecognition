# AutoCAD Object Recognition Plugin

AutoCAD .NET plugin that finds and counts every copy of a selected drawing element, even when the element is not a block but is drawn from plain lines.

Built to replace manual counting on large electrical plans.

https://github.com/user-attachments/assets/e3915de5-cb92-4a2f-914b-94db38587bf6

## How it works

1. Select one instance of the symbol you want to count.
2. Run the `Lines` command.
3. The plugin searches the whole drawing for matching geometry, changes the color of every match and reports the total count.

Two elements are a match when:

- **Each line** has the same linetype, lineweight and length.
- **The lines are arranged the same way:** distances and angles are measured relative to the first line, not to absolute positions, so copies anywhere in the drawing are found.

Circle matching is started in `Functions.cs` but is not finished yet.

## Tech

- C# / .NET Framework 4.7.1
- AutoCAD .NET API (`accoremgd`, `acdbmgd`, `acmgd`)
- Built against AutoCAD 2021

## Project structure

| File | Purpose |
|---|---|
| `Lines/myCommands.cs` | `Lines` command entry point |
| `Lines/Functions.cs` | Selection, geometry comparison and matching logic |
| `Lines/FoundObjects.cs` | Lists of the matched elements |
| `Lines/myPlugin.cs` | Plugin initialization |

## Build and run

1. Open `Lines/Lines.sln` in Visual Studio.
2. If AutoCAD is installed somewhere else, update the reference paths to the AutoCAD DLLs (`accoremgd.dll`, `acdbmgd.dll`, `acmgd.dll`).
3. Build, then in AutoCAD run `NETLOAD` and select the built `Lines.dll`.
4. Run the `Lines` command.
