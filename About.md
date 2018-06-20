Project _code-alive_ is a part of Microsoft Hackathon 2018.

## Objective
Building a minimal working prototype of an application able to provide a new visualization paradigm of the execution of a program. The idea is to generate a 3D rendering which reflects the current state of a program, as it runs. The visualization should take inspiration to biology and reference concepts live cells and molecular interaction when displaying different parts of an application at runtime.

**Note on timing** The visualization is not intended to provide a static description. For that we already have [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language) and other representations. The aim is to visualize the state of a program at runtime. So we do not see classes but instances, we do not see abstract representations but concrete realizations.

**Note on languages** We want to describe programs written using [OOP](https://en.wikipedia.org/wiki/Object-oriented_programming) languages.

## Why
The reason is not yet 100% clear. The real point here is to push the boundaries of the current state of technology and provide a different, alternative way of representing code as it runs. The big picture is not totally defined, so the main reason is to investigate new visual paradigms for the sake of knowledge. That being said, a few important achievements have been identified:

- Visualizing code as it runs in a way different from what programmers are used to. No more linear representation via debuggers, line tools, logging etc. We want to remove text and see code in a different way.
- The new visualization should be in 3D in order to enable future immersive scenarios like virtual reality and HoloLens. This can potentially generate value in different forms.

## How
A few things:

- Objects as cells. The new visualization paradigm should visualize class instances as cells interacting together.
- Connections between cells should represent data exchanged between classes: properties, value assignments, events, etc.
