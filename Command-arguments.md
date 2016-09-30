You have to create the argument classes implementing ArgumentExecutor. For example something like this...
```JAVA
    public class InfoCommand implements ArgumentExecutor {
        @Override
        public boolean execute(CommandSender cs, String[] args) {
            cs.sendMessage("Hello there!");
            return true;
        }
    }
```
When you have all the argument classes created, you have to create another class, which implements ArgumentsInterface, to define some properties. For the previous example it would be something like this:
```JAVA
public enum Arguments implements ArgumentsInterface {
    INFO(
            "info", // argument
            "myplugin info", // command usage
            "Just to say hello. // A bit useless, I know",
            new InfoCommand() // Argument instance
    ),
    
    private final String arg, usage;
    private final Enum info;
    private final ArgumentExecutor instance;

    Arguments(String argument, String usage, Enum description, ArgumentExecutor instance) {
        this.arg = argument;
        this.usage = usage;
        this.info = description;
        this.instance = instance;
    }

    @Override
    public String getArgument() {
        return arg;
    }

    @Override
    public String getUsage() {
        return usage;
    }

    @Override
    public Enum getDescription() {
        return info;
    }

    @Override
    public ArgumentExecutor getInstance() {
        return instance;
    }    
}
```

And that's all. You just have to register the arguments into your main:
```JAVA
// First, register the main command
ArgumentsRegister mainCommand = new ArgumentsRegister("myplugin", "myp");
// And now it will register all the arguments that you have created.
mainCommand.register(Arguments.class);
```