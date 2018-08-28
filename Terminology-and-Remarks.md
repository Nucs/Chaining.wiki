# What is a Chaining library?
Chaining library allows you to create a workflow with a state machine in a functional programming style.<br>
We encourage you to go through the terminology as it contains an code example along each term.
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
            return c.Complete(); //third method returning an in-script-method.
        };
    });
```
<br>**E**<br>
Is the most basic delegate definition for a method/script used in a `Chain`.<br>
An `E` is returning the next script to be set for execution.<br>
If `Chain.Empty` or `null `are returned then the current script will be set to be re-executed on the next pulse.
``` C#
public delegate E E(Chain c);
```
<br>**Script**<br>
Is a method of delegate `E` that can be used in a `Chain`.

<br>**Stage**<br>
A stage is similar to a [Callstack Frame](https://en.wikipedia.org/wiki/Call_stack#STACK-FRAME) in the callstack.

<br>**Callstack**<br>
A `Chain` has an internal callstack made of scripts that the user can use in various ways like:
* Using `Chain.Backwards(int n)` to go walk upwards in the callstack to the n times for example:
``` C#
var chain = Chain.Build(c => {
    //c.StackSize == 1
    //script 1 - initialization
    int i = 1;
    return c.Continue(_ => {
        //c.StackSize == 2
        //script 2 - condition
        if (i == 2)
            return c.Complete();
        return _c => {
            //c.StackSize == 3
            //script 3 - action
            i++;
            return c.Backwards(1); // goes back to script 2.
        };
    });
});
```
<br>**Pulse**<br>
Pulse is a single iteration through the script that is set next for execution.<br>
A method in `Chain` (`Chain.Pulse()`) that executes the current script.<br>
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

<br>**In Script Method**<br>
Are methods inside the `Chain` class that are meant to be used inside a script and in a way affects the state machine or the chain.
e.g.<br>
* `c.Fail()` - sets c.Failed and c.Completed to true.
* `c.Complete()` - sets c.Completed to true.
* `c.Restart()` - calls c.Reset() and sets next script to be the initial script.
* `c.Backwards(int)` - goes backwards the callstack n times.
* `c.Continue(E)` - continues immediately to the passed script.
* `c.NameScript(string)` - names a script so it can be refered to using `c.BackwardsTo(string)` or `c.To(string)`.

# Advanced Concepts
<br>**Initialization Script**<br>
Is a script that prepares the ground for the "work" script.<br>
One of the common uses is an initialization of variables that are used in deeper scripts.<br>
After the preparation is done, the initializing script will immediately continue to the "work" script.
``` C#
var chain = Chain.Build(c => {
    //initialization script
    var stopwatch = new Stopwatch();
    var rand = new Random();
    stopwatch.Start();
    return c.Continue(_ => { //working script
        var i = rand.Next(1, 100);
        if (i == 5) {
            return __ => {
                stopwatch.Stop();
                Console.WriteLine(stopwatch.Elapsed);
                return c.Complete();
            };
        } else {
            return __ => {
                Thread.Sleep(1); //some work
                return c.Backwards(1);
            };
        }
    });
});
```

<br>**Condition Script**<br>
Is a script that repeats itself till a specific condition is met and only then it'll continue to a deeper script.
``` C#
var chain = Chain.Build(c => {
    var rand = new Random();
    return c.Continue(_ => { 
        //condition script
        if (rand.Next(0, 100) != 50)
            return null; //or c.Repeat will cause this script to be rescheduled again on next pulse.
        return __ => {
            //work
            return c.Complete();
        };
    });
});
```
<br>**Script Naming**<br>
Script naming are used for dynamic script injection from outside of the workflow chain or for meaningful script changing.
``` C#
/// example 1 - meaningful naming
var chain = Chain.Build(c => {
    int rolls = 100; //total amount of rolls allowed.
    var rand = new Random();
    return c.Continue(_ => {
        c.NameScript("Reroll Dice");
        //condition script
        //check rolls limit
        if (rolls <= 0) {
            Console.WriteLine("Out of rolls...");
            return c.Complete();
        }

        //roll dice
        int n = rand.Next(0, 6);
        rolls--;
        Console.WriteLine($"Rolling.... Dice surface shows: {n}");

        //check results
        if (n != 3) {
            Console.WriteLine("Rerolling...");
            return null; //or c.Repeat will cause this script to be rescheduled again on next pulse.
        } 

        //winner winner, chicken dinner
        return __ => {
            //work
            Console.WriteLine("3! win win win!");
            Console.WriteLine("Rerolling...");
            return c.BackwardsTo("Reroll Dice"); //will fallback/crawl to the last time "Reroll Dice" has been executed.
            //If you wish to push into the stack, use c.To(string). 
        };
    });
});
```
``` C#
///example 2 - external script
var chain = Chain.Build(c => {
    var rand = new Random();
    return c.Continue(_ => {
        c.NameScript("Reroll Dice");

        //roll dice
        int n = rand.Next(0, 6);
        Console.WriteLine($"Rolling.... Dice surface shows: {n}");

        //check results
        if (n != 3) {
            Console.WriteLine("Rerolling...");
            return null; //or c.Repeat will cause this script to be rescheduled again on next pulse.
        } 

        //winner winner, chicken dinner
        return __ => {
            try {
                return c.To("Outside Script");
            } catch (ArgumentException) {
                return null; //repeat
            }
        };
    });
});

chain.NameScript("Outside Script", c => {
    Console.WriteLine("Im 'injected' from the outside of the main workflow script.");
    return c.Complete();
});
```