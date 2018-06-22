This page describes the major problems that will be faced while implementing the prototype.

- **WCF + Unity** It is necessary to expose an HTTP endpoint to access the renderer layer and send events there. In order to do so the most immediate solution is to be able to expose a web service endpoint when running the renderer.
    - [How to communicate with a Unity application via WCF?](https://stackoverflow.com/questions/50995438/how-to-communicate-with-a-unity-application-via-wcf)
- **Shaping components** We need to render representations of class instances and other visuals. We need to understand what kind of visualization is the best in terms of balancing the following criteria:
    - Simplicity of implementation.
    - Graphic appealing.
    - Future extensibility.
- **Camera handling and user interaction** As the livecode is displayed, we need to find the cheapest and well effective way to show the representations on screen by answering these questions:
    - What ambient do we use? Background? Black?
    - Do we have a fixed camera zooming out as more components are added and the graphics grow?
    - Should we allow mouse interaction?
- **Virtual reality?** Do we want to start from the beginning supporting hololens? If so, we have another challenge regarding Unity + Hololens.