**Commands** are text-interpreted, executable routines that are bound to specific text input patterns.  A command can be defined by several complex _branches_ that are processed by utilities that Manebot provides.

## Command structure

In Manebot, all commands start with a **label**.  Think of this like a binary name in the traditional operating system command sense, like _cd_, _ls_, or _dir_.  An example of the labels of built-in commands in Manebot might be _user_, _plugin_, etc.

Note that command labels can be _aliased_ to other labels by you and/or your end-users.  Therefore, it is best to write commands as specifically as possible, and avoid writing short-hands like ".h", ".f", and so forth, as these can compete with other plugins.

Everything that follows a label is processed by an implementation of the **CommandExecutor** interface.  Command executors provide the basic interactivity for a specific command definition, which they encapsulate.  Namely, command executors can provide _help_ lines (ingested by the _.help_ command), a basic description, and command execution routines themselves.  Implementing the CommandExecutor interface means you are having to provide these functions by hand.

Several options exist to define a command, however, that do not require you to implement CommandExecutor directly.

### ChainedCommandExecutor

The abstract class **ChainedCommandExecutor** is designed to provide helpful utilities when designing a command.  Namely, when extended in your own custom executor, this class provides a _withArguments_ method that allows you to build complex command _chains_ using instances of the **CommandArgument** class.  A command chain is a series of positional constraints that automatically parse arguments from the raw command text input using the aforementioned class instances to parse each word in the raw input.  Take for example the following simple command, "add", that adds two numbers:

`.add 1 2`

To implement this in a ChainedCommandExecutor and automatically generate useful help information, it would be easy to simple add a chain using _withArguments_ that accept two positional arguments in the form of a _CommandArgumentNumeric_ argument:

`CommandChain chain = withArguments(new CommandArgumentNumeric(), CommandArgumentNumeric());`

To make your life easier, command _help_ is automatically generated for this chain.  When running _.help add_, the chain is automatically generated in the output for you.  Custom CommandArguments can be written that provide their own unique processing and help outputs.  To decorate a CommandChain with custom help text, use the _withDescription_ method.  To recurse user-input that matches your chain, provide a **ChainExecutor** to CommandChain's _setExecutor_ method:

`chain.setExecutor(executor);`

Or more simply, use a lambda. In this example, note that **args** is an **Object[]**, zero-indexed to the beginning of the chain you specified, **label** would be "_add_", and _sender_ would be the **CommandSender** instance associated with the user who ran the command:

```
chain.setExecutor((sender, label, args) -> {
        Integer number1 = (Integer) args[0];
        Integer number2 = (Integer) args[1];
        sender.sendMessage(Integer.toString(number1 + number2));
}
```

There are several helper methods packaged in the Manebot API that can assist you in defining a command without unnecessary work:

* **CommandArgumentLabel**: fixed, required label to select the chain you're defining.
* **CommandArgumentSwitch**: switchable _labels_, like "enable" or "disable", via an array of acceptable labels.
* **CommandArgumentPage**: _optional_ pagination through the use of an input like "page:2" at the end of a command.  **Useful & compatible with searches.**
* **CommandArgumentURL**: enforces that its input matches the format of a URL, and provides a java.net.URL instance to the chain.  Is _greedy_, and will override other positional arguments that are more weakly defined (i.e. String)
* **CommandArgumentString**: selects a single word from the input, but defers to other argument types if a more specific format is identified (i.e. URL) at the same level in the chain.
* **CommandArgumentInterval**: selects an interval from the input, such as 5sec, 10m, 10min, etc. and returns a Double to the chain, in milliseconds. Useful for defining a schedule or duration (such as the length of a ban)
* **CommandArgumentFollowing**: selects the rest of the command input from its position, including spaces and other "following" words.
* **CommandArgumentNone**: selects nothing, if and only if, no words are provided on its relative input position.

### AnnotatedCommandExecutor

For a more fluent way to define commands than **ChainedCommandExecutor** provides, it is highly recommended to use the **AnnotatedCommandExecutor** for its annotation-based command execution.  Most, if not all commands in Manebot use this command executor for its increased readability and lack of complex and unnecessary code structure.  When you extend this command executor class, you define your _chains_ as Java methods, with the positional arguments defined as Java method arguments.  Additionally, the decorations provided by CommandChain are wrapped as method-specific annotations, like the command description (or help text).

```
import io.manebot.command.CommandSender;
import io.manebot.command.exception.CommandArgumentException;
import io.manebot.command.exception.CommandExecutionException;
import io.manebot.command.executor.chained.AnnotatedCommandExecutor;
import io.manebot.command.executor.chained.argument.*;

public class AddCommand extends AnnotatedCommandExecutor {
    public AddCommand() { }

    @Override
    public String getDescription() {
        return "Adds two numbers";
    }

    @Command(description = "Adds two numbers", permission = "you.need.this.permission.to.do.math")
    public void add(CommandSender sender,
                          @CommandArgumentNumeric.Argument(label = "a") Integer a,
                          @CommandArgumentNumeric.Argument(label = "b") Integer b) throws CommandExecutionException {
        sender.sendMessage(Integer.toString(number1 + number2));
    }
}
```