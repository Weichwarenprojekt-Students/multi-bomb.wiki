# IntelliJ

## Create an artifact
1. Open Project Structure -> Project Settings -> Artifacts
2. Click "+" and select JAR -> From modules with dependencies...
3. Select the main class (MB.java) and a directory for the manifest (out directory)

## Build the JAR
1. Open Build -> Build Artifacts...
2. Click on Build
The jar can then be found in the specified output directory (should be something like "out/artifacts/Multi_Bomb_jar/")

## Create Installer
Create debian package with shortcut (only possible on linux):
```
jpackage \
    --input . \
    --name Multi-Bomb \
    --main-jar Multi-Bomb.jar \
    --linux-shortcut \
    --type deb \
    --icon <path_to_icon_in_general>
```

For further information:
https://docs.oracle.com/en/java/javase/14/docs/specs/man/jpackage.html