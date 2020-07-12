# InteractML How-to Guide

## Fixing Error DllNotFoundException: RapilibPlugin

InteractML relies on a C++ machine learning backed called Rapidlib in the form of a dll imported into your project. You can find it under Assets/Plugins/x64/RapidLibPlugin.dll for Windows or Assets/Plugins/RapidLibPlugin.bundle for MacOS.

However, **some computers present the issue of needing a dependency to the C++ SDK** that manifest in the following error in the Unity console:

![](https://media.discordapp.net/attachments/728985452966838273/731617803416764446/unknown.png?width=1443&height=229)

In order to solve this error, follow the next simple steps.

1. Open Visual Studio Installer in your computer

![](https://media.discordapp.net/attachments/728985452966838273/731621573009604708/unknown.png)

2. Select your Visual Studio installation (in my case Visual Studio Community 2017) and click More > Modify

![](https://media.discordapp.net/attachments/728985452966838273/731621626130595870/unknown.png)

3. Finally untick or tick (or tick if it is unticked by default) the module **Desktop Development with C++**. Then click Install in the bottom right corner.

![](https://media.discordapp.net/attachments/728985452966838273/731621681147412561/unknown.png)

4. After the installation is complete, restart Unity and try using one of the example scenes. Enjoy! 