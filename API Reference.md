# API Reference

## bot

### Class [`BaseBot`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBot)
A base class for the class `Bot`. It's a subclass of [`discord.Client`][Client].

#### Attributes
 * [`BaseBot.prefix`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)
 * [`BaseBot.token`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)
 * [`BaseBot.description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)
 * [`BaseBot.coulour`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)
 * [`BaseBot.coulour_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)
 * [`BaseBot.avatar_url`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)
 * [`BaseBot.app_info`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BaseBotAttributes)

#### Methods
 * [`BaseBot.on_command_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnCommandError)
 * [`BaseBot.on_discord_event_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnDiscordEventError)
 * [`BaseBot.on_missing_arguments`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnMissingArguments)
 * [`BaseBot.on_type_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnTypeError)
 * [`BaseBot.on_forbidden_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnForbiddenError)
 * [`BaseBot.on_permission_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnPermissionError)
 * [`BaseBot.on_condition_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnConditionError)
 * [`Bot.run`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#Run)

### Class [`Bot`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#Bot)
The Bot class to use. It's a subclass of [`BaseBot`](#BaseBot).

#### Attributes
 * [`Bot.prefix`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.token`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.coulour`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.coulour_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.avatar_url`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.app_info`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.send_errors`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.print_traceback`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.sep_args`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.commands`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.listeners`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)
 * [`Bot.list_set`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#BotAttributes)

#### Methods

 * [`Bot.send_error_to_owner`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#SendErrorToOwner)
 * [`Bot.on_command_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnCommandError2)
 * [`Bot.on_discord_event_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#OnDiscordEventError2)
 * [`Bot.add_command`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#AddCommand)
 * [`Bot.add_listener`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#AddListener)
 * [`Bot.add_commands`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#AddCommands)
 * [`Bot.add_listeners`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Bot#AddListeners)

## easyCommands

### Class `Command`
A class to represent a command in Discord.

#### Attributes
 * [`Command._fct`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`Command.name`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`Command.aliases`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`Command.description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`Command.delete_message`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`Command.checks`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)

#### Methods

 * [`Command.name_isValid`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.name_isValid)
 * [`Command.check`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.check)
 * [`Command.execute`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.execute)

### Class [`CommandAdmin`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandA)
A subclass of `Command`, to represent a command for members with the permission `administrator`.

#### Attributes
 * [`CommandAdmin._fct`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandAdmin.name`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandAdmin.aliases`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandAdmin.description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandAdmin.delete_message`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandAdmin.checks`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)

#### Methods

 * [`Command.name_isValid`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.name_isValid)
 * [`Command.check`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.check)
 * [`Command.execute`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.execute)

### Class [CommandSuperAdmin](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandSuperA)
A subclass of [`Command`](#ClassCommand), this class represent a command for user pass in a white list.

#### Attributes
 * [`CommandSuperAdmin._fct`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandSuperAdmin.name`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandSuperAdmin.aliases`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandSuperAdmin.description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandSuperAdmin.delete_message`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandSuperAdmin.checks`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandAttributes)
 * [`CommandSuperAdmin.white_list`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandSuperAttributes)

#### Methods

 * [`Command.name_isValid`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.name_isValid)
 * [`Command.check`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.check)
 * [`Command.execute`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Command.execute)

### Decorators

 * [`command`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Dcommand)

### Class `Listener`
A class to represent a [Discord listener][event-ref].

#### Attributes
 * [`Listener._fct`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ListenersAttributes)
 * [`Listener.event_name`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ListenersAttributes)
 * [`Listener.checks`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ListenersAttributes)

#### Methods

 * [`Listener.check`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Listener.check)
 * [`Listener.execute`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Listener.execute)

### Decorators

 * [`listener`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#Dlistener)

### Class [`CommandSet`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet)

#### Attributes
 * [`commands`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#Attributes)
 * [`listeners`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#Attributes)
 * [`description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#Attributes)
 * [`name`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#Attributes)

#### Methods
 * [`execute_cmd`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#executeCommand)
 * [`execute_listener`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#executeListener)

### BaseHelp
#### Attributes
 * [`commands`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#BaseHelpAttributes)
 * [`listeners`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#BaseHelpAttributes)
 * [`description`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#BaseHelpAttributes)
 * [`name`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#BaseHelpAttributes)

#### Methods
 * [`execute_cmd`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#executeCommand)
 * [`execute_listener`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#executeListener)
 * [`base_embed`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#baseEmbed)
 * [`first_page`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#firstPage)
 * [`command_pages`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#commandPages)
 * [`help`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#help)
 * [`setup`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet#setup)

## errors
 * [`DiscordEasyError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#DiscordEasyError)
 * [`CommandError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#CommandError)
 * [`MissingArgumentsError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#MissingArgumentsError)
 * [`DiscordTypeError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#DiscordTypeError)
 * [`DiscordPermissionError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#DiscordPermissionError)
 * [`ConditionError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#ConditionError)
 * [`DiscordEventError`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#DiscordEventError)

## utils

### Class `Logs`
#### Attributes class
 * [`color_debug`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#AttributesLogs)
 * [`color_info`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#AttributesLogs)
 * [`color_warning`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#AttributesLogs)
 * [`color_error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#AttributesLogs)
 * [`color_success`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#AttributesLogs)

#### Methods
 * [`info`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#info)
 * [`debug`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#debug)
 * [`warning`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#warning)
 * [`error`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#error)
 * [`success`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#success)

### Utils functions

 * [`list_to_str`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#listToStr)
 * [`replace_multiple`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#replaceMultiple)
 * [`safe_delete`](https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Utils#safeDelete)

[event-ref]: https://discordpy.readthedocs.io/en/latest/api.html#event-reference
[on_ready]: https://discordpy.readthedocs.io/en/latest/api.html#discord.on_ready
[discord-dev]: https://discord.com/developers/applications
[AppInfo]: https://discordpy.readthedocs.io/en/latest/api.html#appinfo
[Client]: https://discordpy.readthedocs.io/en/latest/api.html#client
[Message]: https://discordpy.readthedocs.io/en/latest/api.html#message
[user-id]: https://discordpy.readthedocs.io/en/latest/api.html#discord.User.id
[MissingArgumentsError]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#MissingArgumentsError
[DiscordTypeError]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#DiscordTypeError
[ConditionError]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Exceptions#ConditionError
[Forbidden]: https://discordpy.readthedocs.io/en/latest/api.html#discord.Forbidden
[Command]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ClassCommand
[CommandAdmin]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandA
[CommandSuperAdmin]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#CommandSuperA
[Listener]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/Command-&-Listener#ClassListener
[CommandSet]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki/CommandSet

