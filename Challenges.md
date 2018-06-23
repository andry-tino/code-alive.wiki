This page describes the major problems that will be faced while implementing the prototype. Each challenge is represented by a root level bullet point, proposed solutions are represented by further nested bullets.

- **WCF + Unity** It is necessary to expose an HTTP endpoint to access the renderer layer and send events there. In order to do so the most immediate solution is to be able to expose a web service endpoint when running the renderer.
    - [How to communicate with a Unity application via WCF?](https://stackoverflow.com/questions/50995438/how-to-communicate-with-a-unity-application-via-wcf)
- **Shaping components** We need to render representations of class instances and other visuals. We need to understand what kind of visualization is the best in terms of balancing the following criteria:
    - Simplicity of implementation.
    - Graphic appealing.
    - Future extensibility.
- **Synchronization** We have two domains: the program running and a scene being rendered. The scene should reflect at any time the current state of the program. However a program can run tremendously fast and the 3D representation is meant for humans to grasp the interactions in the program. Therefore the program run must be slowed down so that the scene is updated at a speed which is manageable by the human eye.
    - Every call to the rendering API should pause the target source for an amount of time that keeps track of the API call returning back. For the sake of simplicity, the API should be made synchronous, this would guarantee that it returns only when the renderer has successfully processed the required rendering. Also, an extra margin (`Thread.Sleep`) is advised.
- **Camera handling and user interaction** As the livecode is displayed, we need to find the cheapest and well effective way to show the representations on screen by answering these questions:
    - What ambient do we use? Background? Black?
    - Do we have a fixed camera zooming out as more components are added and the graphics grow?
    - Should we allow mouse interaction?
- **Virtual reality?** Do we want to start from the beginning supporting hololens? If so, we have another challenge regarding Unity + Hololens.