## How to create new json commands:

Here is an example command:

```json
[
  {
    "name": "hello",       The name of the command, prefixed by "$" for usage
    "admin": false,        Whether this command can be used by non admins
    "argNum": 2,           How many args expected when using the command. so "$hello alex" is two
    "aliases": "hi, hey",  Any aliases for the command. Split by commas
    "reply": [             The reply. Split with a new part per line
      "%auth%",            The sender/author of the command
      "says hello to",     Just a simple string
      "%arg2%"             The second argument sent by the player
    ]
  }
]
```

And then here is an explanation of each line:
* name: The name of the command, prefixed by "$" for usage  
* admin: Whether this command can only be used by admins  
* argNum: How many args expected when using the command. so "$hello alex" is two  
* aliases: Any aliases for the command. Split by commas  
* reply: The reply. Split with a new part per line
  * The sender/author of the command  
  * Just a simple string
  * The second argument sent by the player  

## Currently accepted parts for commands:
* %auth%    The sender of the command
* %bot%     The name of the bot (As defined in settings.json)
* %uptime%  The uptime of the bot
* %version% The currently running version of the bot
* %argn%    Argument number n in the command (1 is $name)