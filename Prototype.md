This page provides details about the implementation guidelines for the hackathon about the first prototype.

## Single case oriented development
In order to meet the bar of the hackathon, the idea is to develop a prototype which is able to handle the representation of one precise source code. The choice of the target source on which the prototype will basically be tailored should be made according to the following criteria:

1. Low level of complexity. The code should have simple interactions and we will render basic elements.
2. Limited amount of components. It means a finite and small set of components (instances) in the program.
3. Basic syntax constructs in order to guarantee higher level of simplicity in both rendering and parsing.

## Target source
A source code meeting the fore-mentioned criteria might be the following:

```c#
public class Program {
    public static void Main() {
        // Todo
    }
}

public class Person {
    private string name;
    private string surname;
    private Instrument instrument;

    public Person() {
    }

    public string Name {
        get { return this.name; }
        set { this.name = value; }
    }

    public string Surname {
        get { return this.surname; }
        set { this.surname = value; }
    }

    public Instrument Instrument {
        get { return this.instrument; }
        set { this.instrument = value; }
    }

    public void Play() {
        if (this.instrument != null) {
            this.instrument.Play();
        }
    }
}

public class Instrument {
    private string name;

    public Instrument() {
    }

    public string Name {
        get { return this.name; }
        set { this.name = value; }
    }

    public string Play() {
        return "Ding Ding Dong";
    }
}
```

This is still a proposal.