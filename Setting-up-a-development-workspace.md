1. clone the repository using `git clone https://github.com/SpongePowered/Sponge.git`
2. `cd` into the created directory
3. run `git submodule update --init --recursive`
4. run `./gradlew setupDecompWorkspace $EDITOR` where $EDITOR is either "idea" or "eclipse" to your preference.
5. open the project in $EDITOR
6. set a JVM arg for "-Dfml.coreMods.load=org.spongepowered.mod.SpongeCoremod".
