The Command Line Parser Library offers to CLR applications a clean and concise API for manipulating command line arguments and related tasks. It allows you to display an help screen with an high degree of customization and a simple way to report syntax errors to the user. Everything that is boring and repetitive to be programmed stands up on library shoulders, letting you concentrate yourself on core logic. **The search for the command line parser for your application is over, with this library you got a solid parsing API constantly updated since 2005.**

## At glance
* Library available via NuGet: ``Install-Package CommandLine``.
* One line parsing using default singleton: ``CommandLine.Parser.Default.ParseArguments(...)``.

## Overview
The command line input, read from the standard entry point as string array, is then pushed in an instance of a custom type decorated with library attributes (see [mock objects](https://github.com/gsscoder/commandline/tree/master/src/tests/Mocks) from test project as reference). You just create this class with one field for each option value you want to make persistent (and a special field for non-option values). Rules about command line options are engraved in your custom type from library attributes.

## Consuming The Code
* **Source Inclusion.** The project is entirely written in C# and is also thought to be included in another (C#) project.
* **DLL Referencing.** Anyway you can reference the library as binary DLL file, consuming it from any .NET language.

Check changes to [Public API](https://github.com/gsscoder/commandline/blob/master/doc/PublicAPI.md).

## Reason To Use
1. Remove from each application the code specific for command line parsing.
2. Promote code reuse through a consistent, clear and easy to use API.
3. The API is lightweight, has no external dependencies and is easy to integrate within an application.
4. The project and its documentation are continuously updated and extended.
5. It has been used for years in closed and open source projects.
6. This project has also grown through the interaction of enthusiastic users and from constructive criticism.
7. Comments and various types of communication are taken seriously by the author.
8. Warp speed start with [templates](https://github.com/gsscoder/commandline/tree/master/src/templates).

## Read More
* [Quickstart](wiki/Quickstart)
* [Mapping Properties To Options](wiki/Mapping-Properties-To-Options)
* [Display A Help Screen](wiki/Display-A-Help-Screen)
* [Verb Commands](wiki/Verb-Commands)
* [Best Practices](wiki/Best-Practices)
* [Advanced Topics](wiki/Advanced-Topics)