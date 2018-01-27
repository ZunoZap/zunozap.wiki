ZunoZap provides an API for developing Plugins! Your plugin's main class should extend the class [me.isaiah.zunozap.plugin.PluginBase](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/me/isaiah/zunozap/plugin/PluginBase.java) & should have a `plugin.txt` file containing the main class that extends [PluginBase](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/me/isaiah/zunozap/plugin/PluginBase.java).

Example `plugin.txt`:

```yml
mainClass: me.name.plugin.MyPlugin
```
Your main class witch extends [PluginBase](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/me/isaiah/zunozap/plugin/PluginBase.java) is referenced as "plugin class" in the rest of this page.

To start making your plugin you need a [PluginInfo](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/me/isaiah/zunozap/plugin/PluginInfo.java)

```java
public class MyPlugin extends PluginBase {
    @Override
    public PluginInfo getPluginInfo() {
        return new PluginInfo("My plugin name", "My first plugin description", "1.0");
    }
}
```

If your plugin requires ZunoZap to be a specific version or higher you can set the `minBrowserVersion` in your PluginInfo
```java
public class MyPlugin extends PluginBase {
    @Override
    public PluginInfo getPluginInfo() {
        PluginInfo info = new PluginInfo("My plugin name", "My first plugin description", "1.0");
        info.minBrowserVersion = "0.4.0";
        return info;
    }
}
```

Your plugin can execute "events" when certain stuff happens, for example onLoad, onTabCreate, onURLChange, onPopup, and others; A full list of the events can be found in the [PluginBase source](https://github.com/ZunoZap/zunozap/blob/master/ZunoZap/src/main/java/me/isaiah/zunozap/plugin/PluginBase.java).

For example if you what your plugin to output "Running version _version number_" on start you just override the onLoad method:
```java
public class MyPlugin extends PluginBase {
    @Override
    public PluginInfo getPluginInfo() {
        PluginInfo info = new PluginInfo("My plugin name", "My first plugin description", "1.0");
        info.minBrowserVersion = "0.4.0";
        return info;
    }

    @Override
    public void onLoad(Stage stage, Scene scene, TabPane tabBar){
        System.out.println("[MyPlugin]: Running version " + getPluginInfo().version);
    }
}
```
