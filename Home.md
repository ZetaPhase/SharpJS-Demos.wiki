Welcome to the SharpJS-Demos wiki!

For starters, you first need to download and set up the SharpJS framework, made by my great friend [0xFireball](https://github.com/0xFireball) from [ExaPhaser Industries](https://github.com/exaphaser) over at the **[official website](https://exaphaser.github.io/SharpJS)**.

Head over to your IDE to start making your very own web application while coding in C#. Make a new project using Exaphaser.Webforms. Once you've done that make sure that SharpJS is included in your Nuget packages.

## 1: Labels

To make your own label, you first want to initialize it outside your `MainForm()`.
You can do this by adding the following line of code:   

```c#
private TextBox label1;
```   

Here I have just created a private label called "label1".  

Now, we can define the label inside our `MainForm()` like this:  

```c#
label1 = new TextBox
{
   Text = "This is a wonderful label.",
}
```  
Notice the comma after the text attribute of the label. Because we are using a collective format style of c#, we use commas instead of semicolons.


