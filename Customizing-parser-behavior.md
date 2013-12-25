Since the INI format isn't standardized, Ini Parser version 2.0 introduces a simpler way to customize INI parsing. 

When creating an instance of an [`IniDataParser`](https://github.com/rickyah/ini-parser/blob/master/src/IniFileParser/Parser/IniDataParser.cs) you can pass a configuration object. The configuration object follows the . [`IIniParserConfiguration`](https://github.com/rickyah/ini-parser/blob/master/src/IniFileParser/Model/Configuration/IIniParserConfiguration.cs) interface.

If you don't provide an instance of an a default one will be used.

You can access and modify the configuration for the parser using the Configuration property in the [`IniDataParser`](https://github.com/rickyah/ini-parser/blob/master/src/IniFileParser/Parser/IniDataParser.cs) instance

[`IniDataParser`](https://github.com/rickyah/ini-parser/blob/master/src/IniFileParser/Parser/IniDataParser.cs) documentation from the code:
> Defines data for a Parser configuration object.
>
> With a configuration object you can redefine how the parser will handle special items in the ini file. For example you can redefine the comment regex so it just treat text as a comment iff the comment caracter is the first in the line.
> You can also change the set of characters used to define elements in the ini file (e.g. change the 'comment' caracter from ';' to '#') You can also define how the parser should treat errors, or how liberal or conservative should it be when parsing files with "strange" formats.

Please see the [`IIniParserConfiguration`](https://github.com/rickyah/ini-parser/blob/master/src/IniFileParser/Model/Configuration/IIniParserConfiguration.cs) interface specification for the complete description of all configuration options.