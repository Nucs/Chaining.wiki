* **Chain**<br>
A `Chain` is a group of methods that return a method as next in the chain.<br>
There are two types of `Chain`,
    - `Chain` - A regular and most simple chain.
    - `InputChain` - A chain that can accept optional input via pulse.
* **E**<br>
Is the most basic delegate type for a method for `Chain`
``` C#
    public delegate E E(Chain c);
```
* **Script**<br>
Is a method of delegate type `E` that can be inserted into a `Chain`
* **Callstack**<br>
* **Stage**<br>

* **Pulse**<br>
A function (`Chain.Pulse()`) that executes the script.<br>
    - Any exception thrown during Pulsing will be thrown without handling, state will change to `ChainState.Faulty` and `Completed `and `Failed `will stay false.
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
* 