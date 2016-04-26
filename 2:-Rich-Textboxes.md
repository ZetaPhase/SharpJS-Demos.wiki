## 2: Rich Textbox

A Rich textbox allows us to have a larger writing space with many more columns and rows. We first must initialize our rich textbox outside our `MainForm()`.  

```c#
private TextArea richTextBox1;
```  

We have create our new richTextBox called "richTextBox1".  
Now that we have declared our richTextBox, lets define it in our `MainForm()` like this:  

```c#
richTextBox1 = new TextArea
{
Text = "This is a wonderful rich textbox.",
}
```  

Once we have defined it, we must now place it on our webpage by using our layout:  

```c#
Controls = new Layout()
{
richTextBox1,
}
```