# Command

## Class `Command` <a id="ClassCommand"></a>
A class to represent a command in Discord.  
Examples of command:
```py
import asyncio
import discord
from discordEasy.objects import Command, command

# With a simple function to add to the bot with `bot.add_command(hello)` or `bot.add_commands`.
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")

# With a command create with a simple function. The command can be add to the bot with `bot.add_command(cmd_hello)` or `bot.add_commands`.
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")

cmd_hello = Command(hello, name="Hello", aliases=("Hi", "hi", "hello"))

# With a command create with the decorator. The command can be add to the bot with `bot.add_command(hello)` or `bot.add_commands`.
@command(name="Hello", aliases=("Hi", "hi", "hello"))
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")
```
### Attributes <a id="CommandAttributes"></a>
Attribute Name | Type | Description | Default value |
:------------: | :--: | ----------- | :-----------: |
`_fct` | *function* | The function executed when the command is called in Discord (with `name` attribute). | |
`name` | *str* | The name of command use in Discord. | `_fct.__name__` |
`aliases` | *list[str]* | Aliases for command name use in Discord. | `[]` |
`description` | *str* | The description for the command. Use in the help default command | `""` |
`checks` | *list[function]* | A list of function wich return a boolean. The listener is executed only all checks return `True` | `[]` |
`delete_message` | *bool* | If `True`, the message which call the command is delete after 3 secondes. | `False` |

### Methods <a id="CommandMethods"></a>
 * `name_isValid` <a id="Command.name_isValid"></a>
   * **Description:** A method to check if the name command in a Discord message is the name of this command or a aliase.

   * **Arguments:**
     * `name`: *str* - The name command passed in `discord.Message`.

   * **Return:** *boolean* - `True` if `name` is the name of command or a aliase.

 * `check` <a id="Command.check"></a>
   * **Description:** A method to check all functions check of the list `self.checks`.

   * **Arguments:**
     * `*args`: *discord.Message* - The discord Message wich call the command.

   * **Return:** *boolean* - `True` if all functions check of the list `self.checks` return `True`.

 * `execute` <a id="Command.execute"></a>
   * **Description:** A routine wich execute the function when the command is called and if all checks of the list `self.checks` return `True`.

   * **Arguments:**
     * `message`: *discord.Message* - The discord message wich call the command.
     * `*args`: arguments passed in `self._fct`
     * Optionnal[`cmd_set_instance`]: `CommandSet` instance if `_fct` is a method of `CommandSet` class else `None`

   * **Return:** The result of the function `self.fct`.

## Class `CommandAdmin` <a id="CommandA"></a>
A subclass of `Command`, this class had the same attributes and methods of [`Command`](#ClassCommand).  
But `self._fct` is executed only if the author of `discord.Message` had the permission `administrator`. A message of error is send in the channel where the command is executed if the user had not the permission.

Examples of command:
```py
import asyncio
import discord
from discordEasy.objects import CommandAdmin, command

# With a simple function to add to the bot with `bot.add_command(hello, admin=True)` or `bot.add_commands`.
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")

# With a command create with a simple function. The command can be add to the bot with `bot.add_command(cmd_hello)` or `bot.add_commands`.
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")

cmd_hello = CommandAdmin(hello, name="Hello", aliases=("Hi", "hi", "hello"))

# With a command create with the decorator. The command can be add to the bot with `bot.add_command(hello)` or `bot.add_commands`.
@command(name="Hello", aliases=("Hi", "hi", "hello"), admin=True)
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")
```

## Class `CommandSuperAdmin` <a id="CommandSuperA"></a>
A subclass of [`CommandAdmin`](#CommandA), this class represent a command for user pass in a white list. A message of error is send in the channel where the command is executed if the user isn't in the white list. To execute the command, the user must be in the white list **and** have the administrator permission if the command is executed in a guild.

Examples of command:
```py
import asyncio
import discord
from discordEasy.objects import CommandSuperAdmin, command_super_admin

# With a simple function to add to the bot with `bot.add_command(hello, super_admin=True, white_list=[user_id1, user_id2]` or `bot.add_commands`.
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")

# With a command create with a simple function. The command can be add to the bot with `bot.add_command(cmd_hello)` or `bot.add_commands`.
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")

cmd_hello = CommandSuperAdmin(hello, name="Hello", aliases=("Hi", "hi", "hello"), white_list=[user_id1, user_id2])

# With a command create with the decorator. The command can be add to the bot with `bot.add_command(hello)` or `bot.add_commands`.
@command(name="Hello", aliases=("Hi", "hi", "hello"), super_admin=True, white_list=[user_id1, user_id2])
async def hello(message):
  await message.channel.send(f"Hello {message.author.mention}! 👋")
```

### Attributes <a id="CommandSuperAttributes"></a>
The attributes of [`Command`](#ClassCommand).

Attribute Name | Type | Description | Default value |
:------------: | :--: | ----------- | :-----------: |
`white_list` | *list[int]* | The list of [`User.id`](https://discordpy.readthedocs.io/en/latest/api.html#id7) wich had the permission to use the command. | `[]` |


## Decorators <a id="CommandDecorators"></a>

 * `command` <a id="Dcommand"></a>
   * **Description:** Decorator to build a `Command` faster.

   * **Arguments:**
     * Optionnal[`name`]: The command name use in Discord. Default: the name of function is use.
     * Optionnal[`aliases`]: *list[str]* - The list of aliases which can be use to call the command in Discord.
     * Optionnal[`description`]: *str* - The description for the command. Use in the help default command. Default: `""`
     * Optionnal[`checks`]: A list of fonction wich return a boolean. The command is executed if all checks function return `True`. Default: a Empty list (there is not check function).
     * Optionnal[`delete_message`]: A boolean, if `True`, the message which call the command is deleted after 3 secondes. Default: `False`.
     * Optionnal[`admin`]: *booleean* - If `True`, the command is a `CommandAdmin`. Default: `False`.
     * Optionnal[`super_admin`]: *booleean* - If `True`, the command is a `CommandSuperAdmin`. Default: `False`.
     * Optionnal[`white_list`]: *list[int]* - The list of user id to pass in white list. Only if `super_admin` argument is `True`. Default: `False`.
   * **Return:** A [Command](#ClassCommand) instance

# Listener

## Class `Listener` <a id="ClassListener"></a>
A class to represent a [Discord listener][event-ref].  
Examples of command:
```py
import asyncio
import discord
from discordEasy.objects import Listener, listener

# With a simple function to add to the bot with `bot.add_listener(on_ready)` or `bot.add_listeners`.
async def on_ready():
  print("ready!")

# With a command create with a simple function. The command can be add to the bot with `bot.add_listener(listener_on_ready)` or `bot.add_listeners`.
async def on_ready():
  print("ready!")

listener_on_ready = Listener(on_ready)

# With a command create with the decorator. The command can be add to the bot with `bot.add_listener(on_ready)` or `bot.add_listeners`.
@listener()
async def on_ready():
  print("ready!")
```
### Attributes <a id="ListenerAttributes"></a>
Attribute Name | Type | Description | Default value |
:------------: | :--: | ----------- | :-----------: |
`_fct` | *routine* | The function executed when the [event][event-ref] is called. | |
`event_name` | *str* | The name of event which must be called. This name must be in the [event reference list][event-ref] | `_fct.__name__` |
`checks` | *list[function]* | A list of function wich return a boolean. The listener is executed only all checks return `True` | `[]` |

### Methods <a id="ListenerMethods"></a>
 * `check` <a id="Listener.check"></a>
   * **Description:** A method to check all functions check of the list `self.checks`.

   * **Arguments:**
     * `*args`: arguments passed in the [event function][event-ref]

   * **Return:** *boolean* - `True` if all functions check of the list `self.checks` return `True`.

 * `execute` <a id="Listener.execute"></a>
   * **Description:** A routine wich execute the function when the event is called and if all checks of the list `self.checks` return `True`.

   * **Arguments:**
     * `*args`: arguments passed in the [event function][event-ref]

   * **Return:** The result of the function `self.fct`.

## Decorator <a id="ListenerDecorators"></a>

 * `listener` <a id="Dlistener"></a>
   * **Description:** Decorator to build a listener faster.

   * **Arguments:**
     * Optionnal[`event_name`]: The event name of listener (`on_message`, `on_reaction_add`...). Default: the name of function is use.
     * Optionnal[`checks`]: A list of fonction wich return a boolean. The listener is executed if all checks function return `True`. Default: a Empty list (there is not check function).

   * **Return:** A [Listener](#Listener) instance

[event-ref]: https://discordpy.readthedocs.io/en/latest/api.html#event-reference
