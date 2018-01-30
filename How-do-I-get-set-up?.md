* To set up a SPA with Spaf you'll need two projects:
    1. An WEB project;
    2. A Class Library project

* Install Bridge.Spaf Package on Class Library Project

```
Install Package Bridge.Spaf
```
    

* Your Class Library will automatically include the following packages:
    1. Bridge.NET
    2. Bridge.Jquery
    3. Bridge.Ioc
    3. Bridge.Navigation
    4. Bridge.Messenger
    6. Retyped
    7. Retyped.Knockout
    8. Bridge.Spaf

Two classes will be added to your project:

	* SpafApp.cs 
		the entry point of you app that expose IOC container, pages IDs, messages.
        Auto Register NavigationService and all viewmodels
	* CustomRoutesConfig.cs
		a basic custom navigation configuration