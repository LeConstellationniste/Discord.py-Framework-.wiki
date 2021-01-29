# Use

## Basic use

### Without class creation
The bot can be created in a single file or in several files.  
We will see here a possible method of organization, this is probably not the best.

#### my_commands.py
With decorators:
```py
import asyncio
import discord
from discordEasy.easyCommands import command  # decorators to create commands


@command(name="Hello", aliases=("hello", "Hi", "hi"))
async def hello(message):
	await message.channel.send(f"Hello {message.author.mention}!", reference=message)


@command(name="Admin", admin=True)
async def admin(message):
	await message.channel.send(f"Hello {message.author.mention}! You are administrator!", reference=message)

@command(name="Product", types_options=[int, int])
async def product(message, a, b):
	await message.channel.send(f"`{a}*{b} = {a*b}`", reference=message)
```

Without decorators:
```py
import asyncio
import discord

# Just function to add to the bot
async def hello(message):
	await message.channel.send(f"Hello {message.author.mention}!", reference=message)


async def admin(message):
	await message.channel.send(f"Hello {message.author.mention}! You are administrator!", reference=message)

async def product(message, a, b):
	await message.channel.send(f"`{a}*{b} = {a*b}`", reference=message)

# Or Command create with this function
from discordEasy.easyCommands import Command, CommandAdmin

async def hello(message):
	await message.channel.send(f"Hello {message.author.mention}!", reference=message)


async def admin(message):
	await message.channel.send(f"Hello {message.author.mention}! You are administrator!", reference=message)

async def product(message, a, b):
	await message.channel.send(f"`{a}*{b} = {a*b}`", reference=message)

cmd_hello = Command(hello, name="Hello", aliases=("hello", "Hi", "hi"))
cmd_admin = CommandAdmin(admin, name="Admin")
cmd_product = Command(product, name="Product", types_options=[int, int])
```
#### my_listeners.py
With decorators:
```py
import asyncio
import discord

from discordEasy.easyCommands import listener


@listener()
async def on_message(message):
	if not message.author.bot:
		await message.channel.send(f"{message.author.mention} a envoyé un message!")
```

Without decorators:
```py
import asyncio
import discord


# Just with a function to add to the bot.
async def on_message(message):
	if not message.author.bot:
		await message.channel.send(f"{message.author.mention} a envoyé un message!")

# A Listener already created with the function
from discordEasy.easyCommands import Listener

async def on_message(message):
	if not message.author.bot:
		await message.channel.send(f"{message.author.mention} a envoyé un message!")

listener_on_message = Listener(on_message)
```

#### main.py
```py
from discordEasy import bot

from my_commands import *
from my_listeners import *

my_token_bot = "YourToken"
my_prefix_bot = ">"

# The arguments 'print_traceback', 'send_errors' and 'sep_args' have by default the same values as below, they have been explained just for the example.
my_bot = Bot(prefix=my_prefix_bot, token=my_token_bot, print_traceback=True, send_errors=False, sep_args= " ")

# Commands was created with decorators
my_bot.add_commands([hello, admin, product])

# Just functions was created
my_bot.add_commands({'Hello': hello, 'Product': (product, [int, int])})
my_bot.add_command(admin, admin=True)

# Commands were created manually
my_bot.add_commands([cmd_hello, cmd_admin, cmd_product])

# Listener was created with decorators
my_bot.add_listener(on_message)

# Just functions was created
my_bot.add_listener(on_message)

# Listener were created manually
my_bot.add_listener(listener_on_message)

my_bot.run()
```

## Advance use
