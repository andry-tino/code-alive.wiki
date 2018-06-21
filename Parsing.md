This page details the characteristics of the lowest layer of the stack: parsing the target source code.

**Note on naming:** The program we want to inspect (whose execution we want to visualize) will be called: _target program_. We will also use the term _target code_ or _target source_ to refer to the target program;s source code.

## Parsing
The parsing is necessary in order to _instrument_ the target code. What do we mean by that? The idea is to augment the source code with calls to the _CodeAlive Rendering API_ which would be responsible for sending event messages to the Renderer process which would then process them for visualization. Consider this very basic example:

```c#
class C2 {
    public int Method1(string p1) {
        // ...
    }
}

class C1 {
    private C2 c2; // Initialized at construction time (not shown here)

    public void Method1() {
        this.c2.Method1("Hello world!");
    }
}
```