> [!IMPORTANT]
> This fork is archived and no longer maintained. Use [udarmolota/zomdroid](https://github.com/udarmolota/zomdroid) instead.

# Zomdroid-

**Zomdroid-* is a launcher for [Project Zomboid](https://projectzomboid.com) on mobile Android devices.*

> [!NOTE]
> This application is **not developed by The Indie Stone** and is **not affiliated with them** in any way.

## Features

- Supports **Project Zomboid Build 41** (tested on 41.78.7) and **Build 42** (up to 42.7, versions 42.8 and later are not supported) 
- Supports **Lua mods**
- Supports **external controllers** with remapping and input preview
- Supports **multiplayer** (direct IP connect, no Steam relay)

[Discord](https://discord.gg/dv28MgtaNn)

## System requirements 

- Android 11
- 3GB of free RAM (usually achievable on devices with at least 5-6GB of total RAM)
- 10-15 GB of free internal storage for downloading and installing the game

## Roadmap

Planned features in order of priority:
 UI refinement, Google Play release.
 
 request features on discord: @etonedemid or my mail etonedemid@gmail.com
 
## Prebuilt binaries and JARs

Prebuilt binaries and JARs are located in the `app/src/main/assets/dependencies` folder,  
**except** for **Box64** and **GLFW**, which are built alongside the Zomdroid APK.

All Zomdroid dependencies—**except Box64 and GLFW**—can be either:
- Built from the [zomdroid-dependencies](https://github.com/liamelui/zomdroid-dependencies) repository  
  (Mesa, LWJGL, Assimp, JNIWrapper, GL4ES, zomdroid-agent), or
- Downloaded from official sources (FMOD, standard GNU/Linux libraries, JRE from PojavLauncherTeam, SQLite JDBC)

phone
  
## Supporting Development

**Huge thanks to @Vannyk for supporting!**

This is an independent project, Donate if you wish!

[Ko-fi](https://ko-fi.com/etonedemid)

- USDT (TRC20): `TCJ4HMJF3JHQG66khYTj98Em7v74j3cry9`
- Bitcoin: `bc1qaeypp2m5h74alrmhyu4zvzf3yyf58k6mcw7868`
- Monero: `45npN9u6zMFE7xMxfszfWBX2jdDdtZaogcGex4s5D7QDNsGPtbXjtjtXpbx9cnxLaKXC1KzGgckN2fMwrYrw5yqPTG2KiPj`

## Feedback

Please report issues or suggest features via GitHub Issues

## Credits & Third-Party Sources

- [Zomdroid](https://github.com/liamelui/zomdroid) - the base of the project

- [OpenJDK](https://github.com/openjdk/jdk) (Android port by [PojavLauncherTeam](https://github.com/PojavLauncherTeam/android-openjdk-build-multiarch)) - Used as the Java backend

- [Box64](https://github.com/ptitSeb/box64) - Used as the emulation backend

- [GL4ES](https://github.com/ptitSeb/gl4es) - Used as the rendering backend

- [Mesa](https://gitlab.freedesktop.org/mesa/mesa) - Used as the rendering backend (Zink, Freedreno Turnip driver)

- [ByteBuddy](https://github.com/raphw/byte-buddy) - Used for java agent creation and runtime code generation

- [ANTLR](https://github.com/antlr/antlr4) - Used for shader parsing and lexing

- [GLFW](https://github.com/glfw/glfw) - Library for OpenGL, OpenGL ES and Vulkan development on the desktop (required by Project Zomboid)

- [LWJGL](https://github.com/LWJGL/lwjgl3) - Java game library (required by Project Zomboid)

- [Assimp](https://github.com/assimp/assimp) - Asset loading library (required by Project Zomboid)

- [FMOD](https://www.fmod.com/) (proprietary) - Audio library (required by Project Zomboid)

- [SQLite JDBC](https://github.com/xerial/sqlite-jdbc) - Library for accessing and creating SQLite database files in Java (required by Project Zomboid)

- [liblinkernsbypass](https://github.com/bylaws/liblinkernsbypass) - Library that provides access to the hidden linker namespace functionality on Android 9+

- [Winlator](https://github.com/brunodev85/winlator), [Termux](https://github.com/termux/termux-app), and [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) - Served as inspiration and guidance

