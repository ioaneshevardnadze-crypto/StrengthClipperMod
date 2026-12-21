STRENGTHCLIPPER - setup
1. Install JDK 21. Install ffmpeg (https://www.gyan.dev/ffmpeg/builds/) and either add it to PATH
   or put ffmpeg.exe into  .minecraft/StrengthClipper/
2. Easiest build: generate a template at https://fabricmc.net/develop for YOUR Minecraft version,
   then copy the files in src/ over it (and match gradle.properties versions).
   Then run:  gradlew build   -> jar is in build/libs/StrengthClipper-1.0.0.jar -> put in .minecraft/mods
3. Audio: run  ffmpeg -list_devices true -f dshow -i dummy
   Put the names into .minecraft/StrengthClipper/config.properties :
     mic=Microphone (your device name)
     loopback=virtual-audio-capturer     (game sound + Simple Voice Chat; needs "Screen Capture Recorder"/virtual-audio-capturer or Stereo Mix)
4. Keys: F8 start/stop, Numpad1 / 2 / 3 = clip last 15 / 30 / 60 s. (rebind in Controls)
5. Folders: StrengthClipper/Videos (long recordings), StrengthClipper/Medal Clipper (clips).
