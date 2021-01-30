# DiscordEasy

<img align="left" width="100" height="100" src="https://www.python.org/static/img/python-logo-large.c36dccadd999.png"> <img align="right" width="100" height="100" src="https://github.com/LeConstellationniste/Discord.py-Framework-/blob/main/im/discord_logo.png">  

DiscordEasy is a package to make functional Bot discord very easily and quickly. Several features are already implemented such as the lack of arguments in a command and the lack of permissions, many errors in a command are already handled.  
In addition, you can choose a custom prefix, a custom separator arguments...  

## Global Information

 * Authors
   * [LostPy](https://github.com/LostPy)
   * [LeConstéllationniste](https://github.com/LeConstellationniste)

 * Version: 1

 * License: [CC0 1.0 Universal][license]

 * Utility link
   * [Changelog][changelog]
   * [discord.py api][discord]
   * [Discord Developer portal](https://discord.com/developers/applications)

## Requierements <a id="requirements"></a>

### Mandatory
 * [Python 3.x][py]
 * [discord.py][discord]

### Optionnal
 * [colorama][color] (For coulour logs)

## Installation <a id="installation"></a>
To install this package, you can use the following commands.


`pip3 install git+https://github.com/LeConstellationniste/Discord.py-Framework-.git@main`

**Don't forget to install [dependencies](#requirements).**

**To update** the package, you can use:  
`pip3 install git+https://github.com/LeConstellationniste/Discord.py-Framework-.git@main --upgrade`

OR

`pip3 install git+https://github.com/LeConstellationniste/Discord.py-Framework-.git@main -U`

## Features

Feature | First version | Current version | Description | Last update
:-----: | :-----------: | :-------------: | :---------- | :---------: |
Custom prefix | 1 | ✅ | Choose the prefix for your bot | 📅 2021-01-18 | 
Custom separator arguments | 1 | ✅ | Choose a separator arguments (default a white space) | 📅 2021-01-20 |
Name & aliases | 1 | ✅ | You can choose a custom name and aliases for your commands (default, the name is the attribute \__name\__ of the function) | 📅 2021-01-18 |
Managing the lack of arguments | 1 | ✅ | The lack of arguments are automatically managed. A error message is send in the channel of command | 📅 2021-01-19 |
Conversion input of a command | 1 | ✅ | Conversion str -> types if `types_options` argument is specified | 📅 2021-01-19
Managing errors of type arguments | 1 | ✅ | A bad type passing in a command are managed if [`types_options`]() argument is used. A error message is send in the channel of command | 📅 2021-01-19 |
Managing of Permissions error| 1 | ✅ | With class [CommandAdmin]() and [CommandSuperAdmin]() you can create admin commands. A error message is send in the channel of command | 📅 2021-01-20 |
Checks functions | 1 | ✅ | You can specify a list of check function (wich return a boolean) to check if a [command]() or a [listener]() can be executed or not. A error message is send in the channel of command if the user don't valid the list of checks. | 📅 2021-01-25 |
Decorators | 1 | ✅ | You can create [command]() and [listener]() with decorators. | 📅 2021-01-25 |
Color logs | 1 | ✅ | With the class [`Logs`](), you can display logs with the date, if you have installed [colorama package][color], the logs are colored | 📅 2021-01-18 |
Datetime format logs | 1 | ✅ | You can change the datetime format of logs with attribute class `Logs.date_fmt`. | 📅 2021-01-30 |
Save logs | 1 | ✅ | You can save logs with `path_save` argument of staticmethods of the class [`Logs`]() | 📅 2021-01-25 |


[py]: https://www.python.org/
[discord]: https://discordpy.readthedocs.io/en/latest/api.html
[color]: https://pypi.org/project/colorama/
[license]: https://github.com/LeConstellationniste/Discord.py-Framework-/blob/main/LICENSE
[changelog]: https://github.com/LeConstellationniste/Discord.py-Framework-/blob/LostPy/CHANGELOG.md
[doc]: https://github.com/LeConstellationniste/Discord.py-Framework-/wiki