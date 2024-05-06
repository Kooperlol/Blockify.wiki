# Step 1 - Get the Blockify plugin
Download it from the [GitHub Releases](https://github.com/Kooperlol/Blockify/releases) and upload it to your server's plugins folder.<br>
Make sure you have [PacketEvents](https://github.com/retrooper/packetevents) installed on your server, as it is required for Blockify to run.

# Step 2 - Get the dependency
Follow the steps on [Jitpack](https://jitpack.io/#Kooperlol/Blockify) to depend on the plugin.<br>
For Gradle, change `implementation` to `compileOnly`.<br>
For Maven, add  ``<scope>provided</scope>`` to the dependency.

# Step 3 - Depend on Blockify in your plugin.yml
```
depend:
- Blockify
```