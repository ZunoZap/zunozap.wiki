ZunoZap provides an API for developing Plugins! Your plugin's main class should extend the class [me.isaiah.zunozap.plugin.PluginBase](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/me/isaiah/zunozap/plugin/PluginBase.java) & should have a `plugin.txt` file containing the main class that extends the [Plugin](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/com/zunozap/api/Plugin.java) class.

Example `plugin.txt`:

```yml
mainClass: me.name.plugin.MyPlugin
```
Your main class for your plugin will extend the [Plugin](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/com/zunozap/api/Plugin.java) class.

To start making your plugin you need a [PluginInfo](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/com/zunozap/api/PluginInfo.java) annotation.

```java
@PluginInfo(name = "YourPluginName", description = "My first plugin description", version = "1.0")
public class MyPlugin extends Plugin {
}
```

If your plugin requires ZunoZap to be a specific version or higher you can set the `minBrowserVersion` in your PluginInfo
This value only accepts doubles & therefore only the major releases of ZunoZap (ex 0.7, not 0.7.1)
```java
@PluginInfo(name = "Your plugin Name", description = "description", version = "1.0", minBrowserVersion = 0.7)
public class MyPlugin extends Plugin {
}
```

Your plugin can execute "events" when certain stuff happens, for example onLoad, onTabCreate, onURLChange, onPopup, and others; A full list of the events can be found in the [Plugin class source](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/com/zunozap/api/Plugin.java).

For example if you what your plugin to output "Running version _version number_" on start you just override the onLoad method:
```java
@PluginInfo(name = "Your plugin Name", description = "Plugin description", version = "1.0")
public class MyPlugin extends Plugin {

    @Override
    public void onLoad(Stage stage, Scene scene, TabPane tabBar){
        System.out.println("[MyPlugin]: Running version " + getPluginInfo().version);
    }

}
```
