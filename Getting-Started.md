# Getting Started

## Installation
To install this Framework in your .Net Core WPF project, please follow the steps provided [here](Install).

## Creating a View
Inside our project, we have our MainWindow. The goal of this tutorial is to write a small application that increases a counter when the user presses a button. To do that, let's first build our GUI:

First we add a bit of structure to our grid:
~~~xml
    <Grid.RowDefinitions>
        <RowDefinition Height="50*"/>
        <RowDefinition Height="250*"/>
    </Grid.RowDefinitions>
~~~

We are going to add a TextBlock in the first rowq and our button in the second. The grid should now look like the following:
~~~xml
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="50*"/>
            <RowDefinition Height="250*"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Row="0" HorizontalAlignment="Stretch" VerticalAlignment="Center" FontSize="35" TextAlignment="Center"/>

        <Button Grid.Row="1" HorizontalAlignment="Stretch" VerticalAlignment="Stretch" Content="Click Me!" FontSize="50" Height="auto" Width="auto"/>
    </Grid>
~~~

Notice how we didn't add any Text to the TextBlock or an Click-Eventhandler to our button? This is because the click-function as well as the text will not be stored in the Code-Behind but instead inside our _ViewModel_. To interface between the View and the ViewModel we need something called _Bindings_. Bindings can take many different forms, but in our case, these bindings look like this for the TextBlock:
~~~xml
Text="{Binding Path=CounterText}"
~~~
and like this
~~~xml
Command="{Binding Path=IncreaseCounterClicked}"
~~~
for the Button. In the case of the TextBlock, the Parser is going to look for a public string object wherever the Views *DataContext* is set. The button is going to try to call an ICommand called "IncreaseCounterClicked".

In order to set the DataContext we first need to create our ViewModel.

## Creating the ViewModel
The ViewModel is a standard class that inherits from EasyMVVM.ViewModelBase. I advise to always place these in a dedicated folder called "ViewModels" or your project is going to become a cluttered mess in a very short time.
Our ViewModel is going to be called MainWindowViewModel. Your project should now look approximately like this:

![Solution explorer](images/solution_explorer.png)

Inside our MainWindowViewModel class we first need to add the following using-directive:
~~~C#
using EasyMVVM;
~~~
and change our class to the following:
~~~C#
internal class MainWindowViewModel: ViewModelBase
~~~

## Setting the DataContext
Now that we have created the ViewModel we are able to set our DataContext. There are two possible ways to do this, both will be explained in the following paragraphs:

### Setting the DataContext in XAML
To set the DataContext in Xaml only tow simple changes are needed - you just need to add
~~~xml
xmlns:viewModels="clr-namespace:YOUR_PROJECT.ViewModels"
~~~
to your Window declaration and
~~~xml
<Window.DataContext>
    <viewModels:MainWindowViewModel/>
</Window.DataContext>
~~~
directly below. Your MainWindow should now look like this:
~~~xml
<Window x:Class="YOUR_PROJECT.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:YOUR_PROJECT"
        xmlns:viewModels="clr-namespace:YOUR_PROJECT.ViewModels"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
    <Window.DataContext>
        <viewModels:MainWindowViewModel/>
    </Window.DataContext>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="50*"/>
            <RowDefinition Height="250*"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Row="0" HorizontalAlignment="Stretch" VerticalAlignment="Center" FontSize="35" TextAlignment="Center" Text="{Binding Path=CounterText}"/>

        <Button Grid.Row="1" HorizontalAlignment="Stretch" VerticalAlignment="Stretch" Content="Click Me!" FontSize="50" Height="auto" Width="auto" Command="{Binding Path=IncreaseCounterClicked}"/>
    </Grid>
</Window>

~~~

### Setting the DataContext in CodeBehind
Open the CodeBehind file of your MainWindow and add the follorwing using-directive:
~~~C#
using YOUR_PROJECT.ViewModels;
~~~
Now you need to add the following object to your class:
~~~C#
MainWindowViewModel model;
~~~
Inside the constructor add the following lines of code:
~~~C#
model = new MainWindowViewModel();
this.DataContext = model;
~~~
Your DataContext should now be set correctly.

## Adding bindings to the ViewModel
Now that our DataContext is set we need to create a bindable property for our TextBlock and a callable ICommand for our Button.
The creation of our bindable string should look like the following:
~~~C#
        private string _counterText;

        public string CounterText { get { return _counterText; } set { SetProperty(ref _counterText, value); } }
~~~
The actual data is stored inside the private string. This string should *never* be modified in your code. *Always* modify the public CounterText string. If this string is updated, the new value is stored inside the private _counterText string and the PropertyChanged event is raised.

To add functionality to our button, we need to create an ICommand it can bind to. This is done like this:
~~~C#
public ICommand IncreaseCounterClicked;
~~~
If you haven't done so already, please add the necessary using-directive:
~~~C#
using System.Windows.Input;
~~~
For the moment, this command will do nothings. Let's change that by creating a private DelegateCommand like this:
~~~C#
private readonly DelegateCommand _increaseCounterClicked;
~~~
and changing our ICommand to the following to this:
~~~C#
public ICommand IncreaseCounterClicked => _increaseCounterClicked;
~~~

Now that this is done, we can create our method in which we want to handle the click-event. This should look something like this:
~~~C#
private async void IncreaseCounterClicked_Command(object sender)
{

}
~~~
You can, of course, remove the *async* modifier if you do not wish to use async/await in your code.

To finally get our method to be called we need to add the following inside the constructor:
~~~C#
public MainWindowViewModel()
{
    _increaseCounterClicked = new DelegateCommand(IncreaseCounterClicked_Command);
}
~~~

If we now set a breakpoint at the opening bracket of our method, we can observe it being called:
![Method call](images/debugger.png)

Neat, huh?

## Adding the functionality
Now, you shouldn't acutally do anything inside the ViewModel except calling Methods contained in the *model*. But wait - we dont' have a model! Let's quickly create one inside a folder called models:
![model](images/model.png)

If your project is big enough your model might be inside a spearated project - this is also exactly what makes MVVM such a great pattern - so that you can develop multiple different applications, (e.g. ANdroid, IOS, Windows) that all use the same model, saving a big amount of time!

Now we add the following code to our model:
~~~C#
private ulong _counterValue;

public async Task<ulong> IncreaseCounter()
{
    return _counterValue++;
}

public async Task ResetCounter()
{
    _counterValue = 0;
}
~~~

Now that we have created our model, we cann integrate this into our ViewModel by adding the following using-directive:
~~~C#
using YOUR_PROJECT.Models;
~~~
Now we change/add the following:
~~~C#
private CounterModel counterModel = new CounterModel();

private async void IncreaseCounterClicked_Command(object sender)
{
    ulong curr = await counterModel.IncreaseCounter();
    CounterText = $"Current Value: {curr}";
}
~~~

If you execute this and click the button, the counter should count up!

If you want to read mor about the MVVM-Pattern, I can recommend the following article: [MVVM](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/enterprise-application-patterns/mvvm)