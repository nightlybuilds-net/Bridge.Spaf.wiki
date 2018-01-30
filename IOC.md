* IoC Registering  <a name="ioc"></a>

#### Bridge.IOC API:

```
public interface IIoc
    {
        void RegisterFunc<TType>(Func<TType> func);
        void Register(Type type, IResolver resolver);
        void Register<TType, TImplementation>() where TImplementation : class, TType;
        void Register<TType>() where TType : class;
        void Register(Type type);
        void Register(Type type, Type impl);
        void RegisterSingleInstance<TType, TImplementation>() where TImplementation : class, TType;
        void RegisterSingleInstance<TType>() where TType : class;
        void RegisterSingleInstance(Type type);
        void RegisterSingleInstance(Type type, Type impl);
        void RegisterInstance<TType>(TType instance);
        void RegisterInstance(Type type, object instance);
        void RegisterInstance(object instance);
        TType Resolve<TType>() where TType : class;
        object Resolve(Type type);
    }
```
 
SpafApp will auto register all types that end with "viewmodel". The auto registration will register as transient by default. You can change this behaviour simply adding [SingleInstance] attribute to you viewmodel.

See Bridge.IOC test runner [HERE](http://tests.markjackmilian.net/bridgeioc/) 

HERE a SpafApp.cs file

```
public class SpafApp
    {
        public static IIoc Container;
        
        public static void Main()
        {
            Container = new BridgeIoc();
            ContainerConfig(); // config container
            Container.Resolve<INavigator>().InitNavigation(); // init navigation

        }

        private static void ContainerConfig()
        {
            // navigator
            Container.RegisterSingleInstance<INavigator, BridgeNavigatorWithRouting>();
            Container.Register<INavigatorConfigurator, CustomRoutesConfig>(); 

            // messenger
            Container.RegisterSingleInstance<IMessenger, Messenger.Messenger>();

            // viewmodels
            RegisterAllViewModels();

            // register custom resource, services..

        }

        #region PAGES IDS
        // static pages id

        public static string HomeId => "home";
       
        #endregion

        #region MESSAGES
        // messenger helper for global messages and messages ids

        public static class Messages
        {
            public class GlobalSender { };

            public static GlobalSender Sender = new GlobalSender();

            public static string LoginDone => "LoginDone";

        }


        #endregion

        /// <summary>
        /// Register all types that end with "viewmodel".
        /// You can register a viewmode as Singlr Instance adding "SingleInstanceAttribute" to the class
        /// </summary>
        private static void RegisterAllViewModels()
        {
            var types = AppDomain.CurrentDomain.GetAssemblies().SelectMany(s => s.GetTypes())
                .Where(w => w.Name.ToLower().EndsWith("viewmodel")).ToList();

            types.ForEach(f =>
            {
                var attributes = f.GetCustomAttributes(typeof(SingleInstanceAttribute), true);

                if (attributes.Any())
                    Container.RegisterSingleInstance(f);
                else
                    Container.Register(f);
            });

        }
    }
```

With this registration:
```
Container.RegisterSingleInstance<INavigator, BridgeNavigatorWithRouting>();
```
spafapp is registering the Navigation service with routing, so browser address will change and back/forward browser button are enabled. If you don't need routing you can register the navigator as follows:

```
Container.RegisterSingleInstance<INavigator, BridgeNavigator>();
```