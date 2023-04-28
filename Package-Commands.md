# Package Commands
The package-based command framework allows you to create and manage commands in a more declarative and organized way. Commands are defined using package structures, and their behavior is controlled by implementing the [`Command`](https://github.com/ColinGrime/Midnight/blob/master/midnight/src/main/java/me/colingrimes/midnight/command/Command.java) interface. The framework also provides a few classes to simplify command argument handling and sender interactions.

## Getting Started
#### 1. Creating the Command Package
Start by creating a package named **command** in your main plugin package. All commands will be registered under this package.

#### 2. Registering Commands 
To register a command, create a new package within the command package. The package name will determine the command name.  
For example, if you create a package named **particle** inside the command package, it will register the **/particle** command.

#### 3. Configuring Commands
To configure a command, create a class inside the command package that implements the [`Command`](https://github.com/ColinGrime/Midnight/blob/master/midnight/src/main/java/me/colingrimes/midnight/command/Command.java) interface.  
This allows you to define the command behavior, tab completion, and configure various options using the [`CommandProperties`](https://github.com/ColinGrime/Midnight/blob/master/midnight/src/main/java/me/colingrimes/midnight/command/util/CommandProperties.java) class.

#### 4. Subcommands / Arguments
To create a subcommand for a command, create another package within the parent command package. The package name will define the subcommand.   
For example, if you create a package named **create** inside the **particle** package, it will register the **/particle create** subcommand.

## Additional Classes
The framework provides a few classes to help you define command behavior quickly:

[`Sender`](https://github.com/ColinGrime/Midnight/blob/master/midnight/src/main/java/me/colingrimes/midnight/command/util/Sender.java) - Wrapper for `CommandSender` that provides quick access to various methods.  
[`ArgumentList`](https://github.com/ColinGrime/Midnight/blob/master/midnight/src/main/java/me/colingrimes/midnight/command/util/argument/ArgumentList.java) - Allows you to convert arguments to various data types, set default values if they don't exist, and parse `Player` and `Duration` objects.

## Example
Consider the following example structure:

* `me.example.plugin.command`
  * `particle`
    * `Particle.java` (implements Command)
    * `create`
      * `ParticleCreate.java` (implements Command)
      * `circle`
        * `ParticleCreateCircle.java` (implements Command)

In this example, the command framework will register the following commands and subcommands based on the package structure:
* **/particle**: The behavior for this command is defined in the `Particle.java` class.
* **/particle create**: This subcommand's behavior is defined in the `ParticleCreate.java` class.
* **/particle create circle**: As another level of subcommand, the behavior for this command is defined in the `ParticleCreateCircle.java` class.

By using this package-based command framework, you can easily manage your command hierarchy and quickly locate the corresponding classes for each command and subcommand. This structure keeps your code organized and makes it easier to maintain and expand as your plugin grows.

The command properties, such as usage messages, permissions, and required arguments, can be configured in the `configureProperties` method within each command class. This method is called when the command is registered, allowing you to set up the command behavior and requirements declaratively.

More examples can be found in the Midnight [`command`](https://github.com/ColinGrime/Midnight/tree/master/midnight/src/main/java/me/colingrimes/plugin/command) package.