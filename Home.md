# JavaFXUtils

The aim of JavaFXUtils Repository, is to create a Framework with some utilities for [JavaFX](https://docs.oracle.com/javafx/2/overview/jfxpub-overview.htm) Framework, creating some small components to help developers building their own applications.

Feel free to contribute by creating new components, finding or solving bugs, documenting and <strong>sharing</strong> this Repository! :)

# Framework

A component is class that implements [IComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/IComponent) which mounts some utilities on [Node](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/Node.html) object, for example:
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

     new DoubleClickable(button, this::onDoubleClick).mount();
```

   


All Components existent : 

| Component                    |   src   |   demo   |
| ---------------------------- |:-------:| --------:|
| [DoubleClickable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DoubleClickable)|   src   |   demo   |
| [Tip](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Tip)|   src   |   demo   |
| Component                    |   src   |   demo   |
| Component                    |   src   |   demo   |
| Component                    |   src   |   demo   |
| Component                    |   src   |   demo   |
| Component                    |   src   |   demo   |


* [Draggable](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Draggable)
  * src
  * demo
* [MultiOption](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/MultiOption)
  * src
  * demo
* [Connector](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Connector)
  * src
  * demo
* [Window](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/Window)
  * src
  * demo
* [ChangeButtonOnPass](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeButtonOnPass)
  * src
  * demo
* [ChangeButtonOnPress](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeButtonOnPress)
  * src
  * demo
* [ChangeMouseOnPass](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeMouseOnPass)
  * src
  * demo
* [ChangeMouseOnPress](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ChangeMouseOnPress)
  * src
  * demo
* [ButtonMagnifier](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ButtonMagnifier)
  * src
  * demo
* [ImageMagnifier](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ImageMagnifier)
  * src
  * demo