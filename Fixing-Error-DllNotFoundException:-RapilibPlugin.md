# InteractML How-to Guide

## Fixing Error DllNotFoundException: RapilibPlugin

InteractML relies on a C++ machine learning backed called Rapidlib in the form of a dll imported into your project. You can find it under Assets/Plugins/x64/RapidLibPlugin.dll for Windows or Assets/Plugins/RapidLibPlugin.bundle for MacOS.

However, **some computers present the issue of needing a dependency to the C++ SDK** that manifest in the following error in the Unity console:
![](https://media.discordapp.net/attachments/728985452966838273/731617803416764446/unknown.png?width=1443&height=229)