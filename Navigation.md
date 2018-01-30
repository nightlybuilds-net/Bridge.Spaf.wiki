The NavigationConfig class explains to the SPA how to retrieve html pages location and controller through a list of PageDescriptor.

Page Descriptor class:
```
public class PageDescriptor : IPageDescriptor
    {
        public string Key { get; set; }
        public Func<string> HtmlLocation { get; set; }
        public Func<IAmLoadable> PageController { get; set; }
        public IEnumerable<string> JsDependencies { get; set; }

        public Func<bool> CanBeDirectLoad { get; set; }
        public Action PreparePage { get; set; }
    }
```

A page descriptor describes each page of you spaf application. A page is described by a Key (must be univoque id for a page), html location and a PageController.
CanBeDirectLoad => useful only with NavigationWithRouting.. tell to navigation service if a page can be directly navigated wit a full url, if false navigation service will redirect to home page.

It also defines which page is the "Homepage" and which is the SPA main body jquery element through Body and HomeId properties. 


```
class CustomRoutesConfig : BridgeNavigatorConfigBase
    {
        public override IList<IPageDescriptor> CreateRoutes()
        {
            return new List<IPageDescriptor>
            {
                new PageDescriptor
                {
                    CanBeDirectLoad = ()=>true,
                    HtmlLocation = ()=>"pages/home.html", // yout html location
                    Key = SpafApp.HomeId,
                    PageController = () => SpafApp.Container.Resolve<HomeViewModel>()
                },               

            };
        }

        public override jQuery Body { get; } = jQuery.Select("#pageBody");
        public override string HomeId { get; } = SpafApp.HomeId;
    }
```

### Navigation <a name="navigation"></a>


SPAF is able to Navigate from one page to an other using its Navigator. You have to pass to the Navigate() method the target page id, defined by the Key property of its PageDescriptor.

Navigator API:
```
public interface INavigator
    {
        IAmLoadable LastNavigateController { get; }

        /// <summary>
        /// Init the navigation. THis will subscribe to all anchors click too
        /// HRef anchor is spaf:XXX
        /// </summary>
        void InitNavigation();

        /// <summary>
        /// Enable href as spaf:pageID
        /// </summary>
        void EnableSpafAnchors();

        /// <summary>
        /// Navigate to a pageid
        /// </summary>
        /// <param name="pageId"></param>
        /// <param name="parameters"></param>
        void Navigate(string pageId, Dictionary<string, object> parameters = null);
    }
```


```
using Bridge.Navigation.Abstraction;
namespace FrontendBridge.Controllers
{
    
    public class HomeController : LoadableViewModels
    {
        private readonly INavigator navigator;

        public HomeController(INavigator navigator)
        {
            this.navigator = navigator;
            
			this.MyObj = new Obj
            {
                OnEventFired = id =>
                {
                    this.navigator.Navigate("test", new Dictionary<string, object>
                    {
                        { "id" , id }
                    });
                }
            };
        }
	}
}
```

Auto Navigation is managed by SpafApp by anchor like:

```
<a href="spaf:pageID">Another Page</a>
```
On startup those anchors are automatically enabled. You can manually enable those anchors using navigator.EnableSpafAnchors();