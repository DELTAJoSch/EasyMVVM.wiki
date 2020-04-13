# ViewModelBase
ViewModelBase is the standard ViewModel base-class in this framework.

## How to use
Create a class inside a folder called "ViewModels" and let it inherit from ViewModelBase. This class can now be set as a DataContext in XAML or, alternatively, in the CodeBehind. To see how to do this, please follow [this link](Getting-Started#setting-the-datacontext) to our [Getting-Started](Getting-Started#Getting-Started) tutorial.

## Bindable properties
Bindable properties should consist of two parts:
- a private instance in which the value is actually stored
- a public version with specific getters and setters

An example for a string:
~~~C#
private string _superCoolExampleString;

public SuperCoolExampleString { get { return _superCoolExampleString; } set { SetProperty(ref _superCoolExampleString, value); } }
~~~
SetProperty sets value of the private "container" object to the new value and raises the PropertyChangeEvent automatically.

## Commands
Commands are implemented using the pattern described [here](DelegateCommand).