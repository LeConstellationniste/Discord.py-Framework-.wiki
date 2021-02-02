# CommandSet & Help Command

## Class CommandSet <a id="CommandSet"></a>
Base class to create a group of commands and listeners. Example :
```py
import asyncio
import discord
from discordEasy.objects import CommandSet, command, listener

class MyCommandSet(CommandSet):
	def __init__(self):
		super().__init__()
    self.description = "A example of CommandSet"

	@command(name="HelloWorld", aliases=("Hello", ))
	async def my_command(self, message):
		await message.channel.send("Hello world !")

	@listener()
	async def on_member_join(self, member):
		await member.send(f"Welcome in {member.guild.name} !")
```

### Attributes
|Attributes Name|Type|Description|Default value|
|:-------------:|:------------:|---------------------------------------------------------------|:-----------:|
|commands|*list[[Command][Command]]*|The list of commands of CommandSet (automatically initialized) |`[]`|
|listeners|*list[[Listener][Listener]]*|The list of listeners of CommandSet (automatically initialized)|`[]`|
`description` | *str* | The description for the CommandSet. Use in the help default command | `""` |
`name` | *str* | The name of CommandSet. By default the name of the class. | `cls.__name__` |

### Methods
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

## BaseHelp
A base class for help command, this class is used also for the default help command. This class is a subclass of [`CommandSet`](#CommandSet) and has the same attributes and methods.

### Attributes <a id="BaseHelpAttributes"></a>
With attributes of [CommandSet](#CommandSet):
|Attributes Name|Type|Description|Default value|
|:-------------:|:------------:|---------------------------------------------------------------|:-----------:|
`description` | *str* | The description for the CommandSet. Use in the help default command | `"The help commands to learn how to use the bot."` |
`name` | *str* | The name of CommandSet. By default the name of the class. | `"Commands Help"` |
`bot` | [*Bot*](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#class-bot-) | A instance of Bot which has this CommandSet. ||

### Methods
 * `base_embed` <a id="baseEmbed"></a>
   * **Description:** A method which create a base of [discord.embed][Embed]. The bot avatar is add to embed.

   * **Arguments:**
     * `title`: *str* - The title of [discord.Embed][Embed].
     * OPTIONNAL[`description`]: *str* - The description of [discord.embed][Embed].
     * OPTIONNAL[`author`]: *[discord.User][User]* - The user who called up the command.

   * **Return:** *[discord.Embed][Embed]*

 * `first_page` <a id="firstPage"></a>
  * **Description:** A method which create the first embed for the help command.

  * **Arguments:**
    * OPTIONNAL[`author`]: *[discord.User][User]* - The user who called up the command.

  * **Return:** *[discord.Embed][Embed]*

 * `command_pages` <a id="commandPages"></a>
   * **Description:** A method which create the embeds for a list of commands or a [CommandSet](#CommandSet) instance.

   * **Arguments:**
     * `set_commands`: *list[[Command][Command]]* or [*CommandSet*](#CommandSet) - The list of [commands][Command] or the [CommandSet](#CommandSet) for which the help embeds must be created.
    * OPTIONNAL[`author`]: *[discord.User][User]* - The user who called up the command.

   * **Return:** *list[[discord.Embed][Embed]]*

 * `help` <a id="help"></a>
   * **Description:** A routine decorate with the function [`command`][Command]. It's the default help command.

 * staticmethod `setup` <a id="setup"></a>
   * **Description:** A **staticmethod** to add the CommandSet to the bot.

   * **Arguments:**
     * `bot`: [*Bot*](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#class-bot-) - The bot to which the CommandSet is added. 

[Message]: https://discordpy.readthedocs.io/en/latest/api.html#message
[User]: https://discordpy.readthedocs.io/en/latest/api.html#id7
[Embed]: https://discordpy.readthedocs.io/en/latest/api.html#embed
[Command]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ClassCommand
[Listener]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ClassListener