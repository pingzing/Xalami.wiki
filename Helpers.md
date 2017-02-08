# Helpers
Xalami includes several static helper methods to make a few esoteric-but-useful operations easier.
## SynchronizationContext
### GetUIThreadAsync
Returns a reference to the UI thread. Useful when using Reactive Extensions.
```C#
public static async Task<SynchronizationContext> GetUIThreadAsync();
```

This helper method returns the current UI thread's SynchronizationContext. When, for example, a Reactive Extensions callback needs to modify the UI, being able to force it to execute on the UI thread is useful.

**Usage**

```C#
using Xalami.ExtensionMethods;

//namespace, class declaration, etc etc

var mainThread = await SynchronizationContextExtensions.GetUIThreadAsync();
```

## Task
### CompletedTask
Returns a Task that has already completed. Useful if you have a method that returns Task, but no async calls inside and do not wish to mark the method as async. Functionally equivalent to .NET 4.6's Task.CompletedTask.


**Usage**

```C#
using Xalami.ExtensionMethods;

//namespace, class, etc etc

// Here you have a non-async method, that does no async work, 
// but still must return a Task due to overriding a Task-returning method.
private override Task SomeMethod()
{
    //do some synchronous work here
    return await LocalTaskExtensions.CompletedTask;
}
```