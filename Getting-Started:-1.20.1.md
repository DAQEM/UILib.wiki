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

# Adding a background

Adding a background to your screen is also very simple. All you have to do it set the background you want using:
```java
@Override
public void startScreen() {
    setBackground(Backgrounds.getDefaultBackground(width, height));
}
```

The Backgrounds class offers a few [Backgrounds][Backgrounds] you can choose from:

- [getDefaultBackground((int width, int height))][getDefaultBackground]: The default transparant black background.
- [getDirtBackground(int width, int height)][getDirtBackground]: The default dirt background.

# Pause Screen

To make your screen pauze the game on single player, use:
```java
@Override
public void startScreen() {
    setPauseScreen(true);
}
```

[AbstractScreen]: https://github.com/DAQEM/UILib/blob/1.20.1/common/src/main/java/com/daqem/uilib/client/gui/AbstractScreen.java
[Backgrounds]: https://github.com/DAQEM/UILib/blob/1.20.1/common/src/main/java/com/daqem/uilib/client/gui/background/Backgrounds.java
[getDefaultBackground]: https://github.com/DAQEM/UILib/blob/1.20.1/common/src/main/java/com/daqem/uilib/client/gui/background/Backgrounds.java#L10
[getDirtBackground]: https://github.com/DAQEM/UILib/blob/1.20.1/common/src/main/java/com/daqem/uilib/client/gui/background/Backgrounds.java#L14