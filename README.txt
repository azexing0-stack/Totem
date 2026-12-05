DyXingg Totem FX - source project
Target: Minecraft Java 1.21.11 / Fabric / Java 21

IMPORTANT: This is a source project, not a compiled installable .jar. It has not been compiled or tested in Minecraft in this environment.

Current prototype behavior:
- Hooks the client-side vanilla totem activation status event.
- Emits alternating customizable colored dust sparks and soul-fire particles.
- Creates config/dyxingg-totem-fx.properties on first launch.

Config keys:
enabled=true
primaryColor=111111
secondaryColor=FFFFFF
particleCount=28
particleSize=1.15

Colors are hexadecimal RGB without the #. Edit the config file while Minecraft is closed, then relaunch.

Build on a computer with Java 21 and internet access:
1. Open this folder in IntelliJ IDEA or another Gradle-capable IDE.
2. Run: gradle build
3. The remapped mod jar should be in build/libs/.
4. Put the resulting jar in .minecraft/mods with Fabric Loader and Fabric API for 1.21.11.

This prototype does not yet include an in-game Mod Menu color picker, and the flame texture itself remains Minecraft's standard soul-fire color; the configurable colors apply to the spark particles.
