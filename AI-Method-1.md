## 1. Traces only
Example configuration can be found [here](https://github.com/delegateas/XrmFramework/tree/AI-Method-1/XrmOrg/XrmOrg.XrmSolution/Plugins).

This first method of logging sends the same trace Dynamics 365 logs to AI, 
but correlates traces across invocation.
<br />The logs would look like this:
![Trace logs of method 1](simple_logs.png)
### Setting it up
Start by adding AI to your project and build, [explained here](./Adding-Application-Insights-tracing#adding-application-insights-to-the-plugins-project).
1. Copy DGTracingService and IDGTracingService into your plugins project (find it [here](https://github.com/delegateas/XrmFramework/tree/AI-Method-1/XrmOrg/XrmOrg.XrmSolution/Plugins) under the Services folder)
2. Insert your instrumentation key at the top of DGTracingService
   - It is also possible to fetch the instrumentation key with the `OrganizationService` that resides in the `LocalPluginContext` constructor step 3 uses
3. Inside `Plugin.cs` add the following inside the `LocalPluginContext` constructor, below line containing `this.TracingService = (ITracingService)serviceProvider.GetService(typeof(ITracingService));`
```C#
this.TracingService = new DGTracingService(this.TracingService, this.PluginExecutionContext.CorrelationId);

```