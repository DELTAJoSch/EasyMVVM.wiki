# DelegateCommand
A DelegatCommand is a class that implementes the ICommand interface. Use this to connect functions to commands using easy syntax.

## How to use
If you have a button or another control element that connects to an ICommand called *SuperCoolCommand*, you should first create an ICommand like this:
~~~C#
public ICommand SuperCoolCommand;
~~~
Afterwards, create a method in which you want to handle the click and a readonly DelegateCommand instance:
~~~C#
private readonly DelegateCommand _superCoolCommand;

private async void SuperCoolCommand_Clicked(object sender)
{
    // Your code here...
}
~~~

Now you need to connect all of these together as follows:
~~~C#
public ViewModelClass()
{
    _superCoolCommand = new DelegateCommand(SuperCoolCommand_Clicked);
}

public ICommand SuperCoolCommand => _superCoolCommand;
~~~

This should now call the *SuperCoolCommand_Clicked*-Method when the command is issued.