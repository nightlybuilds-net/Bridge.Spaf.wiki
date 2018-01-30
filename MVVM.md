You can see this [video](https://youtu.be/RtlkrF2qTn8 on how setup a viewmodels.
SPAF use [Knockooutjs](http://www.knockoutjs.com) as MVVM library.

EXAMPLE:
in you view you can use Knockout notations:
```
<p data-bind="text: Example"></p>
<button data-bind="click: TestClick">Test Button</button>
```

ViewModel:
Example property is defined as KnockoutObservable and is double-way binded to your view.
```
class SecondViewModel : LoadableViewModel
    {
        protected override string ElementId() => SpafApp.SecondId;

        public KnockoutObservable<string> Example { get; set; }

        public SecondViewModel()
        {
            this.Example = ko.observable.Self<string>();
        }
        
        public void TestClick()
        {
        	// called when button is clicked
        }


        public override void OnLoad(Dictionary<string, object> parameters)
        {
            base.OnLoad(parameters);
            var example = parameters.GetParameter<string>("example");
            this.Example.Self($"Hello {example}");
        }

        
    }
```

See demo app for deeper usage and list management.
