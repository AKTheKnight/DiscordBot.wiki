## How to create new json commands:

Here is an example command annotated for you to understand:

```json
[
  {
    "name": "hello",       //The name of the command, prefixed by "$" for usage
    "admin": false,        //Whether this command can be used by non admins
    "argNum": 2,           //How many args expected when using the command. so "$hello alex" is two
    "aliases": "hi, hey",  //Any aliases for the command. Split by commas
    "reply": [             //The reply. Split with a new part per line
      "%auth%",            //The sender/author of the command
      "says hello to",     //Just a simple string
      "%arg2%"             //The second argument sent by the player
    ]
  }
]
```