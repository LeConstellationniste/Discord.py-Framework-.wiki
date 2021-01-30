# Utils

## Class `Logs`
Static class for create logs (colored logs if the [colorama package][colorama] is found).

The logs created with this class follow this format :  
`[yyyy-mm-dd to hh:mm:ss][{TYPE_LOG}] {message}`  
`{TYPE_LOG}` can be `INFO`, `DEBUG`, `ERROR`, `WARNING` or `SUCCESS`. And `{message}` a message pass in argument.

### Attributes class <a id="AttributesLogs"></a>
**The color attributes are initialized only if [colorama package][colorama] is imported!**

|Attributes Name|colorama must be installed | Description | Default value |
|:-------------:|:---------------:|-------------|:-------------:|
| `date_fmt` | NO | The date format, see [datetime][datetime] format |  `"%Y-%m-%d to %H:%M:%S"` |
|`color_debug`| YES | The color use for debug logs| `colorama.Fore.CYAN`|
|`color_info`| YES | The color use for info logs| `colorama.Fore.WHITE`|
|`color_warning`| YES | The color use for warning logs| `colorama.Fore.YELLOW`|
|`color_error`| YES | The color use for error logs| `colorama.Fore.RED`|
|`color_success`| YES | The color use for success logs| `colorama.Fore.GREEN`|

### Static methods
 * `info` <a id="info"></a>
   * **Description:** Static method to display info logs. If `path_save` argument is not `None`, the log is save in a file with this path.

   * **Arguments:**
     * `message`: *str* - The message logs to display.
     * OPTIONNAL[`path_save`]: *str*, default `None` - The path where the log is saved, if `None`, the log is not saved.

 * `debug` <a id="debug"></a>
   * **Description:** Static method to display debug logs. If `path_save` argument is not `None`, the log is save in a file with this path.

   * **Arguments:**
     * `message`: *str* - The message logs to display.
     * OPTIONNAL[`path_save`]: *str*, default `None` - The path where the log is saved, if `None`, the log is not saved.

 * `warning` <a id="warning"></a>
   * **Description:** Static method to display warning logs. If `path_save` argument is not `None`, the log is save in a file with this path.

   * **Arguments:**
     * `message`: *str* - The message logs to display.
     * OPTIONNAL[`path_save`]: *str*, default `None` - The path where the log is saved, if `None`, the log is not saved.

 * `error` <a id="error"></a>
   * **Description:** Static method to display error logs. If `path_save` argument is not `None`, the log is save in a file with this path.

   * **Arguments:**
     * `message`: *str* - The message logs to display.
     * OPTIONNAL[`path_save`]: *str*, default `None` - The path where the log is saved, if `None`, the log is not saved.

 * `success` <a id="success"></a>
   * **Description:** Static method to display success logs. If `path_save` argument is not `None`, the log is save in a file with this path.

   * **Arguments:**
     * `message`: *str* - The message logs to display.
     * OPTIONNAL[`path_save`]: *str*, default `None` - The path where the log is saved, if `None`, the log is not saved.

## Utils functions

 * `convert_list_str` <a id="convertListStr"></a>
   * **Description:** A function to convert several str in desired type. The order of the desired types must correspond to the order of the str. 

   * **Arguments:**
     * `str_list`: *list[str]* - List of str to be converted to in the corresponding type.
     * `types`: *list[type]*, List of desired types for the corresponding str (`str_list`).

   * **Return:** The new list with str convert in the desired type.

 * `replace_multiple` <a id="replaceMultiple"></a>
   * **Description:** A function to replace several occurrences of a str in a specified occurrence.

   * **Arguments:**
     * `_str`: *str* - The str where occurrences must be replace.
     * `to_replace`: *list[str]*, List of occurrences to replace.
     * `new_char`: *str* - The new occurrence.

   * **Return:** The new str with occurrences of `to_replace` replace by `new_char`.

[colorama]: https://pypi.org/project/colorama/
[datetime]: https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes