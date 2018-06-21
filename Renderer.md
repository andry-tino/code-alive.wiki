This page provides more details about the rendering layer.

## Visualizing the coderun
The main purpose of the renderer is to draw a 3D representation of the runtime of the target program. Since we are considering OOP languages, we have a picture made of classes and instances of them (we actually care about the latter). The idea is to come up with a visualizing strategy/pattern which allows us to see the components of our code as they interact with each other.

## Rendering concepts
To get to a successful rendering strategy, we need to introduce a set of _shapes_ and a correspondence between each of them and the programming constructs of our program we want to display. What we want to see in the end is the following:

> Cells interacting together by creating/deleting other cells and exchanging signals together.

We identify these shapes:

-  **Cells:** They map the components the target program is made of.
- **Interactions:** Whenever two components of the target program interact together, cells will display a bridge between them functioning as a channel to exchange signals.
- **Signals:** Pieces of exchanged data.

The correspondence could be:

| Shape         | Programming construct | Description  |
|:-------------:|:---------------------:| ------------:|
| Cell          | Object (instance)     | Every instance of an object is represented by a cell |
| Interaction   | Member call           | Calling a method is like establishing a communication channel |
| Signal        | Argument              | Arguments can be seen as the data exchanged between cells |

This is a basic proposal.