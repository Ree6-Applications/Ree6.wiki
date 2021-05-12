# Welcome to the AddonSystem Page of the Wiki. 

Before you start Developing a Addon you need to add the Ree6 JAR as a Library!
After you added the Ree6 JAR as a Library you can start creating the Main class and implement the AddonInterface class!

In this Example we call the Main Class AddonMain:
`
public class AddonMain implements AddonInterface {

    @Override
    public void onEnable() {
        System.out.println("Hentais!");
    }

    @Override
    public void onDisable() {
        System.out.println("Hentais 2!");
    }
}
`
