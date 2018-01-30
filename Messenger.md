Spaf is able to manage various messaging queues in order to ensure classes communication (typically between ViewModels). This is possible thanks to the Publisher-Subscriber architecture.
You can send a message to a Receiver calling the Send() method, passing informations like Sender, message and arguments (with can contain data to share).
```
using Bridge.Messenger;
namespace FrontendBridge
{
	[Reflectable]	
	public class MyViewModel : ViewModelBase
	{
    	private string myId = "myId";
		private Button myButton = JQuery.Select($"#{_myId}")
		
        myButton.Click() += (sender, e)
        {
        	Messenger.Send<MyViweModel, bool>(this, "message", true);
        };
        
    }
}

```

Classes that want to receive messages can subscribe to the type of Sender and to the a specific message calling the Subscribe() method, in order to retrieve data from Sender.

```
using Bridge.Messenger;
namespace FrontendBridge
{
	public class MyViewModel2 : LoadableViewModel
	{
    	private bool data;
        
    	public MyViewModel2()
        {
        	Messenger.Subscribe<MyViewModel, bool>(this, "message", (vm, data) =>
            {
            	this.data = bool;	
            });
        }
        
    }
}
```
Eventually classes can Unsubscribe from messaging queues calling the Unsibscribe() method.

```
using Bridge.Messenger;
namespace FrontendBridge
{
	public class MyViewModel2 : LoadableViewModel
	{
    	private bool data;
        
    	public MyViewModel2()
        {
        	Messenger.Subscribe<MyViewModel, bool>(this, "message", (vm, data) =>
            {
            	this.data = bool;	
            });
        }
        
        public Dispose()
        {
        	Messanger.Unsubscribe("message", typeof(MyViewModel), typeof(bool), this);
        }
    }
}
```