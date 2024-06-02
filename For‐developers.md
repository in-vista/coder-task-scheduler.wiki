In this page information for extending the WTS (as a dotnet core developer) is described.

# How does the WTS work?
This section describes how the WTS works in general. Within the WTS, workers run to perform tasks. A worker is an extension of the `BackgroundService` class. Generally, the worker addresses an associated service when the worker is started, executed or stopped.

# Workers/Services

## Base worker

The `BaseWorker` is the base on which all other workers run. This is where the lifecycle is handled. The 'run scheme' determines when the worker can perform its tasks. The `BaseWorker` ensures that, when shutting down or in case of problems, the service does not crash and writes the information to the logs.

In addition, the `BaseWorker` provides a method to overwrite which is called as soon as the run scheme allows it. This method is implemented by the specific workers.

## MainWorker/MainService.

The `MainWorker/MainService` is responsible for managing configurations. In it, configuration files are read and, if necessary, ConfigurationWorkers are started or stopped. The `MainWorker/MainService` is also responsible for ensuring that configurations are stopped correctly when the WTS is shut down to prevent them from being stopped while performing actions.

The `MainWorker` is automatically started at application startup as a singleton.

## ConfigurationsWorker/ConfigurationsService.

The `ConfigurationsWorker/ConfigurationsService` is responsible for executing a 'run scheme' within a configuration. This includes;
* reading the actions associated with the given `timeID`
* requesting the required services for the action types to be executed
* actually executing the actions.
Executing the actions includes calling the appropriate 'action service' and keeping track of the returned 'result set'.

The `ConfigurationsWorker` is started by the `MainService`. A separate `ConfigurationsWorker` is started for each 'run scheme' in each configuration file. These are started within a scope on a separate thread; the scope persists as long as the `ConfigurationsWorker` is not stopped.

## CleanupWorker/CleanupService.

The `CleanupWorker/CleanupService` is responsible for cleaning up the WTS. This includes log files written to the server and the `wts_logs` table in the database. The cleanup is performed when the WTS is started and then executed depending on the run scheme set. By default, the cleanup is executed every night at 00:00 and logs older than 14 days are deleted.

The `CleanupWorker` is automatically started at application startup as a singleton.

## How to add a new worker
1. Create a new worker within the "Workers" folder and let it inherit from the `BaseWorker` class;
2. Add a constructor that expects at least an `IBaseWorkerDependencyAggregate` and pass it to the base constructor. This will automatically give the `BaseWorker` all the dependencies needed via the 'aggregate pattern';
3. Call `Initialize` in the constructor;
4. Implement the `ExecuteActionAsysnc` method, it will be called automatically by the `BaseWorker`;
5. Add the worker to `Program.cs` for dependency injection, depending on the type of worker:<br>**Global worker** (to be started directly): Add a hosted service to the `ConfigureHostedServices` method, for example `services.AddHostedService();`. The worker is started as a singleton;<br>**Worker to be started by a service**: Add a scoped service to the `ConfigureWtsServices` method, for example `services.AddScoped()`;. The worker can be requested through a service provider in a scope;
6. Write documentation for the new worker.

# Add a new actiontype
An "action type" is a specific type of action that the WTS can perform when executing a "run scheme," such as executing a query or invoking an HTTP API request. An action type is composed of several classes that work together to ensure that the action can be executed with the appropriate settings. In this section, we describe how to add a new action type to the WTS.

1. Create a new folder within "Modules" with the name of the action type.
2. Create folders for "Interfaces", "Models" and "Services", see also the construction of already existing modules.
3. Create a model with the wanted properties for the action and let it inherit from `ActionModel` and at least add to the class the attribute `[XmlType("<New type name>")]` (for example `[XmlType("Query")]`).
4. Create an interface for the service, it can be left empty and used for dependency injection.
5. Create a service, let it inherit from the interface from step 4, `IActionsService` and `IScopedService`.
6. Implement the functions of the `IActionsService`.
7. Add a group array property of the model from step 3 to the `ConfigurationModel`, this allows the new action type to be initialized **in** a group. Add to the property the attributes `[XmlArray("<New type name, plural>")]` and `[XmlArrayItem(typeof(<New class>))]` (for example, `[XmlArray("Queries")]` and `[XmlArrayItem(typeof(QueryModel))]`).
8. Add an array property of the model from step 3 to the `ConfigurationModel`, this allows the new action type to be initialized **outside** of a group. Add the `XmlElement("<New type>")]` attribute to the property (for example, `XmlElement("Query")]`).
9. Add both arrays to the `actionSets` within `ConfigurationsService` in the `GetAllActionsFromConfiguration` method, this will add the new action types to be executed.
10. Add a case for the model from step 3 to `ActionsServiceFactory` with the interface from step 4, this allows the appropriate service for the action to be loaded.
11. Write documentation for the new action type in the "Settings" wiki, use the same structure as the other documents. And add it to the fields of the Configuration.

# Logging
Logging within the WTS is done using the `LogHelper` to keep the way of logging the same and to apply the LogSettings everywhere. The `LogHelper` is a static class with methods for the different log levels.

Within the `LogHelper` the log settings (from the `Appsettings.json` file) are used to determine whether the message may be logged in the desired log level and log scope. An own logger must be provided to find out from which class the log comes.

See [LogLevel Enum (Microsoft.Extensions.Logging)](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel?view=dotnet-plat-ext-6.0) for more information about Microsoft's log levels.

See Log settings in this Wiki for more information on log scopes.

Examples of logging in the code;
```
// Log informatie
LogHelper.LogInformation(logger, LogScopes.StartAndStop, RunScheme.LogSettings, "Log informatie.");

// Log error
LogHelper.LogError(logger, LogScopes.RunBody, LogSettings, "Log error");

// Log error via globale log
LogHelper.Log(logger, LogLevel.Error, LogScopes.RunBody, LogSettings, "Log error");
```

## Steps for adding a log scope
1. Add an enum value to `LogScopes`;
2. Add a property to `LogSettings` to enable or disable logging of the new enum value;
3. Add a two cases in the `Log` method of the `LogHelper`:
    1. The first in combination with a `when` statement to determine if the scope may be logged;
    2. The second to trap when the scope should not be logged;
4. Expand the documentation of Log settings to include the new scope.
