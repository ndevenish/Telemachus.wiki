# Plugins With Telemachus

It is possible to add your own API strings to Telemachus, easily allowing data to be accessed from your mod via any Telemachus interface. This can be done without adding any explicit dependency on your mod e.g. your users will not need to have Telemachus installed.

To do so, two steps need to be followed:
* Create a class with a certain interface
* Pass an instance of the class to Telemachus via reflection

## Class Instance

When registering your plugin, you will pass Telemachus an instance of a class you have created. The members of this class are evaluated via reflection, so you do not need to explicitly inherit any interface or parent class.

The minimal layout for a plugin class is one that matches, *but does not have to inherit from*, the following interface:
```c#
interface IMinimalTelemachusPlugin
{
    string[] Commands { get; }
    Func<Vessel, string[], object>  GetAPIHandler(string API);
}
```
Where the purposes of each member are:
* **Commands** Is a property that returns a list of all the API strings that the plugin recognises; This can include explicit entries e.g. `myplugin.SOMEVALUE`, or even wildcards if you want to take over an entire section of the API; `myplugin.*`. Any non-wildcard entries will be evaluated first, and since plugins are evaluated in order registered, if another plugin has registered the same string domain then they will get the registration.
* **GetAPIHandler** Is how your API strings get evaluated. Every time an API variable matching your Command strings is requested, and is not matched by Telemachus or any of the plugins registered before you, this method on your plugin instance is called, with the name of the API string that has been requested. You should return a delegate function that accepts a `Vessel` and a string array of arguments, and returns the evaluated object. Telemachus will cache the delegate so that this method is only called on unrecognised API keys.

Here is a simple example of a working Telemachus plugin class that has an availablity test, and otherwise echoes back whatever API string it is passed:
```c#
public class TelemachusSamplePlugin
{
    public string[] Commands { get { return new[] { "plugin.*", "plugin.available" }; } }

    private object PluginIsAvailable(Vessel v, string[] args)
    {
        return true;
    }

    public Func<Vessel, string[], object> GetAPIHandler(string API)
    {
        if (API == "plugin.available") return PluginIsAvailable;

        return (vessel, args) =>
        {
            UnityEngine.Debug.Log("Evaluating variable " + API);
            return API;
        };
    }
}
```
Whereupon requesting data from the API, say, `http://localhost:8085/telemachus/datalink?a=plugin.available&b=plugin.somevalue` returns:

    {"a":true,"b":"plugin.somevalue"}

## Registration via Reflection

To do so, use reflection to register a class instance:

```c#
var myPlugin = //[Create an instance of your plugin class here]
try {
    var unloader = (Action)AssemblyLoader.loadedAssemblies.First(x => x.name == "Telemachus").assembly
        .GetType("Telemachus.PluginRegistration")
        .GetMethod("Register")
        .Invoke(null, new[] { myPlugin }); // <- Your plugin class is inserted here
} catch (NullReferenceException)
{
    // The registration failed; Telemachus probably isn't installed.
}
```