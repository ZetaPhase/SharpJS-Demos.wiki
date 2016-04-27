Delegate Commands are used as event handlers typically for buttons. They are triggered by events such as a click of a button. This tutorial will integrate what you have learned in the previous tutorials. If you have not already done so, I recommend you read the previous tutorials.

Therefore in order to show Delegate Command's usage, we first need to create an element on the webpage. Like before lets initialize our elements. 

```c#
private Button AlertButton;
private Button EditText;
private TextArea EditArea;
```  

Here we have made two buttons. One for the purpose of throwing an alert, and the other for the purpose of changing the text of the Rich TextBox "EditArea." After we have initialized our elements, lets define them in our `MainForm()`:  

```c#
AlertButton = new Button
{
Text = "Alert",
FontStyle = new FontStyle()
{
FontSize = 12,
},
Command = new DelegateCommand(()=>JSLibrary.Alert("Alert! Alert!")),
};
EditText = new Button
{
Text = "Edit the Text!",
FontStyle = new FontStyle()
{
FontSize = 12,
},
Command = new DelegateCommand(()=>OnEditText())
};
EditArea = new TextArea
{
Text="",
};
```  

We have now defined our two buttons and our rich text box. One button is going to throw an alert when we click it. The second button is going to change the text of our rich text box. Notice the line `Command = new DelegateCommand(()=>OnEditText())`. What this line of text says is that once this button is clicked, run the OnEditText() method (that we will define soon).  

Now that we have define all our elements, lets lay them out on the webpage:  

```c#
Controls = new Layout()
{
EditArea,
AlertButton,
EditText,
}
```  

Remember, SharpJS will intelligently layout the controls for us so don't worry. 👍   

Next we have to define our `OnEditText()` method. Once we click our EditText button this method will run. We define this outside, below our `MainForm()`:  

```c#
private void OnEditText()
{
EditArea.Text = "This text has been changed by the EditText Button."
}
```  

Now we have defined our event handler. We are done. Once you click the EditText Button, the text of the Rich text box will now say `This text has been changed by the EditText Button.`.YAY!! :)