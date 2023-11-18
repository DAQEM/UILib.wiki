# Creating a Screen
Creating a screen using UI Lib is very simple. All you have to do is create a class and make it extend the [AbstractScreen][AbstractScreen] class.

```java
import com.daqem.uilib.client.gui.AbstractScreen;

public class MyScreen extends AbstractScreen {}
```

Then you can implement the required methods and the constructor.

```java
import com.daqem.uilib.client.gui.AbstractScreen;
import net.minecraft.client.gui.GuiGraphics;
import net.minecraft.network.chat.Component;

public class MyScreen extends AbstractScreen {

    protected MyScreen(Component title) {
        super(title);
    }

    @Override
    public void startScreen() {}

    @Override
    public void onTickScreen(GuiGraphics guiGraphics, int mouseX, int mouseY, float delta) {}
}
```

Lastly, you will have to edit the constructor so you don't need to pass in a title and make it public.

```java
public MyScreen() {
    super(Component.translatable("your.translation.key"));
}
```

[AbstractScreen]: https://github.com/DAQEM/UILib/blob/1.20.1/common/src/main/java/com/daqem/uilib/client/gui/AbstractScreen.java