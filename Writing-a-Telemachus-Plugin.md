# Plugins With Telemachus

It is possible to add your own API strings to Telemachus, easily allowing data to be accessed from your mod via any Telemachus interface. This can be done without adding any explicit dependency on your mod e.g. your users will not need to have Telemachus installed.

To do so, these steps need to be followed:
* Create a class with a certain interface
* Return function delegates to handle particular API strings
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
Whereupon once registered, requesting data from the API, say, `http://localhost:8085/telemachus/datalink?a=plugin.available&b=plugin.somevalue` returns:

    {"a":true,"b":"plugin.somevalue"}

## API Function form
As shown in the example above, your API handling functions should be of the following form:

```c#
    private object PluginIsAvailable(Vessel v, string[] args)
    {
        return true;
    }
```
Where:
* **Vessel v** is a reference to the vessel being evaluated. Currently, this is always the active vessel, although this may change in the future as Telemachus is expanded.
* **string[] args** are any arguments passed to the API string in string form, as in `plugin.apiWiithParam[2,"some"]`. If no arguments were passed, this will be an empty array.

As far as return values go, it should be easily serializable - at the moment, what this means in practice is something that can be processed by [SimpleJSON](https://github.com/facebook-csharp-sdk/simple-json)'s default serialization strategy e.g. Dictionaries, Enumerables (potentially nested) but ultimately plain types (int, string, bool, double etc), and potentially POD classes. Binary data is not treated differently, but this is planned to change in the future.

## Registration via Reflection

Your class instance also needs to be registered, but you probably do not want to make an explicit dependency on Telemachus. To do so, use reflection to register a class instance, like this:

```c#
using System.Linq;

...

Action unloader = null;
var myPluginInstance = new TelemachusSamplePlugin();
try {
    unloader = (Action)AssemblyLoader.loadedAssemblies.First(x => x.name == "Telemachus").assembly
        .GetType("Telemachus.PluginRegistration")
        .GetMethod("Register")
        .Invoke(null, new[] { myPluginInstance }); // <- Your plugin class is inserted here
} catch (NullReferenceException)
{
    // The registration failed; Telemachus probably isn't installed.
} catch (System.Reflection.TargetInvocationException ex)
{
    // The registration failed, possibly due to the plugin form. ex.InnerException has the details
}
```
The single return value from invoking this function is an Action delegate, to be used if you wish to Deregister your API. This can be stored if you wish, and simply be invoked by:

    unloader();

Which will remove your plugin from the API chain, and remove all existing handlers that your plugin has returned. You could then, e.g. re-register your plugin class to completely refresh your API handlers.