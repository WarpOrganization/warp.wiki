## Execution
Writing anything in console and pressing enter sends [ConsoleInputEvent](https://github.com/WarpOrganization/warp/tree/master/console/src/main/java/net/warpgame/engine/console/ConsoleInputEvent.java).

If the text starts with `/` it is passed to [ConsoleService](https://github.com/WarpOrganization/warp/tree/master/console/src/main/java/net/warpgame/engine/console/ConsoleService.java) to be parsed and executed.  
If not, it is passed to [ClientConsoleService](https://github.com/WarpOrganization/warp/tree/master/console/src/main/java/net/warpgame/engine/console/ClientConsoleService.java)
or [ServerConsoleService](https://github.com/WarpOrganization/warp/tree/master/console/src/main/java/net/warpgame/engine/console/ServerConsoleService.java) where it ise then sent to server/clients through the use of [ChatMessageEvent](https://github.com/WarpOrganization/warp/blob/master/console/src/main/java/net/warpgame/engine/console/ChatMessageEvent.java).

## Default commands
By default these commands are registered:
- `help [command]` - prints help text for given command
- `list` - lists all available

## Writing own commands
There are two ways to write a command:
- [SimpleCommand](https://github.com/WarpOrganization/warp/blob/master/console/src/main/java/net/warpgame/engine/console/command/SimpleCommand.java), where you pass `command` (word that triggers execution), `helpText` (text that appears when help command is called), and `usageText` (text that you can print if command was used wrong) in the constructor. Then you call `setExecutor` to pass a lambda to be executed. From inside the lambda you have access to String[] containing arguments.
- By creating own class extending abstract class [Command](https://github.com/WarpOrganization/warp/blob/master/console/src/main/java/net/warpgame/engine/console/command/Command.java)  
Remember to call `registerCommand` on [ConsoleService](https://github.com/WarpOrganization/warp/tree/master/console/src/main/java/net/warpgame/engine/console/ConsoleService.java) instance.