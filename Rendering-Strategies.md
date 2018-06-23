This page lists proposals for rendering shapes.

## Classes instances (cells)
Class instances are an important shape that will be very prominent in the visualization because they represent the components our code is made of. _Cells_ are the shape associated to them. How do we render cells?

### Requirements
The final rendering should at least keep into account the following conditions:

- Instances of different classes should look different.
- Different instances of the same class should look _similar_. The definition of similar is to be further worked on.

A possible representation meeting the requirements can be:

> For the sake of simplicity, cells can be rendered as polyhedra. The number of vertices is determined by the number of fields the class has. If the class has a number of fields lower than 3, then a sphere is used.