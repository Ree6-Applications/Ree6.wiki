# Welcome to the AddonSystem Page of the Wiki. 

Before you start Developing a Addon you need to add the Ree6 JAR as a Library!
After you added the Ree6 JAR as a Library you can start creating the Main class and implement the AddonInterface class!

In this Example we call the Main Class AddonMain:
`public class AddonMain implements AddonInterface`

After implementing the AddonInterface you should start creating the onEnable and onDisable Methods

    @Override
    public void onEnable() {
        System.out.println("Start!");
    }

    @Override
    public void onDisable() {
        System.out.println("Goodybye!");
    }

## OUTDATED (since 1.7.0)

To simpley add Commands you can create a new Class which extends Command(de.presti.ree6.commands.Command)
We testing purpose we are going to create a class called TestCommand(how original)
After extending the Command class we create a Contructor:

`public TestCommand() {
        super("test", "This is a TestCommand", Category.HIDDEN);
    }`

First of all we give the Command a Name in this case "test" then we give it a Description("This is a TestCommand") after we did both we add it to a Category!
After we created the Command and go back to the Main class and add to the onEnable Method
`Main.cm.addCommand(new TestCommand());`
It should look like this

    @Override
    public void onEnable() {
        System.out.println("Start!");
        Main.cm.addCommand(new TestCommand());
    }

Now we add something to the onDisable Method

    @Override
    public void onDisable() {
        System.out.println("Goodybye!");
        Main.cm.removeCommand(new TestCommand());
    }

Great!
We finished with the big Part! Now we are going to create a file called "addon.yml".
First we have to define the Name of the Addon we call it "Test" so we simply add `name: Test`.
After adding the Name we need to add the Author in this case its me so i add `author: Presti`
Now we define the addon version and the used Ree6 version just like this `version: 1.0` and `ree6-version: 1.3.8`
We are almost at the end! Now we add the Path to the main class in my case `de.presti.tutorial.main.AddonMain`

It should look like this:

```
name: Test
author: Presti
ree6-version: 1.3.8
version: 1.0
main: de.presti.tutorial.main.AddonMain
```

Now you just put the jar into the addon Folder of the Ree6 Directory!
And have fun!