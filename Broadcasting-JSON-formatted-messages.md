| [Status](https://github.com/axelrindle/Broadcaster-Plugin/wiki#symbols) | :orange_circle: |
| ---- | ---- |
| Message | / |

----

With [v2.3.0](https://github.com/axelrindle/Broadcaster-Plugin/releases/tag/v2.3.0) support for JSON formatted messages has been added. To broadcast such messages follow these steps:

#### 1. Add an entry to the `messages.yml` file
A `JSON formatted message` is identified by the following entry:

```yml
Messages:
  - Type: json
    Definition: test
```

Instead of just adding a new message, the `Type` of `json` is specified. The `Definition` key specifies a `.json` file that contains the message components. They reside inside the `json/` directory of the `Broadcaster` configuration.

Meaning the file structure looks like this:

```tree
Broadcaster/
├── json
│   └── test1.json
│   └── test2.json
│   └── test3.json
└── messages.yml # with json entries as above (e.g. `test1`, `test2`, `test3`)
```

#### 2. Define the message components
For each entry of `Type: json` create a `.json` file inside the `json/` directory (as seen above).

You may use a [generator like minecraft.tools](https://minecraft.tools/en/tellraw.php) for generating the json specification of the message.

An example definiton might look like this:

```json5
// FIXME: currently not working
[
    "",
    {
        "text":"Thanks for using",
        "color":"dark_green"
    },
    {
        "text":" "
    },
    {
        "text":"Broadcaster",
        "bold":true,
        "color":"gold",
        "clickEvent": {
            "action":"open_url",
            "value":"https://github.com/axelrindle/Broadcaster-Plugin"
        },
        "hoverEvent":{
            "action":"show_text",
            "contents":"Click to open the Github page"
        }
    },
    {
        "text":" <3<3<3",
        "color":"dark_red"
    }
]
```

**Warning: Please make sure the JSON definition you use is compatible with the used Spigot version. See issue [#21](https://github.com/axelrindle/Broadcaster-Plugin/issues/21) for details.**