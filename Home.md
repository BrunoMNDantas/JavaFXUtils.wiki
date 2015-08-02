# JavaFXUtils

The aim of JavaFXUtils Repository, is to create a Framework with some utilities for [JavaFX](https://docs.oracle.com/javafx/2/overview/jfxpub-overview.htm) Framework, creating some small components to help developers building their own applications.

Feel free to contribute by creating new components, finding or solving bugs, documenting and <strong>sharing</strong> this Repository! :)

# Framework

Component is a class that implements [IComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/IComponent) which mounts some utilities on [Node](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/Node.html) object, for example:
Imagine that we want to trigger some code on double click of a [Button](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Button.html). 

With [JavaFX](https://docs.oracle.com/javafx/2/overview/jfxpub-overview.htm) you can do something like:

```java
     Button button = new Button();

     button.setOnMouseClicked((event)->{
          if(event.getClickCount() == 2)
               this.onDoubleClick();
     });
```

On JavaFXUtils there is [DoubleClickable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DoubleClickable) which deal with click count for you, so you can write the equivalent to the above code like:

```java
     Button button = new Button();

     new DoubleClickable<>(button, this::onDoubleClick).mount();
```

   


All components existent: 

|  Component  |  Src  |  DemoSrc  |  DemoDownload  |
| ---------------------------- |:-------:| --------:| --------:|
| [Animation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Animation)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/Animation.java)| - | - |
| [ButtonMagnifier](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ButtonMagnifier)             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/magnifier/ButtonMagnifier.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ButtonMagnifier/project/src)| [demoDownload](http://www.mediafire.com/download/6afgiqbqo71mvt5/Demo.jar)|
| [ChangeButtonOnPass](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeButtonOnPass)       | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/changeComponent/ChangeButtonOnPass.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ChangeButtonOnPass/project/src)| [demoDownload](http://www.mediafire.com/download/odyej957n70a0j1/Demo.jar)|
| [ChangeButtonOnPress](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeButtonOnPress)     | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/changeComponent/ChangeButtonOnPress.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ChangeButtonOnPress/project/src)| [demoDownload](http://www.mediafire.com/download/p5yol5f50a7q7mw/Demo.jar)|
| [ChangeMouseOnPass](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeMouseOnPass)         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/changeMouse/ChangeMouseOnPass.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ChangeMouseOnPass/project/src)| [demoDownload](http://www.mediafire.com/download/ywp22yi9qkqxbs6/Demo.jar)|
| [ChangeMouseOnPress](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeMouseOnPress)       | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/changeMouse/ChangeMouseOnPress.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ChangeMouseOnPress/project/src)| [demoDownload](http://www.mediafire.com/download/7z4ne7clwdskaws/Demo.jar)|
| [DoubleClickable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DoubleClickable)             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/DoubleClickable.java)|[demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/DoubleClickable/project/src)| [demoDownload](http://www.mediafire.com/download/i5cabz60ae8d86a/Demo.jar)|
| [FXMLFile](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/FXMLFile)                           | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/FXMLFile.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/FXMLFile/project/src) | [demoDownload](http://www.mediafire.com/download/abozd2mtb9mp99y/Demo.jar) |
| [ImageMagnifier](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ImageMagnifier)               | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/magnifier/ImageMagnifier.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ImageMagnifier/project/src) | [demoDownload](http://www.mediafire.com/download/4ap6sy1w2j9uwkp/Demo.jar) |
| [Movable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Movable)                             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/Movable.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/Movable/project/src) | [demoDownload](http://www.mediafire.com/download/bcpg9c8u38nh98h/Demo.jar) |
| [MultiOption](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/MultiOption)                     | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/multiOption/MultiOption.java)|[demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/MultiOption/project/src) | [demoDownload](http://www.mediafire.com/download/fel1d4vx4a2pzku/Demo.jar) |
| [PassAnimation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/PassAnimation)                 | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/PassAnimation.java)| - | - |
| [PressAnimation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/PressAnimation)               | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/PressAnimation.java)| -| - |
| [PressAndPassAnimation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/PressAndPassAnimation) | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/animation/PressAndPassAnimation.java)| - | - |
| [Tip](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Tip)                                     | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/Tip.java) |[demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/Tip/project/src) | [demoDownload](http://www.mediafire.com/download/s8z36fbi94t6b5p/Demo.jar) |
| [Window](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Window)                               | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/Window.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/Window/project/src) | [demoDownload](http://www.mediafire.com/download/m66fv8ywwdjmdbq/Demo.jar) |


It is usual to mount different components over the same node for example
*     Mount tooltip
*     Mount magnifier
*     Mount double click

which will result in code like:

```java
     Button button;
          
     new ButtonMagnifier<>(button).mount();
     new Tip<>(button, "Button with Tip").mount();
     new DoubleClickable<>(button, this::OnDoubleClick).mount();
```

To avoid pass always the same node and invoke mount for all components there is [ComponentMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ComponentMounter) and some extensions (which can be seen on table bellow) like [ButtonMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ButtonMounter). This components permit to chain various components and mount them over the same node. This classes permits to write the equivalent to the above code like:

```java
     Button button;
          
     new  ButtonMounter<>(button)
          .buttonMagnifier()
          .tip("Button with Tip")
          .doubleClickable(this::onDoubleClick)
          .mount();
```

All mounter components existent: 

|  Component  |  Src  |  DemoSrc  |  DemoDownload  |
| ---------------------------- |:-------:| --------:| --------:|
| [ButtonMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ButtonMounter)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/mounter/ButtonMounter.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ButtonMounter/project/src) | [demoDownload](http://www.mediafire.com/download/p421owsjdhwn21f/Demo.jar) |
| [ComponentMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ComponentMounter)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/mounter/ComponentMounter.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ComponentMounter/project/src) | [demoDownload](http://www.mediafire.com/download/5e996i0p4522yob/Demo.jar) |
| [ControlMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ControlMounter)             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/mounter/ControlMounter.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ControlMounter/project/src) | [demoDownload](http://www.mediafire.com/download/1rqqa26824du3et/Demo.jar) |
| [ImagetMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ImageMounter)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/framework/src/components/mounter/ImageMounter.java)| [demoSrc](https://github.com/BrunoMNDantas/JavaFXUtils/tree/master/demos/ImageMounter/project/src) | [demoDownload](http://www.mediafire.com/download/oc65gjt4vd4jt3l/Demo.jar) |