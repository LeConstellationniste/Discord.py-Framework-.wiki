# CommandSet
Base class to create a group of commands and listeners. Example :
```py
import asyncio
import discord
from discordEasy.easyCommands import CommandSet, command, listener

class MyCommandSet(CommandSet):
	def __init__(self):
		pass

	@command(name="HelloWorld", aliases=("Hello", ))
	async def my_command(self, message):
		await message.channel.send("Hello world !")

	@listener()
	async def on_member_join(self, member):
		await member.send(f"Welcome in {member.guild.name} !")
```

## Attributes
|Attributes Name|Type|Description|Default value|
|:-------------:|:------------:|---------------------------------------------------------------|:-----------:|
|commands|*list[[Command][Command]]*|The list of commands of CommandSet (automatically initialized) |`[]`|
|listeners|*list[[Listener][Listener]]*|The list of listeners of CommandSet (automatically initialized)|`[]`|

## Methods
 * `CommandSet.execute_cmd` <a id="executeCommand"></a>
   * **Description:** A routine wich check all commands of `CommandSet.commands` with the command name pass in argument and execute the command if the name is valid.

   * **Arguments:**
     * `message`: *[discord.Message][Message]* - The Discord Message which call a command.
     * `name`: *str* - The command name use in Discord Message.
     * `options`: *list[str]* - The list of options to pass in the command function.
 
 * `CommandSet.execute_listener` <a id="executeListener"></a>
   * **Description:** A routine wich check all listeners of `CommandSet.listeners` with the event name pass in argument and execute the listener if the event name is valid.

   * **Arguments:**
     * `event_name`: *str* - The event name call.
     * `*args`: *list* - The list of arguments to pass in the listener function.

[Message]: https://discordpy.readthedocs.io/en/latest/api.html#message
[Command]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ClassCommand
[Listener]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ClassListener
