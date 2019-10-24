## 2. Traces, exceptions and plugin execution as dependencies
Example configuration can be found [here](https://github.com/delegateas/XrmFramework/tree/AI-Method-2/XrmOrg/XrmOrg.XrmSolution/Plugins).

The second method of logging extends on the first by timing each execution and tracking them as dependencies, 
such that a timeline of plugin execution is formed in AI.
We keep correlation of each trace item, but add a visual representation of our traces.
<br />The timeline and logs would look like this:
![Trace timeline of method 2](full_timeline.png)
![Trace logs of method 2](full_logs.png)
### Setting it up
Start by adding AI to your project and build, [explained here](./Adding-Application-Insights-tracing#adding-application-insights-to-the-plugins-project).
1. Copy DGTracingService and IDGTracingService into your plugins project (find it [here](https://github.com/delegateas/XrmFramework/tree/AI-Method-2/XrmOrg/XrmOrg.XrmSolution/Plugins) under the Services folder)
2. Insert your instrumentation key at the top of DGTracingService
   - It is also possible to fetch the instrumentation key with the `OrganizationService` that resides in the `LocalPluginContext` constructor step 4 uses
3. Inside `Plugin.cs` Add the following attribute above the `LocalPluginContext` constructor
```C#
internal IDGTracingService DGTracingService {
    get;

    private set;
}

```
4. Inside `Plugin.cs`s `LocalPluginContext` constructor below line containing `this.TracingService = (ITracingService)serviceProvider.GetService(typeof(ITracingService));` add 
```C#
this.TracingService = new DGTracingService(this.TracingService, this.PluginExecutionContext.CorrelationId);
this.DGTracingService = (IDGTracingService)this.TracingService;

```
5. Add the following before the Try block in the `Execute` function inside `Plugin.cs`
```C#
var startTime = DateTime.UtcNow;
var timer = System.Diagnostics.Stopwatch.StartNew();
```
6. Inside the Catch section of the Try/Catch/Finally section add this to the top
```C#
timer.Stop();
localcontext.DGTracingService.TraceException(e);
```
7. Inside the finally section of the Try/Catch/Finally section add this to the top
```C#
timer.Stop();
localcontext.DGTracingService.TraceDependency(
    localcontext.PluginExecutionContext.MessageName,
    localcontext.PluginExecutionContext.PrimaryEntityName, 
    this.ChildClassName,
    startTime, timer.Elapsed);
```
8. If you wish to show trace class names without namespace, add the following attribute above the `Plugin` constructor
```C#
protected string ChildClassNameSimple{
    get;
    private set;
}
```
And add this inside the `Plugin` constructor
```C#
this.ChildClassNameSimple = childClass.Name;
```