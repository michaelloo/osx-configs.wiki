1. Download `Sublime Text` editor
1. Install `Package Control`
1. Install `FilterPipes` package
1. Install `Pretty JSON` package
1. Install `Chain of Command` package
1. Open the `Sublime Text -> Preferences -> Key Bindings`
1. On the right window paste:
    ```json
    [
        {
            "keys":
            [
                "f1"
            ],
            "command": "chain",
            "args":
            {
                "commands":
                [
                    [
                        "filter_pipes_base64",
                        {
                            "decode": true
                        }
                    ],
                    [
                        "pretty_json"
                    ]
                ]
            }
        },
        {
            "keys":
            [
                "f2"
            ],
            "command": "pretty_json"
        }
    ]
    ```