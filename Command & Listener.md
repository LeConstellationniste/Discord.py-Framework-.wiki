# Command

## Class `Command`
A class to represent a command in Discord.

### Attributes
Attribute Name | Type | Description | Default value |
:------------: | :--: | ----------- | :-----------: |
`_fct` | *function* | The function executed when the command is called in Discord (with `name` attribute). | |
`name` | *str* | The name of command use in Discord. | `_fct.__name__` |
`aliases` | *list[str]* | Aliases for command name use in Discord. | `[]` |
`types_options` | *list[type]* | List of type for arguments pass in `_fct` (Order of the signature of this function). If use, the arguments pass in Discord are cast in the type specify. | `[]` |
`nb_args` | *int* | The number of argument to pass in `_fct`. | Calcul the number with the signature of `_fct` |
`checks` | *list[function]* | A list of function wich return a boolean. The listener is executed only all checks return `True` | `[]` |

### Methods
 * `name_isValid`
   * **Description:** A method to check if the name command in a Discord message is the name of this command or a aliase.

   * **Arguments:**
     * `name`: *str* - The name command passed in `discord.Message`.

   * **Return:** *boolean* - `True` if `name` is the name of command or a aliase.

 * `check`
   * **Description:** A method to check all functions check of the list `self.checks`.

   * **Arguments:**
     * `*args`: *discord.Message* - The discord Message wich call the command.

   * **Return:** *boolean* - `True` if all functions check of the list `self.checks` return `True`.

 * `execute`
   * **Description:** A routine wich execute the function when the command is called and if all checks of the list `self.checks` return `True`.

   * **Arguments:**
     * `message`: *discord.Message* - The discord message wich call the command.
     * `*args`: arguments passed in `self._fct`
     * Optionnal[`cmd_set_instance`]: `CommandSet` instance if `_fct` is a method of `CommandSet` class else `None`

   * **Return:** The result of the function `self.fct`.

## Class `CommandAdmin`
A subclass of `Command`, this class had the same attributes and methods of [`Command`](#Command).  
But `self._fct` is executed only if the author of `discord.Message` had the permission `administrator`. A message of error is send in the channel where the command is executed if the user had not the permission.


## Class `CommandSuperAdmin` <a id="CommandSuperAdmin"></a>
A subclass of [`Command`](#Command), this class represent a command for user pass in a white list. A message of error is send in the channel where the command is executed if the user isn't in the white list.

### Attributes
The attributes of [`Command`][#Command].

Attribute Name | Type | Description | Default value |
:------------: | :--: | ----------- | :-----------: |
`white_list` | *list[int]* | The list of [`User.id`](https://discordpy.readthedocs.io/en/latest/api.html#id7) wich had the permission to use the command. | `[]` |


## Decorators

 * `command`
   * **Description:** Decorator to build a `Command` faster.

   * **Arguments:**
     * Optionnal[`name`]: The command name use in Discord. Default: the name of function is use.
     * Optionnal[`aliases`]: *list[str]* - The list of aliases which can be use to call the command in Discord.
     * Optionnal[`types_options`]: *list[type]* - A list of types for cast arguments in the type specify.
     * Optionnal[`checks`]: A list of fonction wich return a boolean. The command is executed if all checks function return `True`. Default: a Empty list (there is not check function).
     * Optionnal[`admin`]: *booleean* - If `True`, the command is a `CommandAdmin`. Default: `False`.

   * **Return:** A [Command](#Command) instance

 * `command_super_admin`
   * **Description:** Decorator to build a `CommandSuperAdmin` faster.

   * **Arguments:**
     * Optionnal[`name`]: The command name use in Discord. Default: the name of function is use.
     * Optionnal[`aliases`]: *list[str]* - The list of aliases which can be use to call the command in Discord.
     * Optionnal[`types_options`]: *list[type]* - A list of types for cast arguments in the type specify.
     * Optionnal[`checks`]: A list of fonction wich return a boolean. The command is executed if all checks function return `True`. Default: a Empty list (there is not check function).
     * Optionnal[`white_list`]: *list[int]* - The list of [`User.id`](https://discordpy.readthedocs.io/en/latest/api.html#id7) wich can use the command.

   * **Return:** A [CommandSuperAdmin](#CommandSuperAdmin) instance

# Listener

## Class `Listener`
A class to represent a [Discord listener][event-ref].

### Attributes
Attribute Name | Type | Description | Default value |
:------------: | :--: | ----------- | :-----------: |
`_fct` | *routine* | The function executed when the [event][event-ref] is called. | |
`event_name` | *str* | The name of event which must be called. This name must be in the [event reference list][event-ref] | `_fct.__name__` |
`checks` | *list[function]* | A list of function wich return a boolean. The listener is executed only all checks return `True` | `[]` |

### Methods
 * `check`
   * **Description:** A method to check all functions check of the list `self.checks`.

   * **Arguments:**
     * `*args`: arguments passed in the [event function][event-ref]

   * **Return:** *boolean* - `True` if all functions check of the list `self.checks` return `True`.

 * `execute`
   * **Description:** A routine wich execute the function when the event is called and if all checks of the list `self.checks` return `True`.

   * **Arguments:**
     * `*args`: arguments passed in the [event function][event-ref]

   * **Return:** The result of the function `self.fct`.

## Decorator

 * `listener`
   * **Description:** Decorator to build a listener faster.

   * **Arguments:**
     * Optionnal[`event_name`]: The event name of listener (`on_message`, `on_reaction_add`...). Default: the name of function is use.
     * Optionnal[`checks`]: A list of fonction wich return a boolean. The listener is executed if all checks function return `True`. Default: a Empty list (there is not check function).

   * **Return:** A [Listener](#Listener) instance

[event-ref]: https://discordpy.readthedocs.io/en/latest/api.html#event-reference
