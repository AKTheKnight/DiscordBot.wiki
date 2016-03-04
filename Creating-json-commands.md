## How to create new json commands:

The json command system used by the bot has the following setup:

```json
[
  {
    "name": "hello",
    "admin": false,
    "argNum": 2,
    "aliases": "hi",
    "reply": [
      "%auth%",
      "says hello to",
      "%arg2%"
    ]
  }
]
```