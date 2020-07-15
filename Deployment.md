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
The logos can be found in the "Resources.General" package.

### Debian Or RPM Package
Simply run this command in the folder where the **Multi-Bomb.jar** and the **icon.png** are located at (only possible if you run jpackage on linux):
```
jpackage \
    --input . \
    --name Multi-Bomb \
    --main-jar Multi-Bomb.jar \
    --icon icon.png \
    --copyright "GPL-3.0 License" \
    --description "Multiplayer Bomberman" \
    --app-version 1.0 \
    --linux-shortcut \
    --type deb
```
For rpm just change the **--type** from **deb** to **rpm**.

### Windows Installer
Simply run this command in the folder where the **Multi-Bomb.jar** and the **icon.ico** are located at (only possible if you run jpackage on windows):
```
jpackage --input . --name Multi-Bomb --main-jar .\Multi-Bomb.jar --type msi --icon .\icon.ico --copyright "GPL-3.0 License" --description "Multiplayer Bomberman" --app-version 1.0 --win-shortcut --win-menu
```
For exe just change the **--type** from **msi** to **exe** 

### Further Information
https://docs.oracle.com/en/java/javase/14/docs/specs/man/jpackage.html