On SharpJS, button is a block of text that users can click or put other events to trigger the webpage to do something else. For example, I can have buttons send alerts, upload and download files, or even change the text of other existing elements.  

We must first initialize the button outside our `MainForm()`.

```c#
private Button button1;
```  

We have now declared our new button called "button1".
Now that we have declared the button, lets define it in our `MainForm()` like this:  


```c#
button1 = new Button
{
Text = "Alert Button",
Command = new DelegateCommnd(()=>JSLibrary.Alert("You have clicked the alert button.")),
}
```   

We have now defined our new button. The text displayed on the button in the webpage is "Alert Button". The Delegate Command may seem intimidating at first (will be explained in the next tutorial), however, what this line of code basically does is, it tells javascript to throw an alert once this button has been clicked. DelegateCommands can do many things as an event handler and will be further explained in the future.

Let us now place our newly defined button on the actual layout:

```c#
Controls = new Layout()
{
button1,
}
```