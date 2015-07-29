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
| [Animation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Animation)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/Animation.java)| DemoSrc | DemoDownload |
| [ButtonMagnifier](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ButtonMagnifier)             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/magnifier/ButtonMagnifier.java)| DemoSrc | DemoDownload |
| [ChangeButtonOnPass](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeButtonOnPass)       | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/changeComponent/ChangeButtonOnPass.java)| DemoSrc | DemoDownload |
| [ChangeButtonOnPress](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeButtonOnPress)     | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/changeComponent/ChangeButtonOnPress.java)| DemoSrc | DemoDownload |
| [ChangeMouseOnPass](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeMouseOnPass)         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/changeMouse/ChangeMouseOnPass.java)| DemoSrc | DemoDownload |
| [ChangeMouseOnPress](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeMouseOnPress)       | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/changeMouse/ChangeMouseOnPress.java)| DemoSrc | DemoDownload |
| [DoubleClickable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DoubleClickable)             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/DoubleClickable.java)| demo Src | demo Download |
| [FXMLFile](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/FXMLFile)                           | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/FXMLFile.java)| DemoSrc | DemoDownload |
| [ImageMagnifier](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ImageMagnifier)               | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/magnifier/ImageMagnifier.java)| DemoSrc | DemoDownload |
| [Movable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Movable)                             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/Movable.java)| DemoSrc | DemoDownload |
| [MultiOption](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/MultiOption)                     | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/multiOption/MultiOption.java)| demo Src | demo Download |
| [PassAnimation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/PassAnimation)                 | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/PassAnimation.java)| DemoSrc | DemoDownload |
| [PressAnimation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/PressAnimation)               | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/PressAnimation.java)| DemoSrc | DemoDownload |
| [PressAndPassAnimation](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/PressAndPassAnimation) | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/animation/PressAndPassAnimation.java)| demo Src | demo Download |
| [Tip](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Tip)                                     | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/Tip.java) | demo Src | demo Download |
| [Window](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Window)                               | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/Window.java)| DemoSrc | DemoDownload |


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

|   Component   |   src   |   demo   |
| ---------------------------- |:-------:| --------:|
| [ButtonMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ButtonMounter)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/mounter/ButtonMounter.java)| demo Src | demo Download |
| [ComponentMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ComponentMounter)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/mounter/ComponentMounter.java)| demo Src | demo Download |
| [ControlMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ControlMounter)             | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/mounter/ControlMounter.java)| demo Src | demo Download |
| [ImagetMounter](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ImageMounter)                         | [src](https://github.com/BrunoMNDantas/JavaFXUtils/blob/master/Framework/src/components/mounter/ImageMounter.java)| demo Src | demo Download |