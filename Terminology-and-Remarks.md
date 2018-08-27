Chaining library allows you to create a workflow with a state machine in a functional programming style.
# Basics
**Chain**<br>
A `Chain` is a group of methods (scripts) that return a method (script) as the next in chain.<br>
There are two types of `Chain`,
- `Chain` - A regular and most simple chain.
- `InputChain` - A chain that can accept optional input via pulse.

The most basic example of 3 stages chain:<br>
``` C#
var chain = Chain.Build(
    c => { //first method and stage
        return _ => { //second method and stage
            return c.Complete(); //third method returned.
        };
    });
```
<br>**E**<br>
Is the most basic delegate definition for a method/script used in a `Chain`.
``` C#
public delegate E E(Chain c);
```
<br>**Script**<br>
Is a method of delegate `E` that can be used in a `Chain`.

<br>**In Script Method**<br>
Are methods inside the Chain class that are meant to be used inside a script and affect the state machine in a way.
e.g.<br>
`c.Fail()`, `c.Complete()`, `c.Backwards()`, `c.Restart()`, `c.Continue()`, `c.NameScript()`

<br>**Callstack**<br>
A `Chain` has an internal callstack made of scripts that the user can use in various ways like:
* Using `Chain.Backwards(int n)` to go walk upwards in the callstack to the n times for example:
``` C#
var chain = Chain.Build(c => { 
    //c.StackSize == 1
    //script 1
    int i = 1;
    if (i == 2)
        return c.Complete();
    return _c => { 
        //c.StackSize == 2
        //script 2
        i++;
        return c.Backwards(1); // goes back to script 1.
    };
});
```

<br>**Named Script**<br>
<br>**Stage**<br>
<br>**Pulse**<br>
A method in Chain (`Chain.Pulse()`) that executes the current script.<br>
* Any exception thrown during Pulsing will be thrown without handling, state will change to `ChainState.Faulty` and `Completed `and `Failed `will stay false.
* If the chain is Completed, calling Pulse will do nothing.
``` C#
    var chain = Chain.Build(c => {
        return _c => {
            return c.Complete();
        };
    });
    chain.Pulse();
    chain.Pulse();
    chain.Completed.Should().BeTrue();
```


# Advanced Features
<br>**Script Naming**<br>
* It is possible to continue into a script instantly without waiting for an other pulse.
chain.Pulse(); 
chain.Pulse();
chain.Completed.Should().BeTrue();

<br>**Initialization Script**<br>
* It is possible to continue into a script instantly without waiting for an other pulse.
chain.Pulse(); 
chain.Pulse();
chain.Completed.Should().BeTrue();