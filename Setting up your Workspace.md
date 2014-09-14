This page helps you setting up your local workspace to start developing for (or with) the SpongeAPI.

# Prerequisites
* [Java JDK installed](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Java 6 is recommended but not required for compilation. 
* [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-standard-44/lunar) or [IntelliJ IDEA](http://www.jetbrains.com/idea/download/) installed.
* Git installed. If you aren't familiar with git I recommend using [SourceTree](http://www.sourcetreeapp.com/).

# Short Instructions
1. Clone this repository using `git clone https://github.com/SpongePowered/SpongeAPI.git`.
2. `cd` into the created directory
3. run `./gradlew $EDITOR` (`gradlew.bat $EDITOR` on windows), where `$EDITOR` is either `idea` or `eclipse` depending on your preference.

# Detailed Instructions
## Getting Started:

1. [Fork](https://help.github.com/articles/fork-a-repo) the repo.
2. Clone the mod from **YOUR** forked repo using `git clone https://github.com/<YOUR USERNAME>/Sponge`

## Using Eclipse
1. Do `./gradlew eclipse`
2. Start Eclipse using your repo folder as workspace

## Using IntelliJ IDEA

1. Do `./gradlew idea`
2. Start IDEA and open the project
3. Add the following VM parameters to the server run configuration: 

## FAQ
### Where do I type the 'command'?
* For windows: SHIFT + RIGHTCLICK in your repo folder and select `Open Command Prompt Here`.
* For Linux and Mac: Open Terminal (Located in `/Applications/Utilities` in Mac) type `cd /your/workspacefolder` and type these commands inside: (Note: use `./gradlew` instead of `gradlew`)
* On Mac, you can also open Terminal and type in `cd ` (*MIND THE SPACE*), and open the workspace folder in Finder, and drag the folder icon next to the title into the Terminal then hit enter.
* If you don't see the "Minecraft Server" application in IDEA, you may have opened the project before running `gradlew idea`.  If you haven't made any customizations, you can remove the .idea folder, and re-open the project using the Sponge.ipr file.