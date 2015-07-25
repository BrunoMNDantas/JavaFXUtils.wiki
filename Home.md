# JavaFXUtils

The aim of JavaFXUtils Repository, is to create a Framework with some utilities for [JavaFX](https://docs.oracle.com/javafx/2/overview/jfxpub-overview.htm) Framework, creating some small components to help developers building their own applications.

Feel free to contribute by creating new components, finding or solving bugs, documenting and <strong>sharing</strong> this Repository! :)

# Framework

A Component is a simple [Node](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/Node.html) object with some utilities mounted over it, for example:
Imagine that we want to trigger some code on double click of a [Button](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Button.html). 

With JavaFX you can do something like:

```java
     Button button = new Button();

     button.setOnMouseClicked((event)->{
          if(event.getClickCount() == 2)
               onDoubleClick();
     });
```

On JavaFXUtils there is DoubleClickComponent which deal with click count for you, so you can write the equivalent to the above code like:

```java
     Button button = new Button();

     new DoubleClickComponent(button, this::onDoubleClick).mount();
```

   


Here is a list of all Components existent : 
* [DoubleClickComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DoubleClickComponent)
* [DescribableComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DescribableComponent)
* [DraggableComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/DraggableComponent)
* [MultiOptionComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/MultiOptionComponent)
* [ConnectorComponent](https://github.com/BrunoMNDantas/JavaFXUtils/wiki/ConnectorComponent)
* Window
* ChangeButtonOnPass
* ChangeButtonOnPress
* ChangeMouseOnPass
* ChangeMouseOnPress
* MagnifyButton
* MagnifyImage


